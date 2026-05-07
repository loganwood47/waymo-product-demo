# Testing Rules

## What to test in a demo codebase
Test the parts that would silently break a screenshot or live walkthrough:
- Pure logic in `lib/` (formatters, mock-data generators, utility functions)
- Components with conditional rendering branches that matter for the story

Do NOT chase coverage on:
- Static layout components (eyeball them)
- Trivial pass-through wrappers

## Visual QA is part of "done"
Type-checks and unit tests verify code correctness, not story correctness. Before marking a UI task complete, open it in the browser and walk the golden path. If you can't, say so explicitly — don't claim success.

## Co-locate tests
`Foo.tsx` ↔ `Foo.test.tsx` in the same directory. Easier to find, easier to delete together.
