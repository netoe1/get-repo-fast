---
name: implement-spec-task
description: >-
  Use esta skill quando o usuário pedir para implementar uma tarefa (TASK-01 a TASK-09)
  da especificação v1 do get-repo-fast seguindo .specs/05-implementation-tasks.md.
---

# Implementar Tarefa da Especificação (`get-repo-fast` v1)

Procedimento padrão para implementar uma tarefa planejada da v1 com fidelidade às specs.

## Passos

1. **Ler a tarefa e suas referências:**
   - Seguir o ciclo geral descrito em [../spec-driven-development/SKILL.md](../spec-driven-development/SKILL.md).
   - Abrir [../../../.specs/05-implementation-tasks.md](../../../.specs/05-implementation-tasks.md) e localizar a `TASK-XX` solicitada.
   - Ler apenas as seções necessárias nos documentos relacionados:
     - [../../../.specs/01-requirements.md](../../../.specs/01-requirements.md)
     - [../../../.specs/02-architecture.md](../../../.specs/02-architecture.md)
     - [../../../.specs/03-collection-and-parsing.md](../../../.specs/03-collection-and-parsing.md)
     - [../../../.specs/04-test-plan.md](../../../.specs/04-test-plan.md)

2. **Validar dependências:**
   - Conferir no código e no histórico do repositório se todas as dependências listadas na `TASK-XX` já foram concluídas.
   - Se alguma dependência estiver faltando ou exigir decisão fora da spec, parar e alinhar com o usuário antes de codar.

3. **Implementar respeitando `CON-01`..`CON-05`:**
   - Seguir as convenções Python em [../python/SKILL.md](../python/SKILL.md).
   - Zero chamadas a `api.github.com` ou GraphQL (`CON-01`).
   - Apenas `GET` em HTML público e rotas raw estáticas (`CON-02`).
   - Sem browser headless ou rotas internas/AJAX (`CON-03`).
   - Concorrência estritamente igual a `1` (`CON-04`).
   - Política Anti-Invenção: dados ausentes renderizados literalmente como `não disponível no HTML` (`CON-05`).
   - Manter o escopo estritamente restrito à `TASK-XX` solicitada.

4. **Testar offline:**
   - Adicionar ou atualizar os testes offline e fixtures HTML/raw referentes aos `TC-XX` impactados.
   - Executar `pipenv run pytest` e confirmar que nenhum teste depende de acesso à internet.

5. **Conferir DoD, commitar em sequência e enviar:**
   - Revisar cada item da Definição de Pronto (DoD) da `TASK-XX` em [../../../.specs/05-implementation-tasks.md](../../../.specs/05-implementation-tasks.md).
   - Aplicar [../git/SKILL.md](../git/SKILL.md) para criar commits sequenciais no padrão Conventional Commits e executar `git push`.
   - Reportar de forma concisa: arquivos alterados, testes executados/resultado, commits/push realizados e próxima tarefa liberada.
