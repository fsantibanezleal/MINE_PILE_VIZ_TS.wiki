# Technical Architecture

## Application Shape

The product is implemented as a single Next.js application with App Router, using React and TypeScript.

Core layers:

- route pages under `app/`
- reusable UI and workspace components under `components/`
- shared domain logic under `lib/`
- server-only data loading under `lib/server/`
- contract types under `types/`
- unit, component, and browser validation under `tests/`

## Runtime Model

The runtime is local-first:

- the application reads an app-ready local cache
- no external service is required for normal use
- the default cache root is `.local/app-data/v1/`
- `APP_DATA_ROOT` can override the cache location

## High-Level Data Flow

1. The route page loads app-ready manifest and registry data on the server.
2. Server-only loaders validate runtime capabilities and resolve the first required objects.
3. The route workspace receives typed data and handles local interaction state.
4. Additional dense or historical payloads are loaded on demand when needed.
5. Shared display helpers keep quality labels, summaries, and distributions aligned across routes.

## Client And Server Responsibilities

### Server-Side

- runtime file access
- contract validation
- capability enforcement
- initial route-safe loading
- typed error shaping

### Client-Side

- route interaction state
- selection and hover state
- view-mode switching
- rendering and charting
- cross-route navigation context

## Rendering Architecture

The product uses different rendering strategies depending on the kind of evidence being shown:

- diagram surfaces use graph-native libraries
- symbolic illustrations use `SVG`
- dense `3D` scenes use `three` through React bindings
- simple dense `1D` and `2D` surfaces use plain React plus HTML/CSS

The detailed grouped view of licenses and rendering rationale lives in [Rendering Stack And Licensing](Rendering-Stack-And-Licensing).

## Layout Model

Circuit placement is intentionally split between:

- shared parametric placement logic in `lib/circuit-presentation.ts`
- diagram-specific graph framing in `lib/graph-layout.ts`

This keeps layout reasoning separate from actual render surfaces, so `Diagram`, `Illustration 2D`, and `Illustration 3D` can share one evolving spatial model.

## Shared UI And Logic Building Blocks

Important shared building blocks include:

- route-basis framing panels
- route-intent panels
- profiled properties panel
- mass distribution chart
- cell focus panel
- quality label and formatting helpers
- shared weighted summary logic

These components reduce drift between routes while still allowing each route to keep its own orchestration logic.

## Performance Strategy

The product already favors a few explicit performance rules:

- load heavy pile datasets on demand
- load profiler detail on demand
- use visible-content strategies before full dense `3D` expansion
- rely on `instancedMesh` for dense `3D` voxel rendering
- keep route pages server-light until the user asks for heavier detail

## Local Operability Layer

The repository now also includes a small local-operability layer around development and validation:

- a repo-managed `pnpm dev` entry point
- explicit `status`, `stop`, and `restart` commands for the local dev server
- combined validation helpers for quick and full repository checks

This is not product runtime architecture, but it is now part of the repository architecture because it directly shapes how the tracked codebase is operated and validated.

## Error Handling Strategy

The runtime is expected to degrade safely when cache data is missing or partial:

- route pages use capability checks before rendering workspaces
- missing files are turned into route-safe availability messages
- heavy views prefer empty or unavailable states over silent failure

## Validation Surface

| Layer | Tools |
|---|---|
| Unit and component tests | `Vitest` |
| Browser-level route checks | `Playwright` |
| Static checks | `eslint`, TypeScript during `next build` |

## Design Principles

The architecture favors:

- route-specific meaning over generic repetition
- reusable components over duplicated workspace logic
- explicit runtime contract boundaries
- local operation without hidden serializers inside the tracked repository
- small tracked slices that keep validation green
