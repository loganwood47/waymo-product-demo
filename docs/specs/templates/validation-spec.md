# Validation: {Feature Name}

**Implementation spec:** `docs/specs/active/impl-{feature-name}.md`
**Status:** In Progress | Pass | Fail

## Automated test coverage

| Test type | File | What it covers | Status |
|-----------|------|----------------|--------|
| Unit | `{test path}` | {description} | Pass/Fail |
| Integration | `{test path}` | {description} | Pass/Fail |
| Golden | `{test path}` | {description} | Pass/Fail |

## Manual verification required

{List anything that can't be verified by automated tests — UI behavior, visual
appearance, external system interactions. Be specific about steps.}

| Check | Steps | Expected result | Status |
|-------|-------|-----------------|--------|
| {Check 1} | {How to verify} | {What success looks like} | Pass/Fail |

## Edge cases tested

- [ ] {Edge case 1 — how was it tested?}
- [ ] {Edge case 2}

## Performance

{Any performance requirements? Were they verified? How?}

## Rollback plan

{If this goes wrong in production, what's the rollback? Is it a revert, a
feature flag, a data migration rollback?}

## Sign-off

- [ ] All automated tests passing
- [ ] Manual checks completed
- [ ] Code reviewed
- [ ] Ready to merge
