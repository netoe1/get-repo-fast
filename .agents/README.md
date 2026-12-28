# Customizações de Agentes — `get-repo-fast`

Esta pasta segue a estrutura padrão de descoberta do workspace (`.agents/`) para orientar agentes de código neste repositório, mantendo regras sempre ativas enxutas e procedimentos sob demanda organizados em *skills*.

## Estrutura Padrão

```text
.agents/
├── README.md                              # Este guia e mapa da configuração
├── rules/                                 # Regras sempre ativas (<= 24 KB por arquivo)
│   ├── 00-project-constraints.md          # Restrições fechadas da v1 (CON-01..CON-05)
│   └── 01-workflow-and-style.md           # Stack Python, estilo, testes, Git e autonomia
└── skills/                                # Procedimentos sob demanda (progressive disclosure)
    ├── git/
    │   └── SKILL.md                       # Commits sequenciais (Conventional Commits) e push
    ├── github/
    │   └── SKILL.md                       # CI, Issues, PRs, tags e releases no GitHub
    ├── implement-spec-task/
    │   └── SKILL.md                       # Fluxo para implementar TASK-01..TASK-09
    ├── python/
    │   └── SKILL.md                       # Convenções Python, HTTP síncrono, parsing e pytest
    └── spec-driven-development/
        └── SKILL.md                       # Ciclo Spec -> Plan -> Implement -> Verify
```

- **`rules/*.md`:** diretrizes curtas e objetivas aplicadas automaticamente no escopo do repositório.
- **`skills/<nome>/SKILL.md`:** fluxos passo a passo carregados apenas quando o pedido do usuário corresponde à `description` do frontmatter YAML.

## Status dos Arquivos

| Arquivo | Status | Origem |
| :--- | :--- | :--- |
| [rules/00-project-constraints.md](rules/00-project-constraints.md) | Definido | [../.specs/](../.specs/README.md) (`CON-01`..`CON-05`) |
| [rules/01-workflow-and-style.md](rules/01-workflow-and-style.md) | Base definida (ajustes finais na Rodada 2) | Rodada 1 interativa |
| [skills/python/SKILL.md](skills/python/SKILL.md) | Ativa | Rodada 1 interativa |
| [skills/git/SKILL.md](skills/git/SKILL.md) | Ativa | Rodada 1 interativa |
| [skills/github/SKILL.md](skills/github/SKILL.md) | Ativa | Rodada 1 interativa |
| [skills/spec-driven-development/SKILL.md](skills/spec-driven-development/SKILL.md) | Ativa | Rodada 1 interativa |
| [skills/implement-spec-task/SKILL.md](skills/implement-spec-task/SKILL.md) | Ativa | [../.specs/05-implementation-tasks.md](../.specs/05-implementation-tasks.md) |

## Pendências para a Rodada 2

1. **Tooling Python:** `pip` + `venv` vs. `uv`, `httpx` síncrono vs. `requests`, e uso de `ruff`.
2. **Detalhes de Git:** idioma das mensagens de commit (inglês vs. pt-BR) e estratégia de branches (direto na `main` vs. feature branches).
3. **Organização:** manter `implement-spec-task` separada ou mesclar em `spec-driven-development`; avaliar criação de `AGENTS.md` curto na raiz.
