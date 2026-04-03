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

## Core Runtime Objects

| Contract Area | Purpose |
|---|---|
| App manifest | dataset label, version, latest timestamp, capabilities |
| Object registry | object identities and route references |
| Quality definitions | display labels, kinds, ranges, category dictionaries |
| Live snapshots | current belt and object state |
| Stockpile datasets | dense current internal pile content |
| Profiler index and snapshots | historical summarized views through time |

## Quality Handling

The UI distinguishes:

- numerical qualities
- categorical qualities

Categorical values are treated as categories, not as arbitrary numeric values. Where dictionaries are available, labels shown to operators should come from configured mapping rather than raw technical field names.

## Cache Discipline

The product expects contract stability from the cache, including:

- explicit object identity
- explicit dimensionality
- route capabilities declared in the manifest
- safe fallback behavior when a capability or file is unavailable

## Operational Notes

- `data/` is intentionally excluded from the tracked repository
- `.local/` is used for local runtime and temporary development artifacts
- the tracked repo documents the contract but does not embed the raw-source conversion pipeline

## Related Repository Docs

For the tracked repository version of the same contract guidance, see:

- `README.md`
- `docs/app-data-contract.md`
- `docs/local-runtime-guide.md`
