---
name: git
description: >-
  Use esta skill sempre que for preparar alterações, dividir trabalho em commits sequenciais
  no padrão Conventional Commits e executar push para o repositório remoto.
---

# Git — Commits Sequenciais e Push

Procedimento obrigatório para versionar alterações no `get-repo-fast`.

## Passo a Passo

1. **Inspecionar antes de preparar:**
   - Executar `git status --short` e `git diff` (ou `git diff --staged`).
   - **Versionar** `Pipfile` e `Pipfile.lock` para garantir reprodutibilidade do ambiente `pipenv`.
   - **Nunca** versionar arquivos gerados localmente ou sensíveis: `cache/`, `.venv/` (inclusive se usar `PIPENV_VENV_IN_PROJECT=1`), `__pycache__/`, `.pytest_cache/`, `dist/`, `*.egg-info/`, `.env` ou saídas temporárias.

2. **Validar antes de commitar:**
   - Garantir que `pipenv run ruff check .` e `pipenv run pytest` (e demais checagens aplicáveis ao tipo de alteração) passaram antes de criar os commits.

3. **Dividir em commits sequenciais e atômicos:**
   - Cada commit deve representar **uma única unidade lógica** em ordem de dependência (ex.: configuração antes de código, módulos antes de integração, testes junto ou logo após o módulo, docs separadas quando independentes).
   - Evitar commits gigantes misturando código, refatoração e documentação não relacionada.

4. **Usar Conventional Commits (em inglês, direto na `main`):**
   - Na v1, o fluxo enxuto opera direto na branch `main`.
   - Formato das mensagens (sempre em **inglês**):
   ```text
   <tipo>(<escopo opcional>): <descrição imperativa curta>
   ```

   | Tipo | Quando usar |
   | :--- | :--- |
   | `feat` | Nova funcionalidade alinhada às specs |
   | `fix` | Correção de bug |
   | `docs` | Documentação, `README.md`, `.specs/` ou `.agents/` |
   | `refactor` | Reestruturação interna sem alterar comportamento |
   | `test` | Adição ou ajuste de testes e fixtures |
   | `chore` | Manutenção, `.gitignore`, ajustes gerais |
   | `style` | Formatação e lint sem mudança lógica |
   | `ci` | Workflows de GitHub Actions / automação CI |
   | `build` | `pyproject.toml`, empacotamento e dependências |

   Exemplos válidos:
   - `build: initialize python package with pyproject.toml`
   - `feat(cache): add disk cache with --refresh and path validation`
   - `feat(parser): extract repository metadata and discard boilerplate`
   - `test(readme): cover heading demotion with fenced code blocks`
   - `docs(agents): add git and python skills`

5. **Executar `git push` e confirmar sincronização:**
   - Após concluir a sequência de commits, executar `git push` para a branch remota atual (ex.: `git push origin main`).
   - Confirmar com `git status -sb` e `git log -n <k> --oneline` que a árvore está limpa e o local está sincronizado com o remoto.
   - Em caso de rejeição por *non-fast-forward*, conflito ou erro de autenticação, parar e informar o usuário antes de forçar qualquer operação. Nunca usar `--force` sem autorização explícita.
