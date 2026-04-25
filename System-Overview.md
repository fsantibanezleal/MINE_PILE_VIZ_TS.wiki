# System Overview

## Why This Repository Exists

`MINE_PILE_VIZ_TS` is a local-first operator and engineering visualization surface for a mineral-tracking model. Its job is not to run the simulation itself. Its job is to make the outputs of that simulation inspectable through a coherent set of spatial and temporal views.

In practice, the repository answers four different questions:

- how the modeled circuit is connected
- what is inside belts and piles right now
- how one profiled object changes through time
- what a selected pile would discharge over future generated simulation steps

That split is visible both in the URL structure and in the code structure, and it is one of the most important design constraints in the project.

## The Most Important Boundary

The repository has a strict runtime boundary:

- tracked application code lives in the repo
- raw operational-like model data lives under `data/` and is ignored by Git
- app-ready runtime cache lives under `.local/app-data/v1/` and is also ignored by Git
- the web application reads only the app-ready cache during normal runtime

That means a clean clone does **not** contain the private raw dataset and does **not** contain the generated runtime cache.

The application is intentionally designed so that new UI work does not read `data/` directly. The raw tree must first be converted into the documented app-ready cache shape.

## Current Version Alignment

Current tracked application version:

- `1.00.017`

The current wiki baseline was audited against:

- `package.json`
- `lib/app-config.ts`
- `CHANGELOG.md`
- wiki `Home.md`
- wiki `Implementation-History-2026-04.md`

Those sources are currently aligned at `1.00.017`.

For the explicit drift-check procedure and a short recent release map, use [Version Alignment](Version-Alignment).

## End-To-End Flow

```text
data/
  conf/
  04_feature/
  05_model_input/
  06_models/
  08_reporting/
        |
        |  scripts/generate_actual_cache.py
        |  pnpm cache:rebuild
        v
.local/app-data/v1/
  manifest.json
  qualities.json
  registry.json
  circuit.json
  live/
  profiler/
  simulator/
        |
        |  lib/server/app-data.ts
        |  app/api/*
        v
Next.js route pages and client workspaces
```

The repository-owned rebuild path is:

- `scripts/cache-rebuild.ts`
- `lib/server/app-cache-rebuild.ts`
- `scripts/generate_actual_cache.py`

The TypeScript layer mainly resolves CLI arguments and the Python launcher. The Python exporter does the actual transformation from raw files into the cache that the app serves.

## What The Raw `data/` Tree Contributes

The current exporter makes each raw area responsible for a different part of the runtime contract:

| Raw area | Current role in the exporter |
|---|---|
| `conf/qualities.yml` | declares numerical and categorical quality metadata, labels, ranges, and category palettes |
| `conf/mto_objects.yml` | declares belts, piles, virtual objects, anchors, dimensionality hints, and pile model parameters |
| `05_model_input/sequence.json` | defines the staged circuit ordering used by the circuit graph |
| `06_models/mt_state.joblib` | provides the latest dense belt and pile state used for current live views |
| `04_feature/df_transport.pkl` | provides transport-rate context used to derive simulator discharge rates |
| `08_reporting/**/history/*.parquet` | provides historical profiler snapshots |
| `08_reporting/**/sims/*.parquet` | provides future simulated pile states used by the simulator route |

One more dependency matters here: the Python exporter may need the external `mineral_tracking` module in order to unpickle the raw model state. That is why the rebuild workflow supports `REFERENCE_ROOT`.

## What The Generated App-Ready Cache Looks Like

The generated cache is the only runtime input for the web app. It is structured around:

- `manifest.json` for dataset identity, versioning, capabilities, and top-level references
- `qualities.json` for operator-facing quality semantics
- `registry.json` for object identity, dimensions, roles, and route payload references
- `circuit.json` for staged topology, nodes, edges, and pile anchors
- `live/` for dense current belt and pile payloads
- `profiler/` for summarized historical data
- `simulator/` for pile-centered future-step payloads

Dense tabular payloads are stored as Arrow IPC files, while structural metadata stays in JSON. That split is deliberate: JSON keeps the contract readable; Arrow keeps dense payload transfer tractable.

## Runtime Architecture Inside The App

The application is a single Next.js App Router project. The runtime pattern is:

1. route page loads manifest-level and lightweight context on the server
2. `lib/server/app-data.ts` validates and resolves cache files
3. route shell renders an initial safe page state
4. client workspaces fetch heavier object-specific payloads through `app/api/*`
5. shared UI helpers keep formatting, legends, summaries, and distributions aligned

The most important server modules are:

- `lib/server/app-data.ts`
- `lib/server/schemas.ts`
- `lib/server/app-cache-check.ts`
- `lib/server/app-data-errors.ts`

Those modules do three critical things:

- enforce that cache references stay inside the configured app root
- validate JSON and Arrow payloads against the documented contract
- surface route-safe typed failures instead of crashing the whole application

This same validation surface is reused by:

- the runtime routes
- `/diagnostics`
- `pnpm cache:check`
- the managed `pnpm dev` startup preflight

## Route Map And What Each Route Really Does

### `/circuit`

Purpose:
structural reading of the modeled area.

Current behavior:

- loads manifest and circuit graph on the server
- optionally loads live summaries to enrich inspection context
- renders one selectable circuit object
- supports `Illustration 2D`, `Illustration 3D`, and `Diagram`
- uses configured feed and discharge anchors for pile objects

This route is topology-first, not content-first.

### `/live`

Purpose:
current dense state.

Current behavior:

- starts from server-loaded graph, registry, summaries, and quality metadata
- switches between `Belts / VBelts` and `Piles / VPiles`
- fetches dense belt snapshots and dense pile datasets on demand through the API
- supports `1D`, `2D`, and `3D` pile grammars
- supports `surface`, `shell`, `full`, `slice`, and `top surface` for `3D` piles
- supports represented-material time coloring in addition to tracked quality coloring
- keeps direct current feeder outputs visible under a live pile when outputs exist

This route is the current-state route. It does not redraw the whole circuit.

### `/profiler`

Purpose:
historical summarized reading.

Current behavior:

- fetches the profiler summary series
- fetches one selected historical snapshot on demand
- stays on one selected object instead of redrawing the whole circuit
- supports time playback, delta inspection, quality series, distributions, and material-time reading
- reuses the same pile rendering grammar for summarized snapshots

This route is time-first and summary-first, not dense-live-state-first.

### `/simulator`

Purpose:
pile-centered future discharge reading.

Current behavior:

- loads simulator index and selected object manifest
- starts from the latest real profiled pile state
- advances through generated future `sims` steps from `08_reporting`
- keeps all configured direct outputs visible under the pile at the same time
- treats discharge rates as read-only scenario context, not interactive input

This route is not a generic topology explorer and not a second copy of Live.

### `/diagnostics`

Purpose:
maintenance-facing runtime status.

Current behavior:

- exposes dataset identity
- compares repo version and cache version
- runs the same cache-check service used by terminal-side validation
- helps confirm which cache is currently being served

It is intentionally outside the normal operator reading flow.

### `/stockpiles`

This is only a compatibility redirect into `/live?view=piles`.

## API Surface

The client workspaces do not read files directly. They fetch typed JSON from App Router endpoints that proxy the cache loaders:

- `/api/manifest`
- `/api/live/belts/{beltId}`
- `/api/live/piles/{pileId}`
- `/api/profiler/summary`
- `/api/profiler/objects/{objectId}/snapshots/{snapshotId}`
- `/api/simulator/objects/{objectId}`
- `/api/simulator/objects/{objectId}/steps/{snapshotId}`
- `/api/diagnostics/status`

These endpoints are intentionally thin. Most of the real logic lives in the shared server loaders.

## Code Layout That Matters For Future Work

| Area | What it contains |
|---|---|
| `app/` | route pages, layout, global shell, and App Router APIs |
| `components/circuit`, `components/live`, `components/profiler`, `components/simulator`, `components/stockpiles` | route-specific workspaces and major visual surfaces |
| `components/ui` | shared operator-facing panels, legends, selectors, metrics, and notes |
| `components/shell` | app shell, nav, and theme controls |
| `lib/` | shared domain logic for rendering, summaries, distributions, time semantics, exports, and query-state handling |
| `lib/server/` | file access, schema validation, cache rebuild CLI helpers, and runtime checks |
| `scripts/` | repo-owned maintenance scripts in TypeScript and Python |
| `scripts/local/` | PowerShell wrappers for local bootstrap and local operation |
| `types/` | typed app-ready contract models |
| `tests/` | unit, component, and e2e coverage |

One recurring architectural pattern is worth calling out: route pages stay comparatively small, while route workspaces own the interactive behavior.

## Cross-Cutting Behaviors

Several features intentionally span more than one route:

- theme selection is persisted locally in the browser
- selected object and selected quality are preserved in query params across route navigation
- `3D` pile viewpoint is persisted per workspace
- vertical compression is persisted per workspace
- route-specific HTML export exists for Live, Profiler, and Simulator
- pile anchors are reused both in the circuit view and in pile-focused routes

This is why `lib/workspace-route-state.ts`, persistent viewpoint helpers, and shared UI panels are important touchpoints for future changes.

## Validation Strategy

The repo validates at multiple layers:

- `pnpm lint`
- `pnpm test`
- `pnpm build`
- `pnpm test:e2e`
- `pnpm cache:check`
- `pnpm cache:check:deep`
- `pnpm validate:real-data`

The browser suite and many unit/component tests do not depend on a private raw dataset. They are built around a synthetic app-ready fixture. Real-data correctness is instead exercised through the rebuild and cache-check workflow.

## Local Workflow From A Clean Clone

Because both `data/` and `.local/` are gitignored, the practical clean-clone story is:

1. if the workstation needs administrator-installed toolchain prerequisites, run the optional machine bootstrap first
   `powershell -ExecutionPolicy Bypass -File scripts/local/01-install-machine-prerequisites.ps1`
2. install repo requirements and the repo-managed exporter environment
   `powershell -ExecutionPolicy Bypass -File scripts/local/02-install-local-requirements.ps1`
3. provide a private raw dataset under `data/` or point the rebuild helper to another raw root
4. rebuild the local app-ready cache
   `powershell -ExecutionPolicy Bypass -File scripts/local/03-rebuild-local-app-data.ps1`
5. start the managed local dev server
   `powershell -ExecutionPolicy Bypass -File scripts/local/04-start-local-app.ps1`

Two details matter:

- `pnpm dev` already runs a shallow cache preflight unless `SKIP_APP_CACHE_CHECK=1`
- if the exporter cannot import `mineral_tracking`, pass `REFERENCE_ROOT`

## The Main Gotchas For Future Contributors

- a missing or stale `.local/app-data/v1/` cache is a runtime data problem, not usually a UI bug
- the UI should not grow direct knowledge of raw `data/` files
- Live, Profiler, and Simulator are intentionally different products inside one app shell; avoid collapsing them into one generic view
- cache validation logic is shared between runtime and maintenance workflows; changing it has broad impact
- a clean clone is not enough to run the private real-data workflow unless the raw dataset and any reference Python module are also available

If someone new needs only one page to understand the repo before modifying it, this is the page they should read first.
