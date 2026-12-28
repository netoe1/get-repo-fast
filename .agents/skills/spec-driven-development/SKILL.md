---
name: spec-driven-development
description: >-
  Use esta skill ao criar ou atualizar especificações em .specs/, planejar mudanças orientadas
  a specs, auditar aderência do código às especificações ou conduzir o ciclo Spec -> Plan -> Implement -> Verify.
---

# Spec-Driven Development (`get-repo-fast` v1)

Metodologia oficial do projeto: toda alteração de comportamento nasce e é validada contra `.specs/`.

> **Fonte da verdade:** [../../../.specs/README.md](../../../.specs/README.md). Nunca relaxe ou contradiga `CON-01`..`CON-05` sem aprovação explícita do usuário.

## Ciclo em 4 Fases

### 1. Spec (Especificar antes de codar)
- Antes de implementar nova funcionalidade ou alterar comportamento existente, verificar se já há cobertura em:
  - [../../../.specs/01-requirements.md](../../../.specs/01-requirements.md) (`CON`, `RF`, `RNF`, `CA`)
  - [../../../.specs/02-architecture.md](../../../.specs/02-architecture.md) (módulos, CLI, cache, falhas)
  - [../../../.specs/03-collection-and-parsing.md](../../../.specs/03-collection-and-parsing.md) (paginação, parsing, README, saída)
  - [../../../.specs/04-test-plan.md](../../../.specs/04-test-plan.md) (`TC-01`..`TC-16`)
- Se houver lacuna ou mudança de requisito, propor e atualizar `.specs/` mantendo rastreabilidade cruzada entre IDs antes de alterar código.

### 2. Plan (Planejar a entrega)
- Mapear a mudança em uma tarefa `TASK-XX` em [../../../.specs/05-implementation-tasks.md](../../../.specs/05-implementation-tasks.md).
- Confirmar dependências satisfeitas, módulos impactados, casos de teste `TC-XX` e estratégia de commits sequenciais.

### 3. Implement (Executar com escopo fechado)
- Seguir [../implement-spec-task/SKILL.md](../implement-spec-task/SKILL.md) e [../python/SKILL.md](../python/SKILL.md).
- Manter cada entrega restrita ao escopo especificado, sem escopo fantasma nem inferências fora de `CON-05`.

### 4. Verify (Validar aderência e encerrar)
- Conferir cada Critério de Aceitação (`CA-01`..`CA-09`) e a Definição de Pronto (DoD) da tarefa.
- Executar a suíte offline `pipenv run pytest` cobrindo os `TC-XX` afetados.
- Em alterações de documentação/specs, validar links relativos, fechamento de blocos de código cercados e grafia exata de `não disponível no HTML`.
- Encerrar aplicando [../git/SKILL.md](../git/SKILL.md): commits sequenciais no padrão Conventional Commits + `git push`.
