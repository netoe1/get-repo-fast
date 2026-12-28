# 03 — Coleta, Parsing e Formato de Saída (v1)

Este documento detalha as regras operacionais de descoberta paginada, extração minimalista dos 7 campos obrigatórios, fallback raw do `README.md`, algoritmo seguro de rebaixamento de headings e o contrato exato do arquivo `.md` gerado.

---

## 1. Etapa 1 — Descoberta Paginada

### URL de Listagem
```text
https://github.com/{usuario}?tab=repositories&page={n}
```
Iniciar em `n = 1` e incrementar `n` sequencialmente (`1, 2, 3, ...`) — sempre com `concorrência = 1` (`CON-04`).

### Parsing Minimalista da Listagem
Evitar seletores CSS profundos (`RNF-02`). Extrair links de repositórios públicos seguindo a prioridade:
1. Elementos `<a>` com atributo `itemprop="name codeRepository"` (padrão estrutural simples da aba de repositórios do GitHub).
2. Caso o atributo não esteja presente no HTML, usar links `<a>` com `href` no formato exato `/{usuario}/{repo}` (exatamente 2 segmentos de caminho, comparação *case-insensitive* para `{usuario}`), dentro do contêiner principal da listagem (`#user-repositories-list` ou `<main>`), ignorando sub-rotas como `/stargazers`, `/forks`, `/issues`, `/pulls`, `?tab=...`.

Para cada link aceito:
- Extrair `owner` e `name` a partir do caminho limpo do `href` (ou do texto interno do link, removendo espaços nas pontas).
- Construir a URL canônica: `https://github.com/{owner}/{name}` (sem barra final, sem query string e sem fragmento).
- **Deduplicar** mantendo a ordem exata de descoberta (chave *case-insensitive* `owner/name`).

### Critérios de Parada da Paginação
Encerrar o loop de descoberta assim que **qualquer** uma das condições abaixo for satisfeita:
1. A página atual retornar **0** repositórios válidos.
2. **Todos** os repositórios encontrados na página atual já existirem no conjunto coletado (sem progresso).
3. Não houver link de próxima página no HTML da paginação — verificar âncora com `rel="next"` ou `href` contendo `page={n+1}` e `tab=repositories`.
4. **Guarda anti-loop infinito:** limite máximo de segurança configurável internamente (ex.: `200` páginas, cobrindo ~6.000 repositórios públicos) com log `WARN` caso atingido.

---

## 2. Etapa 2 — Coleta e Parsing da Página do Repositório

Para cada `RepoRef` descoberto, obter o HTML bruto de:
```text
https://github.com/{owner}/{name}
```
(via `disk_cache` se disponível e sem `--refresh`, ou via `http_client` caso contrário).

### Matriz de Extração dos 7 Campos Obrigatórios

| # | Campo | Origem Primária no HTML | Origem Secundária | Normalização / Regra de Limpeza | Quando usar `não disponível no HTML` |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Nome** | `RepoRef.name` da descoberta | `<strong itemprop="name">` ou `<title>` | `trim()`; sem espaços ou quebras de linha | Nunca deveria faltar se veio da descoberta; se realmente ausente, descartar item com `WARN` |
| **2** | **Dono** | `RepoRef.owner` / URL canônica | `<span itemprop="author">` ou `rel="author"` | Remover `@` se presente; renderizar sempre com **um único `@`** (`@{dono}`) | Derivado da descoberta/URL canônica |
| **3** | **URL** | URL canônica da descoberta | `<link rel="canonical">` ou `<meta property="og:url">` | Formato exato `https://github.com/{owner}/{name}` (sem `/` final, query ou fragment) | Derivado da descoberta |
| **4** | **Descrição** | Bloco visível de descrição na seção "About" (ex.: `<p>` curto logo após o cabeçalho/sidebar "About" ou `itemprop="description"`) | `<meta name="description" content="...">` ou `<meta property="og:description" content="...">` | Decodificar entidades HTML, colapsar espaços internos e aplicar `trim()`. **Aplicar filtro anti-boilerplate** abaixo. | Ausente, vazia, ou correspondente ao boilerplate padrão do GitHub |
| **5** | **Linguagens / Ferramentas** | Itens da barra/lista de linguagens visíveis no HTML (ex.: links para `?l=...` ou itens de progresso de linguagem) e tópicos (`<a>` com `href` contendo `/topics/`) | Nenhuma | Deduplicar preservando ordem de exibição. Se o HTML trouxer percentual **literal**, pode ser mantido (ex.: `Python 78.2%`). **Nunca** estimar percentuais ausentes. Unir linguagens e tópicos com `, `. | Nenhuma linguagem e nenhum tópico presentes no HTML estático |
| **6** | **Colaboradores** | Lista/links de colaboradores explicitamente expostos no HTML estático da página principal (sem requisições a endpoints internos/AJAX) | Nenhuma | Deduplicar nomes/handles encontrados no HTML e unir com `, `. | Quase sempre ausente no HTML estático na v1 — emitir `não disponível no HTML` (comportamento previsto e aceito) |
| **7** | **README.md principal** | Contêiner de README no HTML (`<article class="markdown-body">` dentro de `#readme` / bloco `readme`) | Fallback via rota estática/raw (Seção 3) | Se do HTML: converter para Markdown simples; se do raw: usar conteúdo bruto. Em ambos: aplicar rebaixamento de headings (Seção 4). | README ausente/vazio/ilegível no HTML **e** indisponível via fallback raw |

### Regra Crítica Anti-Boilerplate para Descrição
Quando um repositório público não possui descrição definida pelo autor, o GitHub frequentemente gera uma `<meta name="description">` ou `<meta property="og:description">` genérica. **Ela deve ser descartada** para cumprir a Política Anti-Invenção (`CON-05`).

Descartar descrições que correspondam (ignorando maiúsculas/minúsculas e espaços extras) aos padrões genéricos:
- `Contribute to {owner}/{name} development by creating an account on GitHub.`
- `GitHub is where people build software.` (ou variações de título/descrição institucional do GitHub)
- Qualquer sufixo redundante automático de `meta name="description"` do tipo ` - {owner}/{name}` quando o restante for apenas o nome do repositório.

Após limpar e aplicar o filtro anti-boilerplate, se o texto resultante for vazio → emitir `não disponível no HTML`.

### Critério Objetivo de README "Completo e Legível" no HTML
Considerar o README extraído do HTML como **incompleto ou ilegível** (acionando o fallback raw) quando **qualquer** uma das condições abaixo for verdadeira:
1. O contêiner de README (`#readme` / `article.markdown-body`) não existir no HTML bruto.
2. O texto interno (após remover tags, scripts e espaços) estiver vazio.
3. O contêiner exibir apenas placeholder de carregamento assíncrono/erro (ex.: elemento `include-fragment` sem conteúdo renderizado, spinner ou mensagem de erro de renderização).
4. O texto extraído parecer truncado/corrompido (ex.: falha no parser HTML→Markdown gerando resultado vazio).

> Nota: quando o HTML contiver **somente** o link para o README (sem o corpo), extrair esse link para guiar diretamente a Etapa 3.

---

## 3. Etapa 3 — Fallback do README via URL Raw

Quando o README no HTML principal for considerado incompleto ou ilegível, executar busca **estritamente sequencial** (`concorrência = 1`) por uma URL raw estática válida (`CON-02`).

### Ordem de Tentativa
1. **URL derivada do próprio HTML (preferencial):**
   Se o HTML da página do repositório contiver um link explícito para o arquivo README no padrão:
   `/{owner}/{name}/blob/{branch}/{arquivo}` (ex.: `/netoe1/get-repo-fast/blob/main/README.md`)
   Derivar a URL raw correspondente:
   `https://raw.githubusercontent.com/{owner}/{name}/{branch}/{arquivo}`
   *(Se o caminho tiver caracteres especiais, preservar a codificação de URL.)*
2. **Candidatas estáticas convencionais (quando não houver link explícito ou a tentativa 1 retornar `404`):**
   Testar na ordem, **parando no primeiro HTTP `200 OK` com conteúdo não vazio**:
   - `https://raw.githubusercontent.com/{owner}/{name}/main/README.md`
   - `https://raw.githubusercontent.com/{owner}/{name}/master/README.md`
   - `https://raw.githubusercontent.com/{owner}/{name}/main/readme.md`
   - `https://raw.githubusercontent.com/{owner}/{name}/master/readme.md`

### Regras de Cache e Resultado do Fallback
- Se uma tentativa raw retornar `200 OK` com texto legível não vazio:
  - Gravar o conteúdo bruto em `cache/{usuario}/{repo}.readme.raw.md` (exceto se já lido do cache).
  - Normalizar quebras de linha para `LF` (`\n`).
  - Encaminhar para o algoritmo de rebaixamento de headings (Seção 4).
- **Cache em reexecuções:** se `cache/{usuario}/{repo}.readme.raw.md` já existir e `--refresh` não estiver ativo, reutilizá-lo sem novas requisições HTTP.
- Se nenhuma candidata retornar `200 OK` com texto não vazio:
  - Definir `readme_markdown = null` (renderizado como `não disponível no HTML`).

> **Importante:** na v1, não usar API de árvore de arquivos nem consultar `api.github.com` para descobrir a branch padrão (`CON-01`).

---

## 4. Algoritmo de Rebaixamento de Headings do README

### Justificativa e Fórmula
No documento final, cada repositório ocupa um título de nível 2 (`## 1. {nome}`) e seu README é inserido logo abaixo de um título de nível 3 (`### README.md`).

Portanto, para não quebrar a hierarquia do Markdown consolidado, todo título de nível `L` (`1 ≤ L ≤ 6`) do README incorporado deve ser rebaixado com **deslocamento +3** e **teto em 6**:

$$L_{\text{novo}} = \min(L + 3,\; 6)$$

| Nível Original | Nível Rebaixado | Prefixo |
| :---: | :---: | :--- |
| `#` (H1) | H4 | `####` |
| `##` (H2) | H5 | `#####` |
| `###` (H3) | H6 | `######` |
| `####` (H4) | H6 | `######` |
| `#####` (H5) | H6 | `######` |
| `######` (H6) | H6 | `######` |

### Regras Obrigatórias de Segurança do Algoritmo
1. **Rastrear blocos de código cercados (*fenced code blocks*):**
   - Detectar abertura de bloco com até 3 espaços iniciais seguido de pelo menos 3 crases (```` ``` ````) ou 3 tiles (`~~~`).
   - Guardar o caractere (`\`` ou `~`) e o comprimento `M` da cerca de abertura.
   - Enquanto dentro do bloco, **não modificar nenhuma linha** — preservando integralmente comentários `#` em Python, Shell, YAML, Dockerfile, etc.
   - Fechar o bloco somente ao encontrar até 3 espaços iniciais, o **mesmo** caractere de cerca com comprimento `≥ M`, e apenas espaços até o fim da linha.
2. **Headings ATX (fora de blocos de código):**
   - Reconhecer linhas que comecem com 0 a 3 espaços, `1` a `6` caracteres `#`, seguidos obrigatoriamente de espaço, tab ou fim de linha (ex.: `#tag` sem espaço **não** é heading).
   - Substituir apenas os `#` iniciais por `min(L + 3, 6)` caracteres `#`, preservando o texto do título e eventuais espaços/âncoras.
3. **Headings Setext (fora de blocos de código):**
   - Quando uma linha de texto não vazia (que não seja régua, lista ou citação) for imediatamente seguida por uma linha contendo apenas `=` (`===`, H1) ou apenas `-` (`---`, H2), converter para ATX rebaixado:
     - `===` → `#### <texto da linha anterior>`
     - `---` → `##### <texto da linha anterior>`
   - **Distinção de régua horizontal:** se a linha anterior estiver **em branco**, `---` é uma régua horizontal e deve ser mantida intacta.
4. **Normalização de extremidades:**
   - Normalizar `\r\n` e `\r` para `\n`.
   - Remover apenas linhas em branco excessivas no início e no fim do README resultante, sem alterar linhas internas.
   - Se após normalização o texto estiver vazio, tratar como `não disponível no HTML`.

### Exemplo de Entrada → Saída

**Entrada (README bruto):**
````markdown
# Meu Projeto
Descrição breve.

## Instalação
```bash
# Instalar dependências
pip install meu-projeto
```

### Opções avançadas
Texto qualquer.

Subtítulo Setext
----------------
````

**Saída (após rebaixamento seguro):**
````markdown
#### Meu Projeto
Descrição breve.

##### Instalação
```bash
# Instalar dependências
pip install meu-projeto
```

###### Opções avançadas
Texto qualquer.

##### Subtítulo Setext
````

---

## 5. Contrato Exato do Arquivo `.md` de Saída

O arquivo gerado deve reproduzir **exatamente** a estrutura definida na Seção 7 de [../README.md](../README.md):

- **Codificação:** `UTF-8` (sem BOM).
- **Quebra de linha:** `LF` (`\n`).
- **Travessão no título:** *em-dash* (`—`, U+2014) cercado por espaços simples.
- **Data:** formato ISO `YYYY-MM-DD` (ex.: `2026-12-28`).
- **Numeração:** sequencial iniciando em `1` (`## 1. ...`, `## 2. ...`, ...).
- **Placeholders:** literalmente `não disponível no HTML` (sem aspas) quando o campo for ausente/nulo/vazio.

### Template Oficial (N ≥ 1 repositórios)

````markdown
# Catálogo de Repositórios — @{usuario}
> Gerado em: {YYYY-MM-DD} | Total: {N} repositórios públicos

## 1. {nome-do-repositorio}
- **Dono:** @{dono}
- **URL:** {url}
- **Descrição:** {descricao ou não disponível no HTML}
- **Linguagens / Ferramentas:** {lista ou não disponível no HTML}
- **Colaboradores:** {lista ou não disponível no HTML}

### README.md
{conteudo do README com headings rebaixados em nível, ou não disponível no HTML}

---

## 2. {nome-do-repositorio-2}
- **Dono:** @{dono}
- **URL:** {url}
- **Descrição:** {descricao ou não disponível no HTML}
- **Linguagens / Ferramentas:** {lista ou não disponível no HTML}
- **Colaboradores:** {lista ou não disponível no HTML}

### README.md
{conteudo do README com headings rebaixados em nível, ou não disponível no HTML}

---
````

### Caso Especial: 0 Repositórios Públicos (`N = 0`)

````markdown
# Catálogo de Repositórios — @{usuario}
> Gerado em: {YYYY-MM-DD} | Total: 0 repositórios públicos
````

Sem blocos numerados nem separador `---`.
