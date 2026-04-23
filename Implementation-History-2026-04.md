# Implementation History 2026-04

## Snapshot

During this implementation phase, the product moved from a route scaffold into a more differentiated operator-facing tool.

## Chronology By Tracked Slice

| Version | Main Direction |
|---|---|
| `0.01.055` | transport and route semantics became more explicit across views |
| `0.01.056` | circuit route was pulled back toward structural reading |
| `0.01.057` | duplicated state blocks were reduced inside routed pages |
| `0.01.058` | stage containment and circuit layout breathing room improved |
| `0.01.059` | route-purpose semantics became explicit in the UI itself |
| `0.01.060` | material-time reading became reusable across live, piles, profiler, and simulator |
| `0.01.061` | simulator moved further away from generic pile inspection and toward discharge-route context |
| `0.01.064` | live route became belt-first and circuit layout used richer stage budget rules |
| `0.01.065` | stage-board layout became shared across diagram, `2D`, and `3D` circuit views |
| `0.01.066` | profiler gained a dedicated historical reading surface instead of repeating stockpile panels |
| `0.01.067` | issue evidence started being captured explicitly around `3D` stockpile rendering |
| `0.01.068` | literal mass histograms replaced pseudo-histogram visual treatment |
| `0.01.069` | visible colored voxel rendering was restored through merged geometry rather than fragile instance coloring |
| `1.00.000` | first stable release baseline was declared and validated end to end |
| `1.00.001` | the former `Stockpiles` route was absorbed into `Live > Piles / VPiles` and retained only as a compatibility alias |
| `1.00.006` | local development and validation workflows became repo-managed and explicitly documented |
| `1.00.007` | occupied-port feedback in the managed local workflow became explicit and test-backed |
| `1.00.008` | app-ready cache validation became a first-class repository workflow |
| `1.00.009` | startup preflight and CI became part of the tracked repository baseline |
| `1.00.010` | repo-managed raw-data cache rebuild and self-hosted real-data validation were added |
| `1.00.011` | full-circuit `3D` startup view moved to an oblique 45-degree reading angle |
| `1.00.012` | active workspaces gained explicit reading notes and the repo gained a local PowerShell startup helper |
| `1.00.013` | live piles and simulator gained simultaneous direct feeder evidence for multi-output pile reading |
| `1.00.014` | simulator moved from browser-side projection to cache-driven `sims` playback with simultaneous feeder columns |
| `1.00.015` | the app gained a dedicated diagnostics surface for runtime, dataset, and cache-contract status |
| `1.00.016` | simulator gained one exportable HTML evidence artifact and its `3D` controls were realigned with the other pile-focused routes |
| `1.00.017` | route-specific HTML evidence export was extended into `Live State` and `Profiler` |

## Major Product Themes

### 1. Circuit Reading Became More Deliberate

- `2D`, `3D`, and diagram circuit modes were strengthened as distinct but related surfaces
- stage boxes and automatic layout gained more branch-aware containment and spacing
- anchor inventories and transport-role semantics became more explicit
- the circuit route was explicitly reframed as structural reading rather than a material-content surface

### 2. Pile Reading Became More Practical

- pile views were aligned with `1D`, `2D`, and `3D` dimensionality
- `3D` voxel rendering was hardened for visibility and performance
- feed and discharge anchors were brought closer to the pile figure itself
- pile-centric hover and inspection behavior became more consistent
- literal mass histograms replaced color-strip approximations for numeric distributions
- the dedicated stockpile workspace was ultimately folded into the live dense pile subview
- live dense pile reading now keeps direct-output feeder evidence visible under the pile when one pile discharges into multiple feeders

### 3. Route Semantics Became Clearer

- the product reduced duplicated panels and repeated route context
- each routed page now states its operator question and route boundary directly in the UI
- circuit, live, profiler, and simulator routes were progressively separated by intent
- `/stockpiles` now survives only as a legacy redirect, not as an active fifth workspace

### 4. Simulator Became Pile-Centric

- the simulator was reorganized around one central pile or virtual pile
- discharge outputs became first-class route selectors
- downstream route content was grouped by reclaim structure instead of flat repetition
- grouped discharge semantics became more explicit
- direct feeder outputs can now stay visible together in parallel before the operator drills into one selected downstream route
- the simulator now consumes generated future steps from `data/08_reporting/**/sims` through the app-ready cache, instead of calculating future discharge interactively in the browser
- feeder discharge rates remain visible as scenario metadata, but they are no longer edited in the UI because the generated simulation already fixes them
- the simulator now also exports one standalone HTML report for the active pile state and simultaneous feeder evidence, establishing the first operator-facing export baseline in the product
- simulator `3D` controls were pulled back into the left control panel so pile-focused routes keep the same view-control grammar instead of splitting controls between the sidebar and the central canvas

### 5. Runtime Contract Discipline Improved

- server-side cache readers were hardened
- partial or unavailable runtime inputs now fail more gracefully
- the repository remained intentionally separate from upstream raw-source serializers

### 6. Evidence And Debugging Discipline Improved

- relevant issues now capture screenshots or concrete visual evidence when the failure is graphical
- problem-topic pages in the wiki preserve reasoning paths, not only final outcomes
- debugging history is now treated as reusable project knowledge instead of disposable conversation

### 7. Repository Operability Became More Explicit

- `pnpm dev` moved away from raw `next dev` and into a repo-managed launcher
- local duplicated-server recovery became a documented repository command path instead of an ad-hoc terminal workaround
- combined validation helpers now expose quick, build-level, and full browser-backed validation paths
- occupied-port feedback now identifies the blocking PID and process name when the platform can resolve them
- cache validation now has repo-owned commands that reuse the tracked runtime contract instead of relying on route entry for discovery
- startup now reuses cache validation before Next.js starts, and GitHub Actions now enforces the tracked validation surface remotely
- the repository now tracks the raw-data cache exporter itself, plus one explicit `pnpm cache:rebuild` command and a manual self-hosted workflow for validating regenerated real-data caches

### 8. Circuit `3D` Startup Reading Became More Legible

- the full-circuit `3D` illustration no longer opens from a strict top-down board view
- startup camera behavior was moved into a shared helper so the oblique view stays deterministic and test-backed
- the first `3D` read now exposes stage depth and object height before the operator touches the camera controls

### 9. Workspace-Level Reading Notes Became Explicit

- active workspaces now include one compact reading-notes block close to the visible evidence itself
- those notes make color, geometry, and chart semantics explicit without repeating route-level copy
- `Live`, `Profiler`, and `Simulator` now distinguish more clearly between visible object geometry and the evidence carried by their histograms or time series
- the circuit inspector now states how to read stage frames, object forms, and anchor marks directly inside the route

### 10. Local App Startup Got One Simpler Manual Entry Point

- the repo-managed `pnpm dev` workflow remains the main path
- a local PowerShell wrapper now exists under `scripts/local/` for developers who want one explicit startup command with optional cache-root override and dry-run verification
- that helper does not replace the repo-managed workflow; it wraps it more explicitly for local manual use

### 11. Runtime Status Became Visible Inside The App

- the repository already had terminal-side cache validation, but the UI did not expose which cache or dataset was actually active
- `/diagnostics` now exposes dataset label, repo/cache version, cache root, capability flags, and loader-based contract health directly inside the app
- that surface stays intentionally separate from the operator workspaces so the main route set does not get noisier

### 12. Route-Specific Evidence Export Became Broader

- the first simulator-only export baseline proved that one external HTML artifact could carry operator evidence outside the live app session
- `Live State` now exports the active dense belt or live pile reading with current context instead of relying on screenshots alone
- `Profiler` now exports the selected summarized historical snapshot together with the tracked-quality history and snapshot-comparison context
- the shared HTML/SVG report grammar was extracted centrally, but route semantics remain separate so export structure does not collapse the meaning of the individual workspaces

## Repository Areas Touched Most Heavily

### `app/`

- route hero framing
- route-intent and route-basis semantics
- route entry-point descriptions

### `components/`

- workspace differentiation
- reusable inspector panels
- charting and rendering surfaces
- pile and circuit visual behavior

### `lib/`

- circuit presentation logic
- graph layout logic
- quality display and distribution logic
- simulator and profiler semantics

### `tests/`

- route regression coverage
- rendering behavior assertions
- shared component tests

## What This Phase Achieved

By the end of this phase, the product no longer reads like one generic inspector repeated five times. The routes are still evolving, but there is now a stronger distinction between:

- structure
- current dense state for belts and piles
- historical summary
- pile-centered discharge reading

## Remaining Direction

The next meaningful implementation effort still points toward:

- final route differentiation cleanup where overlap remains
- continued improvement of automatic circuit placement quality
- richer time semantics
- continued use of the current cache geometry more consistently across surfaces
- continued conversion of major issue threads into reusable problem-topic pages
- continued hardening of local developer workflows when repeated friction appears in normal repository use
