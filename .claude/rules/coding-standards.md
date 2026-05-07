# Coding Standards

## Use explicit nullable args, not optional params
TypeScript optional params (`foo?: string`) get silently dropped during refactors. Use `foo: string | null` and require the caller to pass `null` explicitly.

## Server Components by default
In the App Router, default to React Server Components. Add `"use client"` only when a component genuinely needs interactivity (event handlers, hooks, browser APIs). Born from: client-component sprawl makes demos slow and bloats bundles.

## Tailwind utilities, not custom CSS
Compose Tailwind classes inline. Reach for `@apply` or a CSS file only when a pattern repeats 3+ times and abstracts cleanly. No custom theme colors without updating `tailwind.config.ts`.

## No purple/green gradients, ever
User preference. Color is meaningful, never decorative.

## Mock data lives in `lib/mock/`
This is a demo — all "data" is fake. Keep it in one place, typed, and seedable so screenshots are reproducible.
