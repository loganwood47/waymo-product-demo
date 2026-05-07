# Architecture: waymo-product-demo

**Status:** Current
**Last updated:** 2026-05-07

## Overview

A Next.js App Router app that mocks a Waymo product surface. The deliverable is a clickable, screenshottable demo — not a production system. Optimize for storytelling fidelity and iteration speed, not scale or persistence.

## Design decisions

| Decision | Choice | Rationale | Date |
|----------|--------|-----------|------|
| Framework | Next.js App Router | Server Components keep bundles small; Forge-deployable as static export | 2026-05-07 |
| Styling | Tailwind CSS | Fast iteration, no naming bikeshed, agents write it well | 2026-05-07 |
| Data | Hardcoded mocks in `lib/mock/` | No backend; mocks must be deterministic for reproducible screenshots | 2026-05-07 |
| State | URL-driven where possible | Shareable links into specific demo states beat in-memory state | 2026-05-07 |

## System shape

```
app/                  Next.js routes (Server Components by default)
  ├─ layout.tsx       Root layout, fonts, theme
  └─ <route>/         Each major demo surface gets its own route
components/           Reusable UI (presentational, mostly stateless)
lib/
  ├─ mock/            Typed mock data (riders, trips, vehicles, …)
  └─ utils/           Formatters, helpers
```

This shape is aspirational — the codebase is empty at bootstrap. Update this section as modules land.

## Key invariants

- The demo must run with `pnpm dev` and zero external services
- Every "data" reference resolves to something in `lib/mock/` — no fetch calls to real APIs
- The golden path (the story we tell in a meeting) must always be working on `main`

## External dependencies

None at bootstrap. If we add any (analytics, fonts, image CDN), document them here with their gotchas.

## Evolution notes

This file replaces itself when the architecture changes. If you supersede a decision above, move the old row to a "Superseded" section with the date and reason.
