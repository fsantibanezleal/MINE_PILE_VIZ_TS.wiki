# MINE_PILE_VIZ_TS Wiki

Mine Pile Visualizer is a local-first web application for exploring circuit topology, current dense belt and pile state, and historical profiler snapshots produced by a mineral tracking simulation engine.

The wiki is organized by reading intent so different audiences can go directly to the layer they need:

- [System Overview](System-Overview)
- [Version Alignment](Version-Alignment)
- [Business Context](Business-Context)
- [Functional Views](Functional-Views)
- [Technical Architecture](Technical-Architecture)
- [Runtime And Data Contract](Runtime-And-Data-Contract)
- [Computation And Visualization Semantics](Computation-And-Visualization-Semantics)
- [Rendering Stack And Licensing](Rendering-Stack-And-Licensing)
- [Repository Structure](Repository-Structure)
- [Development And Validation](Development-And-Validation)
- [Issue Topics](Issue-Topics)
- [Implementation History](Implementation-History)
- [Implementation History By Area](Implementation-History-By-Area)

## Recommended Reading Paths

### Product And Business Reading

1. [Business Context](Business-Context)
2. [System Overview](System-Overview)
3. [Functional Views](Functional-Views)
4. [Implementation History](Implementation-History)

### Technical Reading

1. [System Overview](System-Overview)
2. [Version Alignment](Version-Alignment)
3. [Technical Architecture](Technical-Architecture)
4. [Runtime And Data Contract](Runtime-And-Data-Contract)
5. [Computation And Visualization Semantics](Computation-And-Visualization-Semantics)
6. [Rendering Stack And Licensing](Rendering-Stack-And-Licensing)
7. [Repository Structure](Repository-Structure)

### Contributor Reading

1. [System Overview](System-Overview)
2. [Version Alignment](Version-Alignment)
3. [Repository Structure](Repository-Structure)
4. [Development And Validation](Development-And-Validation)
5. [Implementation History](Implementation-History)

### Debugging And Evidence Reading

1. [Issue Topics](Issue-Topics)
2. [3D Stockpile Voxel Rendering And Color Visibility](Issue-Topic-3D-Stockpile-Voxel-Rendering)
3. [Implementation History](Implementation-History)

## Current Product Baseline

| Topic | Current State |
|---|---|
| Active tracked version | `1.00.017` |
| Routed workspaces | `4` |
| Views | circuit, simulator, live state, profiler |
| Pile dimensional support | `1D`, `2D`, `3D` |
| Runtime contract | JSON manifests and metadata + Arrow IPC tables |
| Runtime mode | local-first |
| Theme modes | dark, light |

## What This Wiki Covers

- why the product exists and which operator questions it answers
- how each route differs from the others
- which libraries and rendering approaches are used in the product
- what the runtime cache is expected to provide
- how the repository is structured
- how major problems were investigated, evidenced, and resolved
- how implementation decisions have evolved through tracked slices

## What This Wiki Does Not Cover

- internal details of upstream simulation-model implementation
- raw-source serialization code
- private operational documents outside this repository

## Quick Orientation

If you are opening the project for the first time, the shortest accurate summary is:

- the most efficient single-page orientation is now [System Overview](System-Overview)
- the fastest version-drift check is now [Version Alignment](Version-Alignment)
- `Circuit` is the structural reading of the modeled area
- `Live State` is the dense current reading for both belts and piles, including simultaneous direct-feeder evidence under multi-output piles
- `Profiler` is the historical summarized reading
- `Simulator` is the pile-centered discharge reading driven by generated `sims` steps, with all direct feeder outputs visible together under the pile and one exportable HTML report for the active simulated state
- `Live State` and `Profiler` now also expose route-specific HTML reports instead of relying only on screenshots or ad hoc manual capture
- `Diagnostics` is a maintenance-facing runtime status surface, not a fifth operator workspace
- each active workspace now also exposes one compact reading-notes block so color, geometry, and evidence basis stay explicit inside the route itself
- `/stockpiles` remains only as a compatibility redirect into `Live > Piles / VPiles`

These routes share some UI building blocks, but they should not answer the same question.

## Current Open Direction

The current implementation direction still points toward:

- final cleanup where routed views still overlap semantically
- continued improvement of automatic circuit layout quality
- richer time semantics across views
- continued consolidation of operator documentation around the four active workspaces
- continued use of issue evidence and problem-topic pages for non-trivial debugging paths
- continued improvement of repo-owned local development and validation workflows
- continued hardening of the raw-data-to-cache rebuild path and its self-hosted validation surface
- continued refinement of route-specific export artifacts now that `Simulator`, `Live State`, and `Profiler` all expose HTML report baselines
- image-native export for the most visual operator surfaces
- better layout breathing room for high-output simultaneous feeder rows
