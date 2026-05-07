# Implementation: {Feature Name}

**Plan spec:** `docs/specs/active/plan-{feature-name}.md`
**Status:** In Progress | Complete
**Chunk:** {Which chunk from the plan spec this covers}

## Context

Read these before starting:
- Plan spec (linked above) for design decisions and rationale
- `{module}/CLAUDE.md` for module-specific context
- `.claude/rules/coding-standards.md` for conventions
- `.claude/rules/testing-rules.md` for test requirements

## Changes

### Files to create
| File | Purpose |
|------|---------|
| `{path}` | {what it does} |

### Files to modify
| File | Change |
|------|--------|
| `{path}` | {what changes and why} |

## Interfaces and types

{Define new types, interfaces, function signatures. Be explicit about nullability.
Reference existing types where possible — don't duplicate definitions.}

## Error handling

{How should errors be handled? What should fail loudly vs. gracefully degrade?
What error types are expected vs. unexpected?}

## Implementation notes

{Anything the implementing agent needs to know that isn't obvious from the above.
Gotchas, ordering dependencies, external API quirks.}

## Tests to write

### Unit tests
- {Test 1: what it verifies}

### Integration tests
- {Test 1: what components it exercises}

### Golden tests
- {Test 1: what execution trace it captures}

## Definition of done

- [ ] All files created/modified as specified
- [ ] All tests written and passing
- [ ] No lint errors
- [ ] PROGRESS.md updated
- [ ] Module CLAUDE.md created/updated if new module introduced
