# 05 — Plano de Tarefas de Implementação (v1)

Plano ordenado para implementar a v1 do `get-repo-fast` seguindo rigorosamente as especificações de [01-requirements.md](01-requirements.md), [02-architecture.md](02-architecture.md), [03-collection-and-parsing.md](03-collection-and-parsing.md) e [04-test-plan.md](04-test-plan.md).

> **Princípio:** nenhuma tarefa deve introduzir API oficial (`CON-01`), browser headless (`CON-03`) ou concorrência maior que `1` (`CON-04`).

---

## Ordem de Execução e Dependências

```mermaid
flowchart LR
    T1[TASK-01: Stack e Setup] --> T2[TASK-02: CLI e Logger]
    T1 --> T3[TASK-03: HTTP Sequencial]
    T1 --> T4[TASK-04: Cache em Disco]
    T2 --> T5[TASK-05: Discovery Parser]
    T3 --> T5
    T4 --> T5
    T5 --> T6[TASK-06: Repo Parser]
    T6 --> T7[TASK-07: README Processor]
    T7 --> T8[TASK-08: Markdown Renderer]
    T8 --> T9[TASK-09: Suite TC-01..16]
```

---

## Lista Detalhada de Tarefas

### `TASK-01` — Decisão de Stack e Estrutura Inicial do Projeto
- **Objetivo:** escolher e documentar explicitamente a linguagem de programação, gerenciador de dependências, biblioteca minimalista de parsing HTML (sem browser headless) e framework de testes; criar o esqueleto de diretórios do código-fonte e de testes.
- **Dependências:** nenhuma.
- **Impacto:** arquivo de configuração/manifesto da stack escolhida, estrutura inicial de módulos e diretório de fixtures de teste.
- **Definição de Pronto (DoD):**
  - Decisão de stack registrada (justificando leveza, HTTP síncrono e parser HTML simples).
  - Confirmado zero uso de SDKs de API do GitHub e zero uso de Playwright/Selenium/Puppeteer (`CON-01`, `CON-03`).
  - Comando do runner de testes executa limpo (mesmo que com teste inicial vazio/placeholder).

---

### `TASK-02` — Módulo de CLI, Validação de Entrada e Logger
- **Objetivo:** implementar `cli` e `logger` conforme Seções 4 e 7 de [02-architecture.md](02-architecture.md).
- **Dependências:** `TASK-01`.
- **Impacto:** módulos `cli` e `logger`.
- **Definição de Pronto (DoD):**
  - Parseia `<usuario>`, `-o/--output`, `--cache-dir`, `--refresh`, `--timeout`, `--delay` e `--max-retries` com os valores padrão especificados.
  - Normaliza `@usuario` → `usuario` e rejeita entradas inválidas (incluindo *path traversal*) com código de saída `2`.
  - Logger emite níveis `INFO`, `WARN` e `ERROR` exclusivamente em `stderr`.

---

### `TASK-03` — Cliente HTTP Sequencial com Timeout, Delay e Retry
- **Objetivo:** implementar `http_client` síncrono (`concorrência = 1`) com timeout explícito, `User-Agent`, *politeness delay* entre requisições reais e retry simples para HTTP `429`, `502`, `503`, `504` e falhas transitórias.
- **Dependências:** `TASK-01`.
- **Impacto:** módulo `http_client`.
- **Definição de Pronto (DoD):**
  - Apenas método `GET` suportado; nenhuma chamada paralela possível (`CON-04`).
  - Respeita `Retry-After` numérico (com teto de segurança) e fallback para backoff simples (`2s`, `5s`, `10s`).
  - Não faz retry em `400`/`404`.
  - Emite logs `WARN` claros em cada retry.

---

### `TASK-04` — Módulo de Cache em Disco Simplificado
- **Objetivo:** implementar `disk_cache` para leitura/escrita de respostas brutas `200 OK` em `cache/{usuario}/_pages/page-{n}.html`, `cache/{usuario}/{repo}.html` e `cache/{usuario}/{repo}.readme.raw.md`.
- **Dependências:** `TASK-01`.
- **Impacto:** módulo `disk_cache`.
- **Definição de Pronto (DoD):**
  - Sem TTL e sem ETag (`RF-06`).
  - Flag `refresh=true` ignora leitura e sobrescreve o arquivo apenas em novo `200 OK`, sem destruir cache antigo em caso de falha.
  - Validação/sanitização impede *path traversal* para fora de `{cache_dir}` (`RNF-04`).
  - Não grava respostas de erro (`404`, `429`, `5xx`, timeouts).

---

### `TASK-05` — Parser Minimalista de Descoberta Paginada
- **Objetivo:** implementar `discovery_parser` e o loop paginado de `?tab=repositories&page={n}` conforme Seção 1 de [03-collection-and-parsing.md](03-collection-and-parsing.md).
- **Dependências:** `TASK-02`, `TASK-03`, `TASK-04`.
- **Impacto:** módulo `discovery_parser` e orquestração no `cli`.
- **Definição de Pronto (DoD):**
  - Extrai `(owner, name, url)` com deduplicação em ordem estável.
  - Para corretamente quando: 0 repos na página, sem novos repos ou sem link `next` (mais guarda anti-loop).
  - HTTP `404` ou falha fatal na página 1 retorna exit code `1`; falha na página `n > 1` emite `WARN` e prossegue com o já descoberto.

---

### `TASK-06` — Parser Minimalista da Página do Repositório
- **Objetivo:** implementar `repo_parser` cobrindo os 7 campos obrigatórios, descarte de boilerplate de descrição e detecção objetiva de README completo/legível conforme Seção 2 de [03-collection-and-parsing.md](03-collection-and-parsing.md).
- **Dependências:** `TASK-05`.
- **Impacto:** módulo `repo_parser`.
- **Definição de Pronto (DoD):**
  - Extrai Nome, Dono, URL canônica, Descrição (sem boilerplate), Linguagens / Ferramentas (sem percentuais estimados), Colaboradores (se estático no HTML) e conteúdo/estado do README.
  - Campos ausentes retornam `null`/vazio (sem inventar texto).
  - Falha no parsing de um repositório é isolada com log `WARN`, sem abortar o catálogo.

---

### `TASK-07` — Processador de README (Fallback Raw e Rebaixamento de Headings)
- **Objetivo:** implementar `readme_processor`: conversão simplificada HTML→Markdown quando o README vier da página principal, fallback sequencial via URLs raw estáticas quando incompleto/ilegível e rebaixamento seguro de headings conforme Seções 3 e 4 de [03-collection-and-parsing.md](03-collection-and-parsing.md).
- **Dependências:** `TASK-06`.
- **Impacto:** módulo `readme_processor`.
- **Definição de Pronto (DoD):**
  - Tenta URL raw derivada de link `blob` no HTML antes das candidatas convencionais (`main/README.md`, `master/README.md`, `main/readme.md`, `master/readme.md`).
  - Reutiliza/grava `cache/{usuario}/{repo}.readme.raw.md` somente para `200 OK`.
  - Aplica `min(L + 3, 6)` em headings ATX e Setext, preservando intactos blocos de código cercados (```` ``` ```` e `~~~`) e réguas horizontais `---`.

---

### `TASK-08` — Renderizador Markdown e Escrita Atômica
- **Objetivo:** implementar `markdown_renderer` e o fluxo completo de gravação do arquivo `.md` consolidado conforme Seção 5 de [03-collection-and-parsing.md](03-collection-and-parsing.md).
- **Dependências:** `TASK-07`.
- **Impacto:** módulo `markdown_renderer` e finalização da orquestração no `cli`.
- **Definição de Pronto (DoD):**
  - Produz saída exata no formato da Seção 7 de [../README.md](../README.md) (incluindo caso especial `N = 0`).
  - Converte todo campo ausente/nulo/vazio literalmente para `não disponível no HTML`.
  - Grava em `UTF-8` sem BOM com quebras `LF` (`\n`), usando escrita atômica (temporário + rename).
  - Emite resumo final em `stderr` (total, falhas isoladas, caminho do arquivo).

---

### `TASK-09` — Suíte de Testes Offline (`TC-01`..`TC-16`) e Validação Final
- **Objetivo:** criar fixtures HTML/raw, servidor HTTP stub/mock local e implementar todos os casos de teste definidos em [04-test-plan.md](04-test-plan.md); opcionalmente executar um smoke test controlado.
- **Dependências:** `TASK-08`.
- **Impacto:** diretório de testes e fixtures locais.
- **Definição de Pronto (DoD):**
  - `TC-01`..`TC-16` passam de forma determinística e 100% offline.
  - Comprovado em teste: zero chamadas a `api.github.com` / GraphQL e concorrência máxima observada `= 1`.
  - Checklist de conformidade com [01-requirements.md](01-requirements.md) verificado e aprovado.
