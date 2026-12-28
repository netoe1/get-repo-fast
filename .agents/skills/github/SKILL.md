---
name: github
description: >-
  Use esta skill ao configurar ou gerenciar recursos do repositório no GitHub, incluindo
  GitHub Actions (CI), templates de Issue/PR, descrições de PR, tags e releases.
---

# GitHub — Gestão do Repositório

Boas práticas para manter CI, Issues, Pull Requests, tags e releases do `get-repo-fast` no GitHub.

> **Fronteira obrigatória (`CON-01`):** esta skill trata **exclusivamente** da gestão do repositório no GitHub (CI, PRs, Issues, releases). O código-fonte do `get-repo-fast` v1 continua estritamente proibido de consumir REST API (`api.github.com`), GraphQL ou tokens do GitHub.

## Diretrizes

1. **GitHub Actions (CI):**
   - Configurar workflows em `.github/workflows/` para instalar dependências via `pipenv install --dev --deploy` (ou `--ignore-pipfile` quando aplicável) e rodar `pipenv run ruff check .`, `pipenv run ruff format --check .` e `pipenv run pytest` em Python 3.11+.
   - A suíte automatizada **deve** rodar 100% offline usando fixtures locais e HTTP mock — sem acesso externo ao GitHub e sem secrets/tokens.
   - Utilizar permissões mínimas no workflow (`permissions: contents: read`).

2. **Issues e Pull Requests:**
   - Referenciar explicitamente os IDs das specs quando aplicável (`TASK-XX`, `RF-XX`, `RNF-XX`, `TC-XX`).
   - Em PRs, incluir resumo conciso das mudanças, comandos de verificação executados e checklist de conformidade `CON-01`..`CON-05`:
     - Sem uso de `api.github.com` / GraphQL / tokens
     - Apenas `GET` em HTML público e rotas raw estáticas
     - Sem browser headless ou rotas internas
     - Concorrência = 1
     - Política Anti-Invenção (`não disponível no HTML`) preservada

3. **Tags e Releases:**
   - Seguir Versionamento Semântico (`v0.1.0`, `v0.2.0`, `v1.0.0`).
   - Gerar notas de release agrupadas a partir dos commits convencionais (`feat`, `fix`, `docs`, etc.).
   - Só publicar tags/releases após todos os testes offline estarem verdes e a branch remota sincronizada.
