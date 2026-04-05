# Repository Structure

## Purpose

This page explains how the tracked repository is organized and where different kinds of responsibility live.

## Top-Level Areas

| Area | Purpose |
|---|---|
| `app/` | Next.js route entry points and shared shell assets |
| `components/` | reusable UI components and route workspaces |
| `lib/` | shared product logic, rendering helpers, formatting, summaries, and route semantics |
| `lib/server/` | server-only runtime cache readers and contract validation |
| `types/` | shared contract types for route and runtime data |
| `tests/` | unit, component, and end-to-end validation |
| `docs/` | repository-local technical and operational documentation |
| `.local/` | local runtime and development-only artifacts, excluded from tracked code |

## Route Entry Points

Routes are declared under `app/`, for example:

- `app/circuit/`
- `app/live/`
- `app/profiler/`
- `app/simulator/`

Compatibility alias:

- `app/stockpiles/` redirects into `app/live/` with `view=piles`

These pages define route framing and initial server-side loading, but they should avoid swallowing all route logic themselves.

## Reusable UI Layer

`components/` contains both:

- route-specific workspace components
- shared UI blocks used across multiple routes

Examples of shared UI responsibilities:

- route framing
- profiled quality summaries
- mass-weighted distributions
- hovered-cell detail
- cross-route navigation helpers

## Shared Logic Layer

`lib/` is where product logic should be extracted once it becomes shared.

Typical responsibilities:

- circuit layout calculation
- color-domain and quality-display logic
- weighted summary calculations
- simulator route aggregation
- profiler semantic framing

## Server Runtime Layer

`lib/server/` is reserved for:

- reading app-ready runtime files
- validating runtime contract shape
- turning file or capability failures into route-safe errors

That boundary matters because the runtime cache should not be read directly from arbitrary client code.

## Test Layout

`tests/` is split by validation type:

- unit tests for pure logic
- component tests for reusable UI and focused rendering behavior
- end-to-end tests for route-level browser behavior

## Documentation Surfaces

The product currently uses several documentation surfaces:

- `README.md` for repository-facing overview
- `docs/` for repository-local technical guidance
- the GitHub Wiki for broader structured documentation
- `CHANGELOG.md` for tracked release history

## Structural Principle

The repository should evolve by extracting shared meaning into:

- shared UI when the same operator-facing pattern appears more than once
- shared logic when the same semantic rule appears more than once

Route-local orchestration should remain local unless another route genuinely needs the same behavior.
