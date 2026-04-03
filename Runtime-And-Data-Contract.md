# Runtime And Data Contract

## Runtime Boundary

The repository consumes an app-ready cache only. It does not keep raw-source serializers or upstream conversion logic in tracked code.

Default runtime root:

- `.local/app-data/v1/`

Optional override:

- `APP_DATA_ROOT`

## Contract Shape

The cache is designed around:

- JSON manifests and metadata
- registry and capability files
- Arrow IPC tables for dense block and cell records

## Typical Runtime Layout

The exact cache may evolve, but the runtime currently expects contract areas like these:

- app manifest
- object registry
- quality definitions
- circuit graph
- live belt snapshots
- current pile datasets
- profiler index and snapshots

## Core Runtime Objects

| Contract Area | Purpose |
|---|---|
| App manifest | dataset label, version, latest timestamp, capabilities |
| Object registry | object identities and route references |
| Quality definitions | display labels, kinds, ranges, category dictionaries |
| Live snapshots | current belt and object state |
| Stockpile datasets | dense current internal pile content |
| Profiler index and snapshots | historical summarized views through time |

## Capability Model

The manifest is expected to tell the product which route families are safe to use.

Typical capability areas:

- circuit
- live
- stockpiles
- profiler

The UI should not assume every route is always available just because one part of the cache exists.

## Quality Handling

The UI distinguishes:

- numerical qualities
- categorical qualities

Categorical values are treated as categories, not as arbitrary numeric values. Where dictionaries are available, labels shown to operators should come from configured mapping rather than raw technical field names.

Mass distributions should remain mass-weighted, not count-weighted by simple record frequency.

## Dense Versus Summarized State

The product uses two broad runtime families:

- dense current state for live belts and current stockpiles
- summarized historical state for profiler snapshots

That distinction matters because:

- dense current state supports detailed current inspection
- summarized history supports time navigation with reduced resolution

The two should not be documented or interpreted as if they were interchangeable.

## Cache Discipline

The product expects contract stability from the cache, including:

- explicit object identity
- explicit dimensionality
- route capabilities declared in the manifest
- safe fallback behavior when a capability or file is unavailable
- explicit references from registry entries to the route payloads they need

## Current Known Contract Gaps

The current roadmap still expects richer cache support in areas such as:

- resolved dynamic pile I/O geometry
- pile feed and discharge footprint geometry
- richer time-aligned downstream route history for simulator views

These are product directions, not failures of the current cache.

## Operational Notes

- `data/` is intentionally excluded from the tracked repository
- `.local/` is used for local runtime and temporary development artifacts
- the tracked repo documents the contract but does not embed the raw-source conversion pipeline

## Related Repository Docs

For the tracked repository version of the same contract guidance, see:

- `README.md`
- `docs/app-data-contract.md`
- `docs/local-runtime-guide.md`
