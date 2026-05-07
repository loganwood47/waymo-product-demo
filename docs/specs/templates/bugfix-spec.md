# Bugfix: {Issue Name}

**Status:** Investigating | Root cause found | Fix in progress | Validated
**Severity:** Critical | High | Medium | Low
**Date:** {date}

## Observed behavior

{What is happening? Include error messages, logs, screenshots if relevant.}

## Expected behavior

{What should happen instead?}

## Reproduction steps

1. {Step 1}
2. {Step 2}
3. {Observe: ...}

## Investigation

### Checked
| Hypothesis | Result | Evidence |
|------------|--------|----------|
| {What you checked} | Confirmed/Ruled out | {How you know} |

### Root cause

{What is actually going wrong and why? Be specific about the code path.}

## Triage checklist

Before calling this a bug, verify:
1. Is this field managed by another system? → might be expected behavior
2. Is the current value a default? → add to defaults engine, not a bug
3. Did the value change after initial creation? → compare timestamps
4. Is the source data incomplete? → check upstream data quality
5. Is this a mapping issue? → different field names/formats between systems
6. Is the pattern consistent across multiple records? → if 5+ records, systematic bug

## Fix

### Approach
{What will be changed and why this approach over alternatives.}

### Files to modify
| File | Change |
|------|--------|
| `{path}` | {what changes} |

### Tests
- {Test that reproduces the bug}
- {Test that verifies the fix}
- {Regression test to prevent recurrence}

## Post-fix

- [ ] Does this reveal a pattern? → If yes, add to `docs/context/gotchas.md`
- [ ] Should a rule prevent this in future? → If yes, add to `.claude/rules/`
- [ ] Update PROGRESS.md
