# Architecture: {System or Component Name}

**Status:** Current | Superseded by {link}
**Last updated:** {date}

## Overview

{What is this system/component and what role does it play? 2-3 sentences max.}

## Design decisions

| Decision | Choice | Rationale | Date |
|----------|--------|-----------|------|
| {Decision 1} | {What we chose} | {Why, including what we rejected} | {date} |
| {Decision 2} | {What we chose} | {Why} | {date} |

## System shape

{High-level description of how components connect. Use ASCII diagrams or
reference a diagram file if needed. Focus on data flow and boundaries.}

## Key invariants

{What must always be true about this system? These are the properties that,
if violated, mean something is fundamentally broken.}

- {Invariant 1}
- {Invariant 2}

## External dependencies

| System | How we interact | Gotchas |
|--------|----------------|---------|
| {External system} | {API, SDK, etc.} | {Known quirks} |

## Evolution notes

{How has this design changed over time? What did we try that didn't work?
This prevents future agents from re-proposing approaches we already rejected.}
