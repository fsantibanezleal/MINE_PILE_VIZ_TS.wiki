# MINE_PILE_VIZ_TS Wiki

Mine Pile Visualizer is a local-first web application for exploring circuit topology, current transport state, internal stockpile structure, and historical profiler snapshots produced by a mineral tracking simulation engine.

This wiki is organized by reading intent so different audiences can go directly to the layer they need:

- [Business Context](Business-Context)
- [Functional Views](Functional-Views)
- [Technical Architecture](Technical-Architecture)
- [Runtime And Data Contract](Runtime-And-Data-Contract)
- [Implementation History](Implementation-History)

## Recommended Reading Paths

### Business-first

1. [Business Context](Business-Context)
2. [Functional Views](Functional-Views)
3. [Implementation History](Implementation-History)

### Technical-first

1. [Technical Architecture](Technical-Architecture)
2. [Runtime And Data Contract](Runtime-And-Data-Contract)
3. [Implementation History](Implementation-History)

## Current Product Baseline

| Topic | Current State |
|---|---|
| Active tracked version | `0.01.059` |
| Routed workspaces | `5` |
| Views | circuit, simulator, live state, stockpiles, profiler |
| Stockpile dimensional support | `1D`, `2D`, `3D` |
| Runtime contract | JSON manifests and metadata + Arrow IPC tables |
| Runtime mode | local-first |

## What This Wiki Covers

- Why the product exists and what operator questions it is meant to answer
- How each route differs from the others
- Which libraries and rendering approaches are used in the product
- How the runtime cache is structured
- How the product has evolved through tracked implementation slices

## What This Wiki Does Not Cover

- Internal details of upstream simulation-model implementation
- Raw-source serialization code
- Private operational documents outside this repository
