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

## Rendering Stack

| Surface | Technology | Why It Is Used |
|---|---|---|
| Circuit diagram | `@xyflow/react` + `dagre` | Abstract graph reading with node/edge interaction and automatic left-to-right layout |
| Circuit illustration `2D` | `React` + `SVG` + `CSS` | Fine control over custom equipment-like symbolic drawing |
| Circuit illustration `3D` | `@react-three/fiber` + `three` + `@react-three/drei` | Real `3D` scene, camera control, labels, and stage volumes |
| Stockpile `1D` and `2D` | `React` + `HTML/CSS` | Lightweight dense views for columns and heatmaps |
| Stockpile `3D` | `@react-three/fiber` + `three` + `@react-three/drei` | Voxel-like `3D` rendering with camera interaction |
| High-density voxel rendering | `three` `instancedMesh` | Better scaling than creating one mesh per cell |

## Layout Model

Circuit placement is intentionally split between:

- shared parametric placement logic in `lib/circuit-presentation.ts`
- diagram-specific graph framing in `lib/graph-layout.ts`

This keeps layout reasoning separate from actual render surfaces, so `Diagram`, `Illustration 2D`, and `Illustration 3D` can share one evolving spatial model.

## Data Loading Model

Server-side loaders validate and expose the app-ready contract before UI consumption.

Typical responsibilities:

- read manifests and registries
- validate required capabilities
- expose live snapshots, pile datasets, and profiler summaries
- fail with typed route-safe errors when contract files are missing or invalid

## Validation Surface

| Layer | Tools |
|---|---|
| Unit and component tests | `Vitest` |
| Browser-level route checks | `Playwright` |
| Static checks | `eslint`, TypeScript during `next build` |

## Design Principle

The architecture favors:

- route-specific meaning over generic repetition
- reusable components over duplicated workspace logic
- explicit runtime contract boundaries
- local operation without hidden serializers inside the tracked repository
