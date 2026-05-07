# Sub-Agent Context Composition

This project plans for parallel sub-agents. Compose context per role — never load everything into every agent.

## Per-role loadout

| Role | Loads |
|------|-------|
| **Planner** | root CLAUDE.md, `docs/architecture/current/`, `docs/research/current/`, `docs/context/architecture.md`, the problem statement |
| **Implementer** | root CLAUDE.md, the spec, affected module `CLAUDE.md`, all `.claude/rules/`, only the `docs/context/` files the spec references |
| **Validator** | root CLAUDE.md, the validation spec, `.claude/rules/testing-rules.md`, the implementation spec |
| **Bugfix** | root CLAUDE.md, the bugfix spec, affected module `CLAUDE.md`, **`docs/context/gotchas.md` (always)**, `.claude/rules/coding-standards.md` |
| **Researcher** | root CLAUDE.md, `docs/context/architecture.md`, the question, related research briefs |

## Don't share context between parallel features
Two implementers on different features should not see each other's specs. Cross-contamination causes false dependencies.
