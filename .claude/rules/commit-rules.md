# Commit and PR Rules

## Commit clearly and often
One logical change per commit. Imperative subject, ≤72 chars. The body explains *why*, not what.

## Don't commit half-finished work
If a commit doesn't pass typecheck, don't commit it. Stash or amend instead.

## PR titles match the spec
If a PR implements `docs/specs/active/plan-rider-pickup.md`, the PR title should say "Rider pickup flow" — not "WIP" or "fixes". The reviewer should be able to load the spec from the title alone.

## Update PROGRESS.md in the same commit as the work
Stale `PROGRESS.md` is worse than missing `PROGRESS.md`. When a chunk is done, mark it done in the same commit that finishes it.
