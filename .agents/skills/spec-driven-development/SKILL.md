---
name: spec-driven-development
description: >-
  Use esta skill ao criar ou atualizar especificações em .specs/, planejar mudanças orientadas
  a specs, implementar tarefas (TASK-01 a TASK-09) seguindo .specs/05-implementation-tasks.md,
  auditar aderência do código às especificações ou conduzir o ciclo Spec -> Plan -> Implement -> Verify.
---

# Spec-Driven Development (`get-repo-fast` v1)

Metodologia oficial do projeto: toda alteração de comportamento nasce, é executada e é validada contra `.specs/`.

> **Fonte da verdade:** [../../../.specs/README.md](../../../.specs/README.md). Nunca relaxe ou contradiga `CON-01`..`CON-05` sem aprovação explícita do usuário.

## Ciclo em 4 Fases

### 1. Spec (Especificar antes de codar)
- Verificar cobertura em:
  - [../../../.specs/01-requirements.md](../../../.specs/01-requirements.md) (`CON`, `RF`, `RNF`, `CA`)
  - [../../../.specs/02-architecture.md](../../../.specs/02-architecture.md) (módulos, CLI, cache, falhas)
  - [../../../.specs/03-collection-and-parsing.md](../../../.specs/03-collection-and-parsing.md) (paginação, parsing, README, saída)
  - [../../../.specs/04-test-plan.md](../../../.specs/04-test-plan.md) (`TC-01`..`TC-16`)
- Se houver lacuna ou mudança de requisito, propor e atualizar `.specs/` mantendo rastreabilidade cruzada entre IDs antes de alterar código.

### 2. Plan (Mapear a tarefa e dependências)
- Localizar a `TASK-XX` alvo em [../../../.specs/05-implementation-tasks.md](../../../.specs/05-implementation-tasks.md).
- Conferir se todas as dependências listadas já foram concluídas no código/histórico; se faltar alguma ou houver decisão fora da spec, parar e alinhar com o usuário antes de codar.
- Identificar módulos impactados, casos de teste `TC-XX` e estratégia de commits sequenciais.

### 3. Implement (Executar com escopo fechado)
- Seguir as convenções Python em [../python/SKILL.md](../python/SKILL.md) e manter o escopo restrito à `TASK-XX` solicitada.
- Garantir conformidade com `CON-01`..`CON-05`:
  - Zero chamadas a `api.github.com` ou GraphQL (`CON-01`).
  - Apenas `GET` em HTML público e rotas raw estáticas (`CON-02`).
  - Sem browser headless ou rotas internas/AJAX (`CON-03`).
  - Concorrência estritamente igual a `1` (`CON-04`).
  - Política Anti-Invenção: dados ausentes renderizados literalmente como `não disponível no HTML` (`CON-05`).

### 4. Verify (Validar aderência e encerrar)
- Adicionar/atualizar os testes offline e fixtures HTML/raw dos `TC-XX` impactados e executar `pipenv run ruff check .` e `pipenv run pytest` (sem dependência de rede).
- Conferir cada Critério de Aceitação (`CA-01`..`CA-09`) e a Definição de Pronto (DoD) da `TASK-XX` em [../../../.specs/05-implementation-tasks.md](../../../.specs/05-implementation-tasks.md).
- Em alterações de documentação/specs, validar links relativos, fechamento de blocos de código cercados e grafia exata de `não disponível no HTML`.
- Encerrar aplicando [../git/SKILL.md](../git/SKILL.md): commits sequenciais no padrão Conventional Commits + `git push`.
- Reportar de forma concisa: arquivos alterados, testes executados/resultado, commits/push realizados e próxima tarefa liberada.
