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
- live pile datasets
- profiler index and snapshots

## Contract Layout Diagram

![App-ready cache layout](assets/diagrams/cache-contract-layout.svg)

The diagram is intentionally high-level. The point is not to reproduce every file name, but to keep the major contract surfaces explicit:

- top-level metadata and routing files
- dense live payloads
- summarized profiler payloads
- registry references that connect object ids to route-specific data files

## Core Runtime Objects

| Contract Area | Purpose |
|---|---|
| App manifest | dataset label, version, latest timestamp, capabilities |
| Object registry | object identities and route references |
| Quality definitions | display labels, kinds, ranges, category dictionaries |
| Live snapshots | current dense belt and pile state |
| Live pile datasets | dense current internal pile content under `live/piles/` |
| Profiler index and snapshots | historical summarized views through time |

## Capability Model

The manifest is expected to tell the product which route families are safe to use.

Typical capability areas:

- circuit
- live
- stockpiles
- profiler

The UI should not assume every route is always available just because one part of the cache exists.

The `stockpiles` capability is still preserved in the manifest as a compatibility surface because the runtime keeps `/stockpiles` and `/api/stockpiles/{pileId}` as legacy aliases. The active operator reading model, however, treats dense current pile inspection as part of `Live State > Piles / VPiles`.

## Quality Handling

The UI distinguishes:

- numerical qualities
- categorical qualities

Categorical values are treated as categories, not as arbitrary numeric values. Where dictionaries are available, labels shown to operators should come from configured mapping rather than raw technical field names.

Mass distributions should remain mass-weighted, not count-weighted by simple record frequency.

## Mathematical Semantics

The runtime contract is not only a file contract; it is also a semantic contract.

### Numerical weighted mean

```text
q_bar = (sum of (m_i * q_i)) / (sum of m_i)
```

### Dominant categorical value

```text
c_star = argmax_k (sum of m_i where c_i = k)
```

### Numerical histogram bin mass

```text
H_k = sum of (m_i * 1[q_i belongs to bin k])
```

Those same semantics are explained more fully in [Computation And Visualization Semantics](Computation-And-Visualization-Semantics).

## Dense Versus Summarized State

The product uses two broad runtime families:

- dense current state for live belts and live piles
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

## Current Contract Notes

The current contract already supports:

- pile and virtual-pile dimensionality aligned with configuration and reporting
- resolved pile-relative anchor coordinates
- relative feed/discharge footprint spans through `spanX` and `spanY`
- profiler-only simulator playback using `08_reporting`
- simulator object manifests plus per-step payloads under `simulator/objects/<objectId>/steps/<snapshotId>/`
- simulator step discovery from `data/08_reporting/<object>/<dimension>/sims` at the same level as `history`
- generated simultaneous feeder-output snapshots for each simulator step, so the web app reads one pile step plus all configured feeder columns from the cache instead of re-projecting them in the browser
- repo-managed rebuild and real-data cache validation through tracked maintenance workflows

The main remaining work is now less about missing core fields and more about keeping product interpretation and route semantics aligned with the cache that already exists.

## Operational Notes

- `data/` is intentionally excluded from the tracked repository
- `.local/` is used for local runtime and temporary development artifacts
- the tracked repo documents the contract but does not embed the raw-source conversion pipeline

## Related Repository Docs

For the tracked repository version of the same contract guidance, see:

- `README.md`
- `docs/app-data-contract.md`
- `docs/local-runtime-guide.md`
