# MINE_PILE_VIZ_TS Wiki

Mine Pile Visualizer is a local-first web application for exploring circuit topology, current transport state, internal stockpile structure, and historical profiler snapshots produced by a mineral tracking simulation engine.

The wiki is organized by reading intent so different audiences can go directly to the layer they need:

- [Business Context](Business-Context)
- [Functional Views](Functional-Views)
- [Technical Architecture](Technical-Architecture)
- [Runtime And Data Contract](Runtime-And-Data-Contract)
- [Rendering Stack And Licensing](Rendering-Stack-And-Licensing)
- [Repository Structure](Repository-Structure)
- [Development And Validation](Development-And-Validation)
- [Issue Topics](Issue-Topics)
- [Implementation History](Implementation-History)
- [Implementation History By Area](Implementation-History-By-Area)

## Recommended Reading Paths

### Product And Business Reading

1. [Business Context](Business-Context)
2. [Functional Views](Functional-Views)
3. [Implementation History](Implementation-History)

### Technical Reading

1. [Technical Architecture](Technical-Architecture)
2. [Runtime And Data Contract](Runtime-And-Data-Contract)
3. [Rendering Stack And Licensing](Rendering-Stack-And-Licensing)
4. [Repository Structure](Repository-Structure)

### Contributor Reading

1. [Repository Structure](Repository-Structure)
2. [Development And Validation](Development-And-Validation)
3. [Implementation History](Implementation-History)

### Debugging And Evidence Reading

1. [Issue Topics](Issue-Topics)
2. [3D Stockpile Voxel Rendering And Color Visibility](Issue-Topic-3D-Stockpile-Voxel-Rendering)
3. [Implementation History](Implementation-History)

## Current Product Baseline

| Topic | Current State |
|---|---|
| Active tracked version | `0.01.069` |
| Routed workspaces | `5` |
| Views | circuit, simulator, live state, stockpiles, profiler |
| Stockpile dimensional support | `1D`, `2D`, `3D` |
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

- `Circuit` is the structural reading of the modeled area
- `Live State` is the dense current transport reading
- `Stockpiles` is the dense current internal pile reading
- `Profiler` is the historical summarized reading
- `Simulator` is the pile-centered discharge reading

These routes share some UI building blocks, but they should not answer the same question.

## Current Open Direction

The current implementation direction still points toward:

- deeper differentiation where routed views still overlap
- continued improvement of automatic circuit layout quality
- richer time semantics across views
- richer cache-driven pile I/O geometry once the runtime contract expands
- continued use of issue evidence and problem-topic pages for non-trivial debugging paths
