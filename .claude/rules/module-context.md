# Module Context Rules

## Create CLAUDE.md for new modules
When you create a directory with its own coherent responsibility (a feature area, a service wrapper, a complex component family), add a `CLAUDE.md` there. Include only: design decisions an agent would get wrong without context, module-specific gotchas, and external-system interaction notes. **40 lines max.** Update the root `CLAUDE.md` routing table to point to it.

## Update module CLAUDE.md during refactors
When you significantly change a module's behavior, check whether its `CLAUDE.md` still reflects reality. **Stale context is worse than missing context.** Delete claims that are no longer true before adding new ones.

## Don't create them prematurely
If a directory has no non-obvious decisions yet, don't add an empty `CLAUDE.md` "to be filled in later." It rots immediately.
