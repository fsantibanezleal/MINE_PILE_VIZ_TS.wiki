# Issue Topics

## Purpose

This section captures relevant product and engineering problems as reusable knowledge, not only as closed issue numbers.

For major issues, the wiki should preserve:

- the operator-visible symptom
- the evidence used to prove the issue
- the reasoning path used during debugging
- the main intermediate hypotheses
- the final resolution
- the validation and regression coverage that made the fix trustworthy

## Why This Section Exists

The GitHub issue itself is still the operational record for delivery, status, and discussion.

This wiki section complements it by preserving the part that is easiest to lose over time:

- why the problem was hard
- what was tried
- what turned out to be misleading
- which proof finally made the problem understandable

## Documentation Pattern For Future Topics

Each topic page should follow a similar shape:

1. Context and related issue or PR links
2. Symptom definition
3. Evidence gallery
4. Investigation path
5. Root cause
6. Final solution
7. Validation and regression coverage
8. Residual follow-up, if any

## Current Topics

| Topic | Main Surface | Status | Notes |
|---|---|---|---|
| [3D Stockpile Voxel Rendering And Color Visibility](Issue-Topic-3D-Stockpile-Voxel-Rendering) | `3D` pile views | resolved | Captures the black-voxel and invisible-voxel debugging path |
| [Managed Local Dev Server Workflow](Issue-Topic-Managed-Local-Dev-Server-Workflow) | local repository operation | resolved | Captures the duplicated `next dev` ambiguity and the repo-managed recovery flow |
| [App-Ready Cache Validation Workflow](Issue-Topic-App-Ready-Cache-Validation) | local runtime contract | resolved | Captures the move from route-discovered cache failures to repo-owned cache validation |
| [Startup Cache Preflight](Issue-Topic-Startup-Cache-Preflight) | local startup path | resolved | Captures the move from optional cache validation into the default managed `pnpm dev` workflow |
| [Real-Data Cache Rebuild And Validation Workflow](Issue-Topic-Real-Data-Cache-Rebuild-And-Validation-Workflow) | local exporter + self-hosted validation | resolved | Captures the tracked rebuild path, Windows Python-resolution pitfall, and reference-repo dependency surfaced by the real exporter |

## Relationship To The Repository

Use the repository issue or pull request when you need:

- operational state
- comments tied to delivery
- code review timeline

Use this wiki section when you need:

- the debugging narrative
- curated evidence
- a compact reasoning trail
- a stable explanation that can be reused later
