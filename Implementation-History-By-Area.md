# Implementation History By Area

## Purpose

This page tracks implementation evolution by theme instead of by release number.

It exists for readers who want to understand how the product changed in areas such as stack, infrastructure, rendering, route semantics, or runtime contract design without scanning the full chronological history.

## Main Thematic Areas

### Stack And Rendering

Main direction:

- the product stabilized around `Next.js`, `React`, `TypeScript`, and a local-first runtime model
- `React Flow` plus `dagre` remained the abstract circuit-diagram stack
- `React + SVG` became the custom `2D` illustration surface
- `react-three/fiber` plus `three` plus `drei` remained the `3D` base

Main implementation evolution:

- circuit layout logic moved from looser placement into a shared stage-board model
- `3D` pile rendering moved away from fragile instance-color behavior and toward explicit merged visible geometry
- literal histogram rendering replaced approximate visual summaries for numeric distributions

### Runtime And Data Contract

Main direction:

- the repository consumes an app-ready local cache
- raw-source serialization remains outside the repository
- server-side readers validate manifests, object references, and partial availability more explicitly over time

Main implementation evolution:

- cache loading became more defensive
- route surfaces now degrade more gracefully when data is incomplete
- profiler, live state, and pile content loading became more explicit about source and resolution
- dense current pile datasets were reordered under `live/piles/`, while `/api/stockpiles/{pileId}` stayed as a legacy alias

### Product Model And Route Semantics

Main direction:

- the active routed views should answer different operator questions
- shared components are acceptable, but repeated meaning is not

Main implementation evolution:

- `Circuit` was pulled toward structural reading
- `Live State` became the dense current route for both belts and piles
- the former `Stockpiles` workspace was folded into `Live > Piles / VPiles`, while `/stockpiles` remained only as a compatibility redirect
- `Profiler` gained a more explicit historical-summary identity
- `Simulator` moved toward a pile-centered discharge reading instead of another pile page

### Validation, Evidence, And Delivery Discipline

Main direction:

- non-trivial visual fixes should be backed by concrete evidence
- validation history should remain close to the explanation
- the project should preserve not only outcomes, but also relevant reasoning paths

Main implementation evolution:

- screenshots started being attached to issues for rendering defects
- the wiki now contains problem-topic pages for durable debugging history
- implementation history is now split into chronological and thematic views

### Repository Structure And Reuse

Main direction:

- reusable display logic should move into shared components and library helpers
- route pages should describe intent, while workspaces provide the route-specific behavior

Main implementation evolution:

- repeated inspector fragments were progressively extracted
- route basis and route intent became shared building blocks
- quality display, material-time views, and semantic panels became reusable across workspaces

## How To Read This Together With Other Wiki Pages

- Use [Implementation History](Implementation-History) for the high-level map.
- Use [Implementation History 2026-04](Implementation-History-2026-04) for chronology.
- Use [Issue Topics](Issue-Topics) when a specific debugging path matters more than the broad release narrative.
