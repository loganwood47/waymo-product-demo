# waymo-product-demo

A Next.js mock of a Waymo product surface, used for PM storytelling and design exploration.

## Routing

| Working on... | Read first... |
|---------------|---------------|
| System architecture | docs/architecture/current/ |
| Known pitfalls | docs/context/gotchas.md |
| Design rationale | docs/context/architecture.md |
| UI/UX principles | docs/context/design-principles.md |
| A specific module | that module's `CLAUDE.md` (created as modules emerge) |

Module-level `CLAUDE.md` files do not exist yet. Create one when you add a directory with non-obvious decisions, gotchas, or external integrations. See `.claude/rules/module-context.md`.

## Specs

Active specs live in `docs/specs/active/`. **Always check for a relevant spec before starting work.** Never implement a non-trivial change without a spec.

Workflow: research (if needed) → plan → review → implement → validate → archive to `docs/specs/done/`.
Templates: `docs/specs/templates/`.

## Rules

All coding rules live in `.claude/rules/`. Read them before writing code:
- `coding-standards.md` — TypeScript/React invariants
- `testing-rules.md` — what to test, how
- `commit-rules.md` — commit and PR conventions
- `module-context.md` — when to add a module `CLAUDE.md`

## Sub-agent orchestration

This project plans for parallel sub-agents. Compose context per role (planner, implementer, validator, bugfix, research) — never dump all context into every agent. See `.claude/rules/sub-agent-context.md`.

## Progress

Workstream state lives in `PROGRESS.md` at the project root. Update it as chunks complete.

## Tech stack

Next.js (App Router) · TypeScript · Tailwind CSS · React 19+

## Testing

- Unit tests: Vitest (run `pnpm test` once installed)
- Visual / manual QA: open in browser, walk the golden path

See `.claude/rules/testing-rules.md` for what's worth testing in a demo codebase.
