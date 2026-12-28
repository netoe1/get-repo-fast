# 01 — Requisitos e Escopo (v1)

Este documento define o objetivo, as restrições inegociáveis, os requisitos funcionais e não-funcionais, os limites de escopo e os critérios de aceitação da v1 do `get-repo-fast`, derivado integralmente de [../README.md](../README.md).

---

## 1. Objetivo e Público-Alvo

**Objetivo:** gerar um único arquivo Markdown (`.md`) consolidado com os repositórios públicos de um usuário do GitHub, formatado de maneira limpa, previsível e determinística para servir como **contexto para LLMs** (resumir projetos, auditar portfólios ou responder perguntas técnicas sobre os repositórios).

**Público-alvo:**
- Desenvolvedores que desejam exportar rapidamente o catálogo de seus próprios repositórios públicos (ou de outro perfil público) para colar/anexar em LLMs.
- Fluxos de documentação automatizada ou auditoria que precisam de uma fotografia textual em Markdown sem configurar tokens ou consumir a API oficial do GitHub.

---

## 2. Restrições Inegociáveis (`CON`)

Estas restrições **não podem** ser relaxadas, contornadas ou removidas na v1.

| ID | Restrição | Regra Verificável |
| :--- | :--- | :--- |
| **`CON-01`** | **Sem API oficial** | Proibido realizar qualquer requisição para REST API (`api.github.com`) ou GraphQL do GitHub (`api.github.com/graphql`). Nenhum token de API é aceito ou utilizado. |
| **`CON-02`** | **Fonte exclusivamente HTML/raw público** | Toda coleta deve ocorrer via requisições HTTP `GET` a páginas HTML públicas (`https://github.com/...`) e rotas estáticas/raw associadas (`https://raw.githubusercontent.com/...`) quando necessário para fallback do `README.md`. |
| **`CON-03`** | **Sem browser headless ou rotas internas** | Proibido usar Playwright, Selenium, Puppeteer ou qualquer motor de renderização JavaScript. Proibido realizar engenharia reversa de endpoints internos/privados/AJAX do GitHub. |
| **`CON-04`** | **Concorrência = 1** | A execução deve ser estritamente sequencial: no máximo **1 requisição HTTP em voo** por vez em todo o ciclo de vida da execução. |
| **`CON-05`** | **Política Anti-Invenção** | Todo dado não comprovadamente presente no HTML/raw deve ser preenchido literalmente com **`não disponível no HTML`** (grafia exata: minúsculo com acentos e `HTML` em maiúsculo). Sem inferências, estimativas, valores default inventados ou dados sintéticos. |

---

## 3. Requisitos Funcionais (`RF`)

| ID | Nome | Descrição |
| :--- | :--- | :--- |
| **`RF-01`** | **Descoberta paginada de repositórios** | Realizar `GET` na listagem pública de repositórios do usuário (`https://github.com/{usuario}?tab=repositories&page={n}`), extraindo nomes e URLs com paginação simples, deduplicação em ordem estável e critério determinístico de parada. Detalhes em [03-collection-and-parsing.md](03-collection-and-parsing.md). |
| **`RF-02`** | **Coleta sequencial por repositório** | Para cada repositório descoberto, realizar `GET` na página principal (`https://github.com/{usuario}/{repo}`) de forma estritamente sequencial (ou ler do cache em disco, quando disponível e sem `--refresh`). |
| **`RF-03`** | **Extração minimalista dos 7 campos** | Extrair da página HTML (e listagem/raw quando aplicável) os 7 campos obrigatórios: **Nome**, **Dono**, **URL**, **Descrição**, **Linguagens / Ferramentas**, **Colaboradores** e **README.md principal**, priorizando padrões estruturais simples e evitando seletores CSS profundos ou regexes complexas. |
| **`RF-04`** | **Fallback raw do README** | Quando o corpo do `README.md` não vier completo ou legível no HTML principal do repositório, tentar leitura sequencial via URL estática/raw (`https://raw.githubusercontent.com/...`) do arquivo principal. |
| **`RF-05`** | **Aplicação estrita da Política Anti-Invenção** | Para qualquer campo ausente, vazio, boilerplate genérico do GitHub (ex.: descrição padrão de repositório sem descrição) ou ilegível no HTML/raw, gravar literalmente `não disponível no HTML`. |
| **`RF-06`** | **Cache simplificado em disco** | Salvar e ler respostas brutas HTTP `200 OK` por chave simples em disco (ex.: `cache/{usuario}/{repo}.html`). Oferecer flag `--refresh` para ignorar a leitura do cache, buscar novamente e sobrescrever o conteúdo. Sem TTL nem invalidação por ETag. |
| **`RF-07`** | **Rebaixamento seguro de headings do README** | Rebaixar o nível dos títulos (`#`) do `README.md` coletado para que não quebrem a hierarquia do documento final (sob `### README.md`), preservando intactas linhas dentro de blocos de código cercados. |
| **`RF-08`** | **Geração do `.md` consolidado** | Renderizar e salvar um único arquivo Markdown seguindo exatamente a estrutura definida na Seção 7 de [../README.md](../README.md) (e detalhada em [03-collection-and-parsing.md](03-collection-and-parsing.md)). |
| **`RF-09`** | **Resiliência e falha isolada** | Aplicar `timeout` explícito nas requisições, executar pausa/retry simples em caso de HTTP `429` ou bloqueio/erro transitório, e garantir que falhas de rede, HTTP ou parsing em um repositório **não abortem** a geração do `.md` inteiro, registrando aviso claro no log e prosseguindo para o próximo repositório. |

---

## 4. Requisitos Não-Funcionais (`RNF`)

| ID | Nome | Descrição |
| :--- | :--- | :--- |
| **`RNF-01`** | **Concorrência estrita = 1** | Nenhuma rotina de paralelismo, pool de threads, `async` concorrente ou `Promise.all` pode disparar mais de uma requisição HTTP simultaneamente. |
| **`RNF-02`** | **Parsing minimalista e resiliente** | Priorizar atributos semânticos simples, links de repositório, tags `meta` e contêiner/headings do README. Evitar seletores CSS acoplados a layout profundo/hashes de classe e evitar expressões regulares complexas. |
| **`RNF-03`** | **Determinismo e idempotência** | Dada a mesma coleção de arquivos no cache em disco, múltiplas execuções devem produzir saída byte a byte idêntica (com exceção da data `Gerado em: {YYYY-MM-DD}` quando executadas em dias diferentes). |
| **`RNF-04`** | **Segurança básica de caminhos** | Validar e sanitizar `{usuario}` e `{repo}` ao compor caminhos de cache para impedir *path traversal* (ex.: `..`, `/`, `\`, bytes nulos) e escrita fora do diretório de cache configurado. |
| **`RNF-05`** | **Observabilidade via `stderr`** | Emitir logs claros e concisos em `stderr` indicando início/fim, progresso por página e repositório, cache `HIT`/`MISS`, retries com motivo/espera, avisos de falha isolada (nome, URL, erro) e resumo final (total descoberto, total processado, total com aviso). |
| **`RNF-06`** | **Escrita segura do arquivo de saída** | Gravar o `.md` final em codificação `UTF-8` com quebras de linha `LF` (`\n`), preferencialmente por escrita atômica (escrever em arquivo temporário no mesmo diretório e renomear ao final) para evitar arquivo parcial em caso de falha de I/O. |

---

## 5. Escopo v1 vs. Fora de Escopo

### Incluído na v1
- Exportação de repositórios públicos de um único usuário do GitHub por execução.
- Paginação simples da listagem pública de repositórios.
- Coleta de página principal + fallback raw do `README.md` principal.
- Cache local simples em disco com flag `--refresh`.
- Retry simples em `429` e erros transitórios; isolamento de falhas por repositório.
- Saída consolidada única em Markdown seguindo o template oficial.

### Explicitamente Fora de Escopo na v1
- Repositórios privados ou internos.
- Autenticação, login, cookies de sessão ou tokens pessoais do GitHub.
- Consumo de REST API ou GraphQL do GitHub (`CON-01`).
- Uso de browsers headless como Playwright, Selenium ou Puppeteer (`CON-03`).
- Concorrência maior que `1` ou coleta paralela (`CON-04`).
- Cache com TTL, ETag, `If-Modified-Since` ou compactação complexa.
- Coleta de outros arquivos do repositório além do `README.md` principal (ex.: árvore de código, issues, PRs, releases, wiki).
- Chamada integrada a LLMs para resumir ou classificar repositórios.
- Navegação/scraping de páginas secundárias profundas de contribuidores para preencher o campo `Colaboradores`.
- Suporte a múltiplos usuários em uma única invocação CLI (pode ser feito executando a CLI em sequência).

---

## 6. Critérios de Aceitação (Given / When / Then)

### CA-01 — Fluxo completo bem-sucedido
- **Dado** um usuário público válido com `N ≥ 1` repositórios públicos distribuídos em múltiplas páginas,
- **Quando** o usuário executa `get-repo-fast <usuario>`,
- **Então** o sistema descobre todos os `N` repositórios sem duplicatas, coleta cada um sequencialmente (`concorrência = 1`), grava o cache em disco, gera o arquivo `.md` seguindo exatamente o template da Seção 7 de [../README.md](../README.md) e retorna código de saída `0`.

### CA-02 — Cache hit e ausência de requisições redundantes
- **Dado** que o cache em disco já contém todas as páginas de listagem e páginas dos repositórios do usuário,
- **Quando** `get-repo-fast <usuario>` é executado novamente sem `--refresh`,
- **Então** nenhuma requisição HTTP de página já em cache é disparada, o `.md` é regenerado de forma determinística e os logs indicam cache `HIT`.

### CA-03 — Atualização forçada com `--refresh`
- **Dado** que existem arquivos antigos no cache para `<usuario>`,
- **Quando** `get-repo-fast <usuario> --refresh` é executado,
- **Então** o sistema ignora a leitura do cache, executa novos `GET` sequenciais, sobrescreve os arquivos em cache com respostas HTTP `200 OK` e gera o `.md` atualizado.

### CA-04 — Política Anti-Invenção para campos ausentes ou boilerplate
- **Dado** um repositório sem descrição real (ou apenas com a descrição padrão genérica do GitHub), sem linguagens/tópicos visíveis e sem colaboradores expostos no HTML estático,
- **Quando** a página é processada,
- **Então** os campos **Descrição**, **Linguagens / Ferramentas** e **Colaboradores** são preenchidos literalmente com `não disponível no HTML`, sem texto inventado nem percentuais estimados.

### CA-05 — Fallback raw do README
- **Dado** um repositório cujo HTML principal não contém o corpo completo ou legível do `README.md`, mas cujo arquivo está acessível em rota estática/raw,
- **Quando** o repositório é processado,
- **Então** o sistema tenta a URL raw derivada (ou candidatas convencionais em ordem sequencial), incorpora o conteúdo com headings rebaixados e salva o raw em cache. Caso nenhuma rota raw responda `200 OK`, preenche `README.md` com `não disponível no HTML`.

### CA-06 — Rebaixamento de headings sem corromper blocos de código
- **Dado** um `README.md` contendo títulos `#`, `##`, `###`, `####` e um bloco de código cercado com comentário `# comentario`,
- **Quando** o README é preparado para o catálogo final,
- **Então** os títulos fora de bloco de código são rebaixados (`####`, `#####`, `######`, `######`) e o comentário `# comentario` dentro do bloco de código permanece inalterado.

### CA-07 — Usuário com 0 repositórios públicos
- **Dado** um usuário público existente sem repositórios públicos listados na página 1,
- **Quando** `get-repo-fast <usuario>` é executado,
- **Então** o sistema gera um `.md` válido com `# Catálogo de Repositórios — @{usuario}` e `> Gerado em: {YYYY-MM-DD} | Total: 0 repositórios públicos`, sem blocos numerados, e retorna código de saída `0`.

### CA-08 — Usuário inexistente (HTTP 404 na página 1)
- **Dado** um nome de usuário que retorna HTTP `404` na página 1 da descoberta,
- **Quando** `get-repo-fast <usuario>` é executado,
- **Então** o sistema não faz retry para `404`, registra erro claro em `stderr`, não grava a resposta `404` em cache, não cria arquivo `.md` vazio e retorna código de saída `1`.

### CA-09 — Falha isolada em 1 de N repositórios
- **Dado** um usuário com 3 repositórios públicos onde o repositório 2 falha persistentemente (HTTP `500`/timeout após retries),
- **Quando** `get-repo-fast <usuario>` é executado,
- **Então** o sistema registra aviso claro em `stderr` para o repositório 2, inclui o bloco do repositório 2 com os dados conhecidos da descoberta e `não disponível no HTML` nos campos faltantes, processa normalmente os repositórios 1 e 3, gera o `.md` consolidado e retorna código de saída `0`.
