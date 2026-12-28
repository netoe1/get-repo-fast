# 04 — Plano de Testes (v1)

Este documento define a estratégia de testes, o catálogo de casos de teste (`TC-01`..`TC-16`) e a matriz de rastreabilidade para validar a v1 do `get-repo-fast` contra todos os requisitos de [01-requirements.md](01-requirements.md).

---

## 1. Estratégia de Testes

1. **Testes automatizados 100% offline (obrigatórios):**
   - Utilizar **fixtures HTML/raw locais** salvas no diretório de testes (cobrindo variações realistas de listagem, páginas completas, páginas minimalistas, boilerplate de descrição, README incompleto e blocos de código).
   - Utilizar um **servidor HTTP stub/mock local** (ou transporte HTTP fake injetável) capaz de:
     - Registrar todas as URLs requisitadas (para comprovar ausência de `api.github.com` e rotas GraphQL).
     - Rastrear **concorrência máxima em voo** (para comprovar `concorrência = 1`).
     - Simular códigos HTTP (`200`, `404`, `429` com e sem `Retry-After`, `500`, `503`) e timeouts.
   - Os testes automatizados **não devem depender** de acesso à internet nem da disponibilidade do GitHub.
2. **Teste de fumaça (smoke test) manual/opcional:**
   - Executável sob demanda contra um perfil público pequeno no GitHub para confirmar que o parsing minimalista continua compatível com o HTML público atual, respeitando `delay >= 1.0s` e `concorrência = 1`.

---

## 2. Catálogo de Casos de Teste

| ID | Título | Cenário / Entrada | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **`TC-01`** | Descoberta paginada e deduplicação | 3 páginas HTML de `?tab=repositories`: pág. 1 com 2 repos + link `next`; pág. 2 com 1 repo novo + 1 duplicado + link `next`; pág. 3 com 1 repo novo sem link `next`. | Lista final com exatamente **4** repositórios únicos na ordem de descoberta; requisição para na pág. 3 (não busca pág. 4). |
| **`TC-02`** | Usuário com 0 repositórios públicos | Página 1 retorna HTTP `200 OK` sem nenhum link de repositório. | Arquivo `.md` gerado com `# Catálogo de Repositórios — @{usuario}` e `> Gerado em: {YYYY-MM-DD} \| Total: 0 repositórios públicos`, sem blocos numerados; exit code `0`. |
| **`TC-03`** | Usuário inexistente (HTTP `404`) | Página 1 da descoberta retorna HTTP `404`. | Sem retry para `404`; erro registrado em `stderr`; nada gravado no cache; nenhum `.md` criado; exit code `1`. |
| **`TC-04`** | Extração completa de todos os campos | Fixture de repo contendo nome, dono, URL canônica, descrição real, barra de linguagens, tópicos, colaboradores estáticos e README completo no HTML. | Todos os 7 campos extraídos corretamente, URL normalizada, dono com um único `@`, linguagens/tópicos unidos sem duplicatas e sem percentuais inventados. |
| **`TC-05`** | Política Anti-Invenção (campos ausentes) | Fixture de repo sem descrição, sem linguagens/tópicos, sem colaboradores e sem README. | Campos preenchidos literalmente com `não disponível no HTML` (grafia exata com acentos e `HTML` maiúsculo); nenhum texto sintético. |
| **`TC-06`** | Descarte de `meta description` boilerplate | Fixture de repo sem descrição visível na seção "About", mas com `<meta name="description" content="Contribute to user/repo development by creating an account on GitHub.">`. | Boilerplate detectado e descartado; campo **Descrição** sai literalmente como `não disponível no HTML`. |
| **`TC-07`** | Fallback raw do README | HTML principal do repo não traz o corpo completo do README (vazio ou placeholder de carregamento), mas rota raw derivada (`blob/main/README.md` → `raw.githubusercontent.com/...`) ou candidata retorna `200 OK`. | Sistema executa `GET` raw sequencial, grava `cache/{usuario}/{repo}.readme.raw.md`, rebaixa headings e inclui o conteúdo no `.md`. |
| **`TC-08`** | README ausente no HTML e no raw | HTML principal sem README legível e todas as candidatas raw retornam `404`. | Sem erro fatal; campo `### README.md` recebe `não disponível no HTML`; `404` não é gravado em cache. |
| **`TC-09`** | Rebaixamento seguro de headings | README contendo `# H1`, `## H2`, `### H3`, `#### H4`, título Setext (`===` e `---`), régua horizontal `---` após linha em branco, e `# comentário` dentro de bloco cercado (```` ``` ```` e `~~~`). | Títulos viram `#### H1`, `##### H2`, `###### H3`, `###### H4`, Setext `####`/`#####`; régua horizontal preservada; `# comentário` dentro de blocos de código permanece intocado. |
| **`TC-10`** | Cache em disco (`HIT` sem HTTP) | Executar pipeline 2 vezes sobre o mesmo diretório de cache sem `--refresh`. | 1ª execução cria `_pages/page-{n}.html`, `{repo}.html` (e `{repo}.readme.raw.md` quando usado). 2ª execução faz **0 requisições HTTP** e gera `.md` byte a byte idêntico. |
| **`TC-11`** | Flag `--refresh` | Cache pré-populado com conteúdo antigo; executar novamente com `--refresh` contra servidor mock com conteúdo novo. | Sistema ignora leitura do cache, executa novos `GET`, sobrescreve os arquivos em cache e o `.md` final reflete o conteúdo novo. |
| **`TC-12`** | Cache não persiste erros | Servidor mock retorna `429`, `503`, `404` e timeout em requisições diferentes. | Nenhum arquivo de cache é criado (nem sobrescreve cache anterior válido) para respostas diferentes de `200 OK` ou timeouts. |
| **`TC-13`** | Retry em HTTP `429` | Repositório retorna `429` na 1ª tentativa (com `Retry-After: 0` ou valor curto no stub) e `200 OK` na 2ª tentativa. | Cliente HTTP respeita pausa, executa retry (`1/max_retries`), registra `WARN` em `stderr`, obtém `200 OK`, salva no cache e conclui normalmente. |
| **`TC-14`** | Falha isolada em 1 de 3 repositórios | Usuário com 3 repos (`repo-1`, `repo-2`, `repo-3`): `repo-2` retorna `500` em todas as tentativas; `repo-1` e `repo-3` retornam `200 OK`. | Log `WARN` claro para `repo-2`; `.md` contém todos os 3 blocos (`repo-1` e `repo-3` completos; `repo-2` com `Nome`, `Dono`, `URL` e `não disponível no HTML` nos demais); exit code `0`. |
| **`TC-15`** | Formato exato, zero API e concorrência = 1 | Execução ponta a ponta com servidor mock instrumentado que registra URLs e requisições simultâneas. | (a) `.md` bate exatamente com o template da Seção 7 de [../README.md](../README.md) (UTF-8, LF, em-dash `—`, data `YYYY-MM-DD`, contagem exata); (b) zero requisições para `api.github.com` ou `/graphql`; (c) concorrência máxima observada **= 1**. |
| **`TC-16`** | Proteção contra *path traversal* | Tentar passar usuário `../evil`, `user/sub`, ou fixture contendo link malicioso de repo `../../etc/passwd`. | CLI rejeita usuário inválido com exit code `2`; `discovery_parser` / `disk_cache` rejeita nomes de repo com `..` ou separadores, impedindo qualquer acesso fora de `{cache_dir}`. |

---

## 3. Matriz de Rastreabilidade (`CON` / `RF` / `RNF` ↔ `TC`)

| Requisito | Descrição Curta | Casos de Teste |
| :--- | :--- | :--- |
| **`CON-01`** | Sem REST API / GraphQL | `TC-15` |
| **`CON-02`** | Apenas HTML/raw público via `GET` | `TC-04`, `TC-07`, `TC-15` |
| **`CON-03`** | Sem browser headless / rotas internas | Inspeção de dependências e revisão na `TASK-01`/`TASK-09` |
| **`CON-04`** / **`RNF-01`** | Concorrência estritamente = 1 | `TC-15` |
| **`CON-05`** | Política Anti-Invenção (`não disponível no HTML`) | `TC-05`, `TC-06`, `TC-08`, `TC-14` |
| **`RF-01`** | Descoberta paginada | `TC-01`, `TC-02`, `TC-03` |
| **`RF-02`** | Coleta sequencial por repositório | `TC-04`, `TC-15` |
| **`RF-03`** | Extração minimalista dos 7 campos | `TC-04`, `TC-05`, `TC-06` |
| **`RF-04`** | Fallback raw do README | `TC-07`, `TC-08` |
| **`RF-05`** | Preenchimento literal `não disponível no HTML` | `TC-05`, `TC-06`, `TC-08`, `TC-14` |
| **`RF-06`** | Cache em disco + `--refresh` | `TC-10`, `TC-11`, `TC-12` |
| **`RF-07`** | Rebaixamento seguro de headings | `TC-09` |
| **`RF-08`** | Geração do `.md` consolidado | `TC-02`, `TC-15` |
| **`RF-09`** | Timeout, retry `429` e falha isolada | `TC-03`, `TC-13`, `TC-14` |
| **`RNF-02`** | Parsing minimalista e resiliente | `TC-01`, `TC-04`, `TC-06` |
| **`RNF-03`** | Determinismo e idempotência | `TC-10`, `TC-15` |
| **`RNF-04`** | Segurança de caminhos de cache | `TC-16` |
| **`RNF-05`** | Observabilidade em `stderr` | `TC-03`, `TC-13`, `TC-14` |
| **`RNF-06`** | Escrita segura UTF-8 / LF | `TC-15` |

---

## 4. Critério de Aprovação da v1

A implementação da v1 é considerada pronta quando:
1. Todos os testes automatizados `TC-01`..`TC-16` passarem offline sem falhas intermitentes.
2. Nenhuma dependência de REST/GraphQL, token GitHub ou browser headless existir no repositório.
3. A saída do smoke test manual (quando executado) não contiver campos inventados e reproduzir fielmente o template da Seção 7 de [../README.md](../README.md).
