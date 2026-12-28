---
trigger: always_on
description: Regras de stack Python, estilo de código, testes, Git (commits sequenciais + push) e autonomia do agente
---

# Fluxo de Trabalho e Estilo (`get-repo-fast` v1)

> Os itens marcados como `[A CONFIRMAR — Rodada 2]` serão finalizados na próxima rodada interativa.

## 1. Stack e Ferramentas

- **Linguagem / runtime:** Python 3.11+ (ambiente atual: Python 3.14), empacotável via `pyproject.toml` com entry point CLI `get-repo-fast`.
- **Gerenciador de dependências e ambiente:** `pipenv` (`Pipfile` + `Pipfile.lock`), mantendo `pyproject.toml` para empacotamento e entry point CLI `get-repo-fast`.
- **Cliente HTTP síncrono:** `httpx` em modo estritamente síncrono (`httpx.Client`) ou `requests`, respeitando `CON-01`..`CON-04` (`[A CONFIRMAR — Rodada 2]`).
- **Parser HTML minimalista:** `beautifulsoup4` com `html.parser` nativo (zero browser headless — `CON-03`).
- **Framework / runner de testes:** `pytest` (suíte 100% offline cobrindo `TC-01`..`TC-16`).

## 2. Estilo e Arquitetura de Código

- Seguir **PEP 8** e usar **type hints** obrigatórios nas assinaturas públicas.
- Manter módulos pequenos e coesos alinhados a [../../.specs/02-architecture.md](../../.specs/02-architecture.md).
- Emitir logs exclusivamente em `stderr` (`INFO`, `WARN`, `ERROR`), alinhados à matriz de falhas das specs.
- **Linter / formatador:** `ruff` (`[A CONFIRMAR — Rodada 2]`).

## 3. Testes e Qualidade

- Executar `pipenv run pytest` (suíte offline `TC-01`..`TC-16`) antes de concluir qualquer tarefa de código.
- Manter fixtures HTML/raw locais no diretório de testes; nenhum teste automatizado pode depender de acesso à rede.
- Verificar aderência às restrições `CON-01`..`CON-05` (zero `api.github.com`/GraphQL, zero headless, concorrência = 1, literal `não disponível no HTML`).

## 4. Git, Commits e Branches

- **Commits sequenciais e atômicos:** dividir entregas em commits coesos na ordem lógica de dependência (uma tarefa ou unidade lógica por commit).
- **Push obrigatório após commits:** após concluir e validar a sequência de commits, executar `git push` para o remoto e confirmar sincronização.
- **Padrão de mensagem de commit:** Conventional Commits — `<tipo>(<escopo opcional>): <descrição imperativa curta>`.
  - Tipos permitidos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `ci`, `build`.
- **Idioma dos commits:** inglês por padrão, consistente com o histórico atual (`[A CONFIRMAR — Rodada 2: inglês vs. pt-BR]`).
- **Estratégia de branches:** branch `main` (`[A CONFIRMAR — Rodada 2: direto na main vs. feature branches]`).

## 5. Autonomia e Comunicação do Agente

- **Idioma das respostas e documentação:** português (pt-BR).
- **Quando parar e perguntar vs. executar direto:** executar direto dentro do escopo acordado e das specs; parar e perguntar antes de alterar requisitos em `.specs/` ou qualquer decisão que possa violar `CON-01`..`CON-05`.
- **Nível de detalhe nos resumos finais:** conciso, listando arquivos alterados, verificações/testes executados e commits/push realizados.
- **Skills relacionadas:** consultar [../skills/python/SKILL.md](../skills/python/SKILL.md), [../skills/git/SKILL.md](../skills/git/SKILL.md), [../skills/github/SKILL.md](../skills/github/SKILL.md) e [../skills/spec-driven-development/SKILL.md](../skills/spec-driven-development/SKILL.md).
