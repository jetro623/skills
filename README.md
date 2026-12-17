# Skills de programação

Skills no formato Agent Skills (`SKILL.md`), compatíveis com Claude Code, Maestro (Adapta) e outros agentes.

| Skill | Quando usar |
| --- | --- |
| `github-tarefas-complexas` | Features, bugs, refatorações e PRs em repositórios GitHub |
| `integracao-apis-ia` | Sistemas que integram APIs de IA (multi-provedor, streaming, custo, segurança) |
| `programacao-github-apis-ia` | As duas anteriores juntas, em uma skill só |
| `frontend-design-autoral` | Front-end e design com identidade própria, sem cara de IA |
| `gerente-projetos-agil` | Planejamento e gestão ágil de projetos de software, com relatório completo |

## Instalar

Claude Code / agentes compatíveis:

```
npx skills add jetro623/skills
```

Ou copie a pasta da skill para `~/.claude/skills/`.

O `SKILL.md` na raiz é a skill `frontend-design-autoral`, para ferramentas que instalam só a raiz do repositório (como o Maestro). As demais ficam em `skills/`.
