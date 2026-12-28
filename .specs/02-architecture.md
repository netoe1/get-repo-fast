# 02 — Arquitetura, Contratos e Resiliência (v1)

Este documento descreve a arquitetura lógica, os módulos, os modelos de dados conceituais, o contrato da CLI, a estrutura do cache em disco e a política de tratamento de erros do `get-repo-fast` v1. A arquitetura é **agnóstica de linguagem**.

---

## 1. Visão Geral e Fluxo Sequencial

A arquitetura impõe **concorrência = 1** (`CON-04`) por construção: não existe fila de workers nem execução assíncrona paralela. Cada etapa conclui antes que a próxima requisição HTTP seja iniciada.

```mermaid
flowchart TD
    A[CLI: parse args] --> B[Validator: usuario e flags]
    B --> C[Discovery Loop: pagina 1..N]
    C --> D{Cache HIT e sem --refresh?}
    D -- Sim --> E[Ler cache/_pages/page-N.html]
    D -- Nao --> F[HTTP GET sequencial com timeout/delay/retry]
    F --> G[Gravar cache se HTTP 200]
    G --> H[Discovery Parser: links e next]
    E --> H
    H --> C
    H --> I[Lista deduplicada de RepoRef]
    I --> J[Loop sequencial por RepoRef]
    J --> K{Cache HIT e sem --refresh?}
    K -- Sim --> L[Ler cache/usuario/repo.html]
    K -- Nao --> M[HTTP GET repo com timeout/delay/retry]
    M --> N[Gravar cache se HTTP 200]
    L --> O[Repo Parser: 7 campos]
    N --> O
    O --> P{README completo e legivel?}
    P -- Nao --> Q[README Raw Fallback sequencial + cache]
    P -- Sim --> R[HTML -> Markdown]
    Q --> S[Heading Demoter seguro]
    R --> S
    S --> T[Acumular RepoRecord]
    T --> J
    T --> U[Markdown Renderer]
    U --> V[Atomic File Writer UTF-8 LF]
```

> **Falhas isoladas:** dentro do loop por `RepoRef`, qualquer exceção de rede, HTTP ou parsing é capturada, registrada via `logger` em `stderr` e convertida em um `RepoRecord` com `fetch_warning` preenchido e campos faltantes marcados como `não disponível no HTML`. O loop sempre segue para o próximo repositório.

---

## 2. Módulos e Responsabilidades

| Módulo | Responsabilidade Única | Restrições Aplicáveis |
| :--- | :--- | :--- |
| **`cli`** | Parse de argumentos, normalização (`@usuario` → `usuario`), validação de flags, orquestração do pipeline e mapeamento de códigos de saída. | `RNF-04`, `RNF-05` |
| **`logger`** | Emissão de mensagens legíveis e consistentes exclusivamente em `stderr` (níveis: `INFO`, `WARN`, `ERROR`), preservando `stdout` limpo. | `RNF-05` |
| **`http_client`** | Execução síncrona/sequencial de HTTP `GET` com `timeout`, `User-Agent` explícito, *politeness delay* entre requisições reais e retry simples para bloqueios/falhas transitórias. Nunca persiste cache. | `CON-01`..`CON-04`, `RF-09` |
| **`disk_cache`** | Leitura e escrita de conteúdo bruto em disco por chave simples, sanitização de caminhos contra *path traversal* e bypass de leitura quando `--refresh` está ativo. | `RF-06`, `RNF-04` |
| **`discovery_parser`** | Extração minimalista de `(nome, url)` e detecção de existência de próxima página a partir do HTML da listagem `?tab=repositories`. | `RF-01`, `RNF-02` |
| **`repo_parser`** | Extração minimalista de Nome, Dono, URL, Descrição (com descarte de boilerplate), Linguagens / Ferramentas, Colaboradores e bloco bruto de README, além de detectar se o README está completo/legível. | `RF-03`, `RF-05`, `RNF-02` |
| **`readme_processor`** | Conversão simplificada de README HTML para Markdown (quando vindo da página principal), tentativa sequencial de fallback raw (quando necessário) e rebaixamento seguro de headings. | `RF-04`, `RF-07`, `CON-02`, `CON-04` |
| **`markdown_renderer`** | Montagem determinística do texto Markdown consolidado conforme o template oficial da Seção 7 de [../README.md](../README.md) e escrita atômica em UTF-8 (`LF`). | `RF-08`, `RNF-03`, `RNF-06` |

---

## 3. Modelos de Dados (Esquema Conceitual)

Independentemente da linguagem escolhida na `TASK-01`, as interfaces entre módulos devem seguir estes contratos conceituais:

```text
CliConfig
  - username: string            # normalizado, sem '@' inicial
  - output_path: string         # caminho do .md final
  - cache_dir: string           # raiz do cache (padrao: "./cache")
  - refresh: bool               # ignora leitura do cache e sobrescreve
  - timeout_seconds: number     # timeout por requisicao HTTP (padrao: 15)
  - delay_seconds: number       # pausa entre requisicoes HTTP reais (padrao: 1.0)
  - max_retries: integer        # tentativas extras em erros transitorios (padrao: 3)

RepoRef
  - owner: string               # ex.: "netoe1"
  - name: string                # ex.: "get-repo-fast"
  - url: string                 # canonica: "https://github.com/{owner}/{name}"

RepoRecord
  - name: string                # obrigatorio (oriundo da descoberta/pagina)
  - owner: string               # obrigatorio, sem '@' (renderizado como "@{owner}")
  - url: string                 # obrigatoria
  - description: string | null  # null => "não disponível no HTML"
  - languages_and_tools: list<string> | null   # null ou vazia => "não disponível no HTML"
  - collaborators: list<string> | null         # null ou vazia => "não disponível no HTML"
  - readme_markdown: string | null             # ja com headings rebaixados; null => "não disponível no HTML"
  - fetch_warning: string | null               # motivo de falha isolada (uso em log/resumo)

CatalogDocument
  - username: string            # sem '@'
  - generated_date: string      # formato "YYYY-MM-DD"
  - repositories: list<RepoRecord>
  - failed_count: integer       # quantidade de repos com fetch_warning != null
```

> **Invariante de representação:** internamente, dados ausentes são representados como `null` (ou lista vazia). A conversão para a string literal `não disponível no HTML` acontece **apenas** na camada `markdown_renderer`, garantindo consistência absoluta (`CON-05`).

---

## 4. Contrato da CLI (v1)

### Sintaxe
```text
get-repo-fast <usuario> [opções]
```

### Validação de `<usuario>`
- Remover um `@` inicial opcional (ex.: `@netoe1` → `netoe1`).
- Validar contra o padrão seguro `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,37}[A-Za-z0-9])?$` (rejeitando espaços, `/`, `\`, `..` ou caracteres inválidos com código de saída `2`).

### Opções

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `-o, --output <arquivo>` | caminho | `{usuario}-repos.md` | Caminho do arquivo Markdown consolidado de saída. |
| `--cache-dir <diretorio>` | caminho | `./cache` | Diretório raiz para leitura e escrita do cache em disco. |
| `--refresh` | boolean | `false` | Ignora leitura do cache existente, realiza novos `GET` e sobrescreve os arquivos em cache quando receber HTTP `200 OK`. |
| `--timeout <segundos>` | número > 0 | `15` | Timeout aplicado às requisições HTTP (conexão e leitura). |
| `--delay <segundos>` | número ≥ 0 | `1.0` | Pausa mínima antes de cada nova requisição HTTP real após a primeira. **Não** é aplicada em cache hit. |
| `--max-retries <n>` | inteiro ≥ 0 | `3` | Número máximo de tentativas adicionais em HTTP `429`, `502`, `503`, `504` ou erro transitório de rede/timeout. |

### Códigos de Saída

| Código | Significado | Exemplos |
| :---: | :--- | :--- |
| **`0`** | Sucesso | `.md` gerado corretamente (incluindo cenário com 0 repositórios públicos e cenário onde 1 ou mais repositórios tiveram falha isolada registrada em log). |
| **`1`** | Erro fatal | Usuário retorna HTTP `404` na página 1; falha irrecuperável na página 1 da descoberta; falha ao criar/gravar o arquivo `.md` de saída. |
| **`2`** | Argumentos inválidos | Usuário ausente ou inválido; flags desconhecidas; `--timeout <= 0`; `--delay < 0`; `--max-retries < 0`. |

---

## 5. Especificação do Cache em Disco

O cache existe exclusivamente para evitar repetir requisições `GET` durante desenvolvimento e ajustes do parser (`RF-06`). **Não** há TTL, limpeza automática, nem validação por ETag/`Last-Modified`.

### Estrutura de Diretórios

```text
{cache_dir}/
  {usuario}/
    _pages/
      page-1.html                # HTML bruto da pagina 1 de ?tab=repositories
      page-2.html                # HTML bruto da pagina 2 (se existir)
    {repo}.html                  # HTML bruto da pagina principal do repositorio
    {repo}.readme.raw.md         # Conteudo bruto do README obtido via fallback raw (quando usado)
```

> O caminho `{cache_dir}/{usuario}/{repo}.html` alinha-se diretamente ao exemplo `cache/{usuario}/{repo}.html` da Seção 4 de [../README.md](../README.md).

### Regras de Leitura, Escrita e Segurança
1. **Sanitização de chave (`RNF-04`):** antes de acessar o disco, validar que `{usuario}` e `{repo}` não contenham `/`, `\`, `..`, bytes nulos ou separadores de caminho, e verificar que o caminho absoluto resolvido permanece estritamente dentro de `{cache_dir}` (prevenção de *path traversal*).
   - Nota: nomes de repositório no GitHub aceitam letras, números, `.`, `_` e `-`; rejeitar explicitamente `.` e `..` como nomes completos e qualquer string contendo `..` ou separadores.
2. **Apenas `200 OK` entra no cache:** respostas `404`, `429`, `5xx`, corpos vazios resultantes de erro ou timeouts **nunca** são gravados em disco.
3. **Comportamento de `--refresh`:**
   - Sem `--refresh`: se o arquivo existe em disco e é legível, retornar seu conteúdo como cache `HIT` (sem HTTP e sem `delay`).
   - Com `--refresh`: não ler do cache; fazer `GET` real; se retornar `200 OK`, sobrescrever o arquivo em cache de forma segura (arquivo temporário + rename). Se a requisição falhar, **não** apagar nem corromper o arquivo antigo existente.
4. **Codificação:** ler e gravar arquivos de cache em `UTF-8`.
5. **Escrita segura do cache:** criar diretórios intermediários automaticamente quando não existirem.

---

## 6. Resiliência, Política de Retry e Matriz de Falhas

### Cliente HTTP (`http_client`)
- **Timeout explícito:** configurar timeout de conexão e de leitura com base em `--timeout` (padrão `15s`).
- **Headers mínimos:** enviar `User-Agent` claro e honesto (ex.: `get-repo-fast/1.0 (+public-html-exporter)`) e `Accept: text/html,text/plain;q=0.9,*/*;q=0.8`. Não forjar cookies nem headers de sessão.
- **Politeness delay:** aplicar pausa de `--delay` segundos entre requisições HTTP reais consecutivas (incluindo tentativas de fallback raw e paginação). Cache hits não disparam pausa.

### Política de Retry Simples
- **Status elegíveis para retry:** HTTP `429`, `502`, `503`, `504`, bem como erros transitórios de rede e timeout.
- **Status SEM retry:** HTTP `400`, `401`, `403` (salvo se houver header explícito de rate-limit temporário `Retry-After`), `404`.
- **Cálculo de espera:**
  - Se a resposta `429`/`503` incluir `Retry-After` numérico (segundos), usar esse valor limitado a um teto razoável (ex.: `60s`) para não travar a CLI indefinidamente.
  - Caso contrário, usar sequência simples e determinística de backoff: `2s`, `5s`, `10s` (para `max_retries > 3`, repetir o teto de `10s` ou crescer até `30s`).
- Cada retry deve gerar log `WARN` em `stderr` informando URL, motivo (status HTTP ou tipo de erro), tentativa atual (`k/max_retries`) e segundos de espera.

### Matriz de Falhas

| Cenário | Comportamento Esperado | Efeito no Cache | Código de Saída |
| :--- | :--- | :--- | :---: |
| **Página 1 da descoberta → HTTP `404`** | Erro fatal imediato (sem retry). Log `ERROR` em `stderr`. Não gerar `.md`. | Não grava | `1` |
| **Página 1 da descoberta → erro de rede/`429`/`5xx` persistente** | Esgotar `max_retries`; log `ERROR` em `stderr`; abortar sem gerar `.md` vazio. | Não grava | `1` |
| **Página `n > 1` da descoberta → falha após retries ou `404` inesperado** | Log `WARN` em `stderr` informando truncamento da descoberta; prosseguir com os repositórios já descobertos nas páginas `1..n-1`. | Não grava a página com erro | `0` |
| **Página de repositório individual → erro HTTP/rede/timeout persistente** | **Falha isolada:** log `WARN` (repo + URL + erro); incluir bloco no `.md` com `Nome`, `Dono`, `URL` da descoberta e `não disponível no HTML` nos demais campos; continuar para o próximo repo. | Não grava | `0` |
| **Erro de parsing em repositório individual** | **Falha isolada:** log `WARN` (repo + URL + erro); preservar os campos já extraídos com segurança (ou `não disponível no HTML` nos que falharam); continuar para o próximo repo. | Mantém HTML bruto (útil para depurar o parser!) | `0` |
| **Fallback raw do README falha (`404`/timeout/`5xx`)** | Log `WARN` se erro inesperado (ou `INFO`/`DEBUG` se `404`, pois nem todo repo possui README); preencher `### README.md` com `não disponível no HTML`. | Não grava | `0` |
| **Falha ao gravar arquivo `.md` de saída** | Erro fatal de I/O; log `ERROR` em `stderr`; limpar arquivo temporário se existir. | Sem efeito | `1` |

---

## 7. Estratégia de Logging (`stderr`)

Formato sugerido (legível para humanos, parseável por linha):

```text
[INFO]  Iniciando coleta para @usuario (refresh=false, timeout=15s, delay=1.0s)
[INFO]  Descoberta página 1: CACHE HIT (cache/usuario/_pages/page-1.html) -> 30 repos
[INFO]  Descoberta página 2: HTTP 200 (1.1s) -> 4 repos (fim da paginação)
[INFO]  [1/34] repo-a: HTTP 200 (cache salvo)
[WARN]  [2/34] repo-b: HTTP 429; retry 1/3 em 2s (https://github.com/usuario/repo-b)
[WARN]  [3/34] repo-c: falha isolada (HTTP 500 após 3 retries) -> usando placeholder
[INFO]  [4/34] repo-d: README incompleto no HTML -> tentando fallback raw
[INFO]  Concluído: 34 repositórios (1 com aviso) -> usuario-repos.md
```

- Nunca imprimir o conteúdo do `.md` em `stderr`.
- Nunca suprimir avisos de falha isolada: o usuário precisa saber claramente se algum repositório não pôde ser coletado completamente.
