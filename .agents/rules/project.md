---
trigger: always_on
description: Regras unificadas do get-repo-fast v1 (specs, restrições CON-01..CON-05, stack Python/pipenv, estilo, testes e Git)
---

# Regras do Projeto (`get-repo-fast` v1)

> Itens marcados como `[A CONFIRMAR]` ainda podem ser ajustados na conversa.

## 1. Fonte da Verdade (`.specs/`)

Antes de implementar, refatorar ou alterar comportamento, consulte as especificações em `.specs/` (não contradiga nem relaxe nenhuma regra sem aprovação explícita do usuário):

- [../../.specs/README.md](../../.specs/README.md) — índice, rastreabilidade e glossário
- [../../.specs/01-requirements.md](../../.specs/01-requirements.md) — requisitos (`RF`/`RNF`), restrições (`CON`) e critérios de aceitação
- [../../.specs/02-architecture.md](../../.specs/02-architecture.md) — módulos, CLI, cache em disco e matriz de falhas
- [../../.specs/03-collection-and-parsing.md](../../.specs/03-collection-and-parsing.md) — paginação, parsing, fallback raw, rebaixamento de headings e formato do `.md`
- [../../.specs/04-test-plan.md](../../.specs/04-test-plan.md) — casos de teste offline (`TC-01`..`TC-16`)
- [../../.specs/05-implementation-tasks.md](../../.specs/05-implementation-tasks.md) — tarefas ordenadas (`TASK-01`..`TASK-09`)

## 2. Restrições Inegociáveis (`CON-01`..`CON-05`)

1. **`CON-01` — Sem API oficial:** proibido consumir REST API (`api.github.com`) ou GraphQL do GitHub, e proibido usar tokens de API.
2. **`CON-02` — Somente HTML/raw público:** usar exclusivamente requisições HTTP `GET` em páginas públicas (`https://github.com/...`) e rotas estáticas/raw (`https://raw.githubusercontent.com/...`) quando necessário.
3. **`CON-03` — Sem browser headless ou rotas internas:** proibido usar Playwright, Selenium, Puppeteer ou fazer engenharia reversa de endpoints internos/privados/AJAX.
4. **`CON-04` — Concorrência = 1:** execução estritamente sequencial (no máximo 1 requisição HTTP em voo por vez).
5. **`CON-05` — Política Anti-Invenção:** qualquer dado ausente, ilegível ou boilerplate descartado deve sair literalmente como `não disponível no HTML` (minúsculo com acentos e `HTML` maiúsculo), sem inferências, estimativas ou dados sintéticos.

## 3. Stack, Estilo e Testes

- **Runtime e empacotamento:** Python 3.11+ (ambiente atual: Python 3.14), empacotável via `pyproject.toml` com entry point CLI `get-repo-fast`.
- **Ambiente e dependências:** `pipenv` (`Pipfile` + `Pipfile.lock`).
- **Cliente HTTP síncrono:** `httpx` em modo estritamente síncrono (`httpx.Client`) ou `requests`, respeitando `CON-01`..`CON-04` (`[A CONFIRMAR]`).
- **Parser HTML minimalista:** `beautifulsoup4` com `html.parser` nativo (zero browser headless).
- **Estilo:** PEP 8, type hints obrigatórios nas assinaturas públicas, módulos coesos alinhados a `.specs/02-architecture.md` e logs exclusivamente em `stderr` (`INFO`, `WARN`, `ERROR`). Linter/formatador: `ruff` (`[A CONFIRMAR]`).
- **Testes:** `pipenv run pytest` cobrindo `TC-01`..`TC-16` com fixtures HTML/raw locais (100% offline, zero acesso à rede).

## 4. Git e Autonomia

- **Commits sequenciais e atômicos:** uma unidade lógica por commit em ordem de dependência, no padrão Conventional Commits (`<tipo>(<escopo opcional>): <descrição imperativa curta>` — tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `ci`, `build`).
- **Push obrigatório:** após concluir e validar a sequência de commits, executar `git push` e confirmar sincronização.
- **Idioma dos commits:** inglês por padrão (`[A CONFIRMAR: inglês vs. pt-BR]`).
- **Branches:** `main` (`[A CONFIRMAR: direto na main vs. feature branches]`).
- **Comunicação e autonomia:** responder e documentar em pt-BR; executar direto dentro do escopo acordado e parar para perguntar antes de alterar `.specs/` ou qualquer decisão que possa violar `CON-01`..`CON-05`. Resumos finais concisos listando arquivos alterados, testes executados e commits/push.

## 5. Skills Disponíveis

- [python](../skills/python/SKILL.md) — convenções Python, `pipenv`, HTTP síncrono, parsing HTML e `pytest`
- [git](../skills/git/SKILL.md) — commits sequenciais (Conventional Commits) e push
- [github](../skills/github/SKILL.md) — CI offline, Issues, PRs, tags e releases no GitHub
- [spec-driven-development](../skills/spec-driven-development/SKILL.md) — ciclo `Spec -> Plan -> Implement -> Verify` e execução de `TASK-01`..`TASK-09`
