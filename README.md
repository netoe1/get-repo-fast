# get-repo-fast

Exportador de repositórios públicos do GitHub (via HTML público e rotas estáticas/raw) para um único arquivo Markdown (`.md`) consolidado, formatado para servir como **contexto para LLMs** (resumir projetos, auditar portfólios, gerar documentação ou responder perguntas técnicas).

> **Status atual:** especificação **v1 concluída** em [`.specs/`](.specs/README.md). A implementação ainda não foi iniciada — o plano ordenado de tarefas está em [`.specs/05-implementation-tasks.md`](.specs/05-implementation-tasks.md).

---

## Princípios e Restrições da v1

A v1 segue cinco restrições inegociáveis (detalhadas em [`.specs/01-requirements.md`](.specs/01-requirements.md)):

- **Sem API oficial (`CON-01`):** proibido consumir REST API (`api.github.com`) ou GraphQL do GitHub.
- **Somente HTML/raw público (`CON-02`):** apenas requisições HTTP `GET` a páginas públicas e rotas estáticas/raw associadas quando necessário.
- **Sem browser headless (`CON-03`):** não usa Playwright, Selenium, Puppeteer nem engenharia reversa de rotas internas/privadas.
- **Concorrência = 1 (`CON-04`):** execução estritamente sequencial para reduzir risco de bloqueio temporário por frequência.
- **Política Anti-Invenção (`CON-05`):** qualquer dado não comprovadamente presente no HTML/raw é preenchido literalmente como **`não disponível no HTML`** — sem inferências, estimativas ou dados sintéticos.

---

## Como Funciona (Fluxo v1)

1. **Descoberta paginada:** realiza `GET` sequencial em `https://github.com/{usuario}?tab=repositories&page={n}`, extraindo links de repositórios com deduplicação e parada determinística.
2. **Coleta com cache em disco:** para cada repositório descoberto, lê do cache local (`cache/{usuario}/{repo}.html`) quando disponível ou faz `GET` na página principal e salva apenas respostas HTTP `200 OK` (sem TTL nem ETag).
3. **Parsing minimalista:** extrai apenas padrões estruturais simples (links de repositório, tags `meta`, barra de linguagens/tópicos e contêiner de README), descartando a descrição boilerplate padrão do GitHub.
4. **Fallback raw do `README.md`:** se o corpo do README não vier completo ou legível no HTML principal, tenta rotas estáticas/raw (`https://raw.githubusercontent.com/...`) em ordem sequencial.
5. **Rebaixamento seguro de headings:** desloca os títulos do README incorporado (`#` → `####`, `##` → `#####`, `###..######` → `######`) para preservar a hierarquia sob `### README.md`, sem alterar blocos de código cercados.
6. **Resiliência e falha isolada:** aplica `timeout`, pausa entre requisições reais e retry simples para HTTP `429`/erros transitórios. Uma falha em um repositório individual registra aviso claro em `stderr` e **não aborta** a geração do catálogo inteiro.

---

## Campos Coletados e Formato de Saída

Cada repositório no arquivo final reúne **7 campos**:

1. **Nome** — identificador da listagem/página do repositório
2. **Dono** — exibido como `@{dono}`
3. **URL** — `https://github.com/{usuario}/{repo}`
4. **Descrição** — descrição real visível/meta, ou `não disponível no HTML`
5. **Linguagens / Ferramentas** — linguagens e tópicos visíveis no HTML (sem percentuais estimados), ou `não disponível no HTML`
6. **Colaboradores** — quando exposto no HTML estático (esperado quase sempre como `não disponível no HTML` na v1)
7. **README.md principal** — corpo do README com headings rebaixados, ou `não disponível no HTML`

### Exemplo do `.md` Consolidado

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
````

Para usuários sem repositórios públicos (`N = 0`), o arquivo contém apenas o cabeçalho com `Total: 0 repositórios públicos`.

---

## Contrato de CLI (Planejado na v1)

> A interface abaixo reflete o contrato especificado em [`.specs/02-architecture.md`](.specs/02-architecture.md); ainda não há código executável implementado neste repositório.

```text
get-repo-fast <usuario> [opções]
```

| Flag | Padrão | Descrição |
| :--- | :--- | :--- |
| `-o, --output <arquivo>` | `{usuario}-repos.md` | Caminho do arquivo Markdown consolidado de saída |
| `--cache-dir <diretorio>` | `./cache` | Diretório raiz para leitura e escrita do cache em disco |
| `--refresh` | `false` | Ignora leitura do cache, executa novos `GET` e sobrescreve em `200 OK` |
| `--timeout <segundos>` | `15` | Timeout das requisições HTTP |
| `--delay <segundos>` | `1.0` | Pausa mínima entre requisições HTTP reais consecutivas |
| `--max-retries <n>` | `3` | Tentativas extras em HTTP `429`/`5xx` e falhas transitórias |

---

## Stack e Guia de Tecnologias

A v1 será implementada em **Python 3.11+** com foco em simplicidade, empacotamento limpo e zero navegador headless:

| Ferramenta | Papel na v1 |
| :--- | :--- |
| **`pipenv`** (`Pipfile` + `Pipfile.lock`) | Gerenciamento de ambiente virtual e dependências |
| **`pyproject.toml`** | Empacotamento PEP 621 e entry point CLI `get-repo-fast` |
| **`httpx` (síncrono)** | Requisições `GET` sequenciais (`httpx.Client`) e testes offline (`MockTransport`) |
| **`beautifulsoup4` (`html.parser`)** | Parsing minimalista do HTML público |
| **`pytest`** | Suíte de testes offline (`TC-01`..`TC-16`) |
| **`ruff`** | Lint e formatação de código |

> Novo em alguma dessas ferramentas ou conceitos? Consulte o guia didático em **[`docs/tech-stack.md`](docs/tech-stack.md)** — ele explica o que é cada biblioteca, por que foi escolhida e como funciona na prática.

---

## Especificações e Documentação (`.specs/`)

| Documento | Conteúdo |
| :--- | :--- |
| [`.specs/README.md`](.specs/README.md) | Índice central, rastreabilidade e glossário da v1 |
| [`.specs/01-requirements.md`](.specs/01-requirements.md) | Objetivo, restrições (`CON-01`..`CON-05`), requisitos (`RF`/`RNF`), escopo e critérios de aceitação |
| [`.specs/02-architecture.md`](.specs/02-architecture.md) | Fluxo sequencial, módulos, modelos conceituais, CLI, cache e matriz de falhas |
| [`.specs/03-collection-and-parsing.md`](.specs/03-collection-and-parsing.md) | Paginação, parsing por campo, fallback raw, rebaixamento de headings e template do `.md` |
| [`.specs/04-test-plan.md`](.specs/04-test-plan.md) | Estratégia de testes offline, casos `TC-01`..`TC-16` e rastreabilidade |
| [`.specs/05-implementation-tasks.md`](.specs/05-implementation-tasks.md) | Tarefas ordenadas (`TASK-01`..`TASK-09`), dependências e Definição de Pronto (DoD) |

---

## Próximos Passos

A implementação segue o plano em [`.specs/05-implementation-tasks.md`](.specs/05-implementation-tasks.md):

1. **`TASK-01`:** inicializar o projeto Python já definido (`pipenv`, `pyproject.toml`, `httpx`, `beautifulsoup4`, `pytest` e `ruff`) sem SDK de API GitHub nem browser headless.
2. **`TASK-02` a `TASK-08`:** implementar CLI/logger, cliente HTTP sequencial, cache em disco, parser de descoberta, parser de repositório, processador de README e renderizador Markdown com escrita atômica.
3. **`TASK-09`:** validar a suíte automatizada offline (`TC-01`..`TC-16`) cobrindo conformidade de formato, ausência de API oficial e `concorrência = 1`.
