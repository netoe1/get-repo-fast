---
trigger: always_on
description: Restrições inegociáveis da v1 do get-repo-fast e fonte da verdade em .specs/
---

# Restrições do Projeto (`get-repo-fast` v1)

## Fonte da Verdade

Antes de implementar, refatorar ou alterar qualquer comportamento, consulte as especificações em `.specs/`:

- [../../.specs/README.md](../../.specs/README.md) — índice, rastreabilidade e glossário
- [../../.specs/01-requirements.md](../../.specs/01-requirements.md) — requisitos (`RF`/`RNF`), restrições (`CON`) e critérios de aceitação
- [../../.specs/02-architecture.md](../../.specs/02-architecture.md) — módulos, CLI, cache em disco e matriz de falhas
- [../../.specs/03-collection-and-parsing.md](../../.specs/03-collection-and-parsing.md) — paginação, parsing, fallback raw, rebaixamento de headings e formato do `.md`
- [../../.specs/04-test-plan.md](../../.specs/04-test-plan.md) — casos de teste offline (`TC-01`..`TC-16`)
- [../../.specs/05-implementation-tasks.md](../../.specs/05-implementation-tasks.md) — tarefas ordenadas (`TASK-01`..`TASK-09`)

Não contradiga nem relaxe nenhuma regra de `.specs/` sem aprovação explícita do usuário.

## Restrições Inegociáveis (`CON-01`..`CON-05`)

1. **`CON-01` — Sem API oficial:** proibido consumir REST API (`api.github.com`) ou GraphQL do GitHub, e proibido usar tokens de API.
2. **`CON-02` — Somente HTML/raw público:** usar exclusivamente requisições HTTP `GET` em páginas públicas (`https://github.com/...`) e rotas estáticas/raw (`https://raw.githubusercontent.com/...`) quando necessário.
3. **`CON-03` — Sem browser headless ou rotas internas:** proibido usar Playwright, Selenium, Puppeteer ou fazer engenharia reversa de endpoints internos/privados/AJAX.
4. **`CON-04` — Concorrência = 1:** execução estritamente sequencial (no máximo 1 requisição HTTP em voo por vez).
5. **`CON-05` — Política Anti-Invenção:** qualquer dado ausente, ilegível ou boilerplate descartado deve sair literalmente como `não disponível no HTML` (minúsculo com acentos e `HTML` maiúsculo), sem inferências, estimativas ou dados sintéticos.
