# Skills de programação

Skills no formato Agent Skills (`SKILL.md`), compatíveis com Claude Code, Maestro (Adapta) e outros agentes.

| Skill | Quando usar |
| --- | --- |
| `github-tarefas-complexas` | Features, bugs, refatorações e PRs em repositórios GitHub |
| `integracao-apis-ia` | Sistemas que integram APIs de IA (multi-provedor, streaming, custo, segurança) |

## Instalar

Claude Code / agentes compatíveis:

```
npx skills add jetro623/skills
```

Ou copie a pasta da skill para `~/.claude/skills/`.

O `SKILL.md` na raiz junta as duas skills em uma só, para ferramentas que leem só a raiz do repositório (como o Maestro). As pastas em `skills/` têm as versões separadas.
