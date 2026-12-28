# Especificações v1 — `get-repo-fast`

Índice central da especificação técnica v1 do projeto **`get-repo-fast`**, um exportador de repositórios públicos do GitHub via HTML bruto para um único arquivo Markdown (`.md`) otimizado como contexto para LLMs.

> **Fonte da verdade:** [../README.md](../README.md)  
> **Escopo:** v1 (coleta sequencial via HTML público e rotas estáticas/raw)  
> **Nota de stack:** Este conjunto de especificações é **agnóstico de linguagem e stack**. A escolha da linguagem, bibliotecas e ferramentas de build/teste deve ser registrada explicitamente como decisão prévia na `TASK-01` em [05-implementation-tasks.md](05-implementation-tasks.md).

---

## Documentos da Especificação

| Documento | Papel | Conteúdo Principal |
| :--- | :--- | :--- |
| [01-requirements.md](01-requirements.md) | Requisitos e Escopo | Objetivo, restrições duras (`CON-01`..`CON-05`), requisitos funcionais (`RF-01`..`RF-09`), não-funcionais (`RNF-01`..`RNF-06`), fora de escopo e critérios de aceitação |
| [02-architecture.md](02-architecture.md) | Arquitetura e Contratos | Diagrama de fluxo sequencial, módulos, modelos de dados conceituais, contrato da CLI, cache em disco e matriz de resiliência/falhas |
| [03-collection-and-parsing.md](03-collection-and-parsing.md) | Coleta, Parsing e Saída | Descoberta paginada, extração minimalista por campo, descarte de boilerplate, fallback raw do README, rebaixamento seguro de headings e template exato do `.md` |
| [04-test-plan.md](04-test-plan.md) | Plano de Testes | Estratégia offline com fixtures e HTTP mock, casos de teste (`TC-01`..`TC-16`) e matriz de rastreabilidade |
| [05-implementation-tasks.md](05-implementation-tasks.md) | Plano de Implementação | Tarefas ordenadas (`TASK-01`..`TASK-09`), dependências, módulos impactados e Definição de Pronto (DoD) |

---

## Rastreabilidade com o `README.md`

| Seção em [../README.md](../README.md) | Tema | Documentos e IDs Relacionados |
| :--- | :--- | :--- |
| **1. Objetivo** | Gerar `.md` único consolidado para contexto de LLMs | [01-requirements.md](01-requirements.md) (`RF-08`) · [03-collection-and-parsing.md](03-collection-and-parsing.md) · [04-test-plan.md](04-test-plan.md) (`TC-15`) |
| **2. Restrições** | Sem API oficial, só HTML/raw via `GET`, sem headless, concorrência = 1 | [01-requirements.md](01-requirements.md) (`CON-01`..`CON-04`, `RNF-01`) · [02-architecture.md](02-architecture.md) · [04-test-plan.md](04-test-plan.md) (`TC-15`) · [05-implementation-tasks.md](05-implementation-tasks.md) (`TASK-03`) |
| **3. Estratégia de Coleta** | Descoberta paginada, coleta por repo, fallback raw do README, parsing minimalista | [01-requirements.md](01-requirements.md) (`RF-01`..`RF-04`, `RNF-02`) · [03-collection-and-parsing.md](03-collection-and-parsing.md) · [04-test-plan.md](04-test-plan.md) (`TC-01`..`TC-04`, `TC-07`, `TC-08`) · [05-implementation-tasks.md](05-implementation-tasks.md) (`TASK-05`..`TASK-07`) |
| **4. Cache em Disco (Simplificado)** | Chave simples em disco, flag de atualização forçada, sem TTL/ETag | [01-requirements.md](01-requirements.md) (`RF-06`, `RNF-04`) · [02-architecture.md](02-architecture.md) · [04-test-plan.md](04-test-plan.md) (`TC-10`..`TC-12`, `TC-16`) · [05-implementation-tasks.md](05-implementation-tasks.md) (`TASK-04`) |
| **5. Campos Coletados e Política Anti-Invenção** | 7 campos obrigatórios e preenchimento literal `não disponível no HTML` | [01-requirements.md](01-requirements.md) (`CON-05`, `RF-03`, `RF-05`, `RF-07`) · [03-collection-and-parsing.md](03-collection-and-parsing.md) · [04-test-plan.md](04-test-plan.md) (`TC-04`..`TC-06`, `TC-08`, `TC-09`) · [05-implementation-tasks.md](05-implementation-tasks.md) (`TASK-06`, `TASK-07`) |
| **6. Resiliência e Tratamento de Erros** | Timeouts, pausa/retry em `429`, falha isolada sem abortar o catálogo | [01-requirements.md](01-requirements.md) (`RF-09`, `RNF-05`) · [02-architecture.md](02-architecture.md) · [04-test-plan.md](04-test-plan.md) (`TC-03`, `TC-13`, `TC-14`) · [05-implementation-tasks.md](05-implementation-tasks.md) (`TASK-02`, `TASK-03`) |
| **7. Estrutura do Arquivo `.md` de Saída** | Template oficial do catálogo consolidado | [01-requirements.md](01-requirements.md) (`RF-08`, `RNF-03`, `RNF-06`) · [03-collection-and-parsing.md](03-collection-and-parsing.md) · [04-test-plan.md](04-test-plan.md) (`TC-02`, `TC-15`) · [05-implementation-tasks.md](05-implementation-tasks.md) (`TASK-08`) |

---

## Glossário

| Termo | Definição |
| :--- | :--- |
| **HTML bruto** | Resposta textual retornada diretamente por uma requisição HTTP `GET` a páginas públicas do GitHub, sem execução de JavaScript. |
| **Rota raw** | Endpoint estático público de arquivo bruto do GitHub (`https://raw.githubusercontent.com/{usuario}/{repo}/{branch}/{arquivo}`), usado como fallback para o `README.md`. |
| **Política Anti-Invenção** | Regra obrigatória da v1 pela qual qualquer dado ausente, ilegível ou não comprovado no HTML/raw deve ser preenchido literalmente com `não disponível no HTML`, sem inferências, estimativas ou texto sintético. |
| **Falha isolada** | Erro de rede, HTTP ou parsing restrito a um repositório individual que gera aviso claro em log, mas **não interrompe** a coleta dos demais nem a geração do arquivo `.md`. |
| **Rebaixamento de headings** | Deslocamento do nível dos títulos Markdown (`#` → `####`, `##` → `#####`, `###..######` → `######`) do `README.md` incorporado para preservar a hierarquia do catálogo consolidado. |
| **Cache em disco** | Armazenamento local simplificado das respostas HTTP `200 OK` brutas em `cache/{usuario}/...`, reutilizado entre execuções sem TTL nem ETag, e ignorado apenas quando `--refresh` é informado. |

---

## Restrições Inegociáveis (Resumo Rápido)

1. **`CON-01`:** Zero uso de REST API (`api.github.com`) ou GraphQL do GitHub.
2. **`CON-02`:** Apenas HTML público via `GET` e rotas estáticas/raw associadas quando necessário.
3. **`CON-03`:** Sem browser headless (Playwright, Selenium, Puppeteer) nem engenharia reversa de rotas internas.
4. **`CON-04`:** Concorrência estritamente igual a `1` (execução 100% sequencial).
5. **`CON-05`:** Dados ausentes preenchidos literalmente como `não disponível no HTML`.

Os detalhes completos de cada restrição estão em [01-requirements.md](01-requirements.md).
