# Startup Cache Preflight

## Context

This topic captures the startup cache-preflight workflow introduced through repository issues `#148` and `#149`, delivered in PR `#150`.

The aim was to stop normal local startup from reaching Next.js before the repository had confirmed that the current app-ready cache was structurally usable.

## Symptom

Before this change, `pnpm dev` could still start the local app even when the app-ready cache had drifted or was structurally incomplete.

That meant cache problems were discovered too late:

- after route entry
- after runtime error shaping
- after manual browsing inside `.local/app-data/v1/`

## Evidence

The first real run of the startup preflight immediately exposed a genuine local cache problem:

```text
App-ready file missing
Live object summaries could not be found in the configured app-ready cache.
Affected path: live/object-summaries.json
```

That was useful because it proved the new preflight was not just theoretical. It immediately caught a real broken local runtime boundary before the app tried to serve pages.

## Investigation Path

### Existing Strength

The repository already had:

- explicit runtime loaders
- a documented contract
- a repo-owned cache-check command

### Missing Piece

The normal startup path still did not use that contract check.  
So the local repository workflow was still weaker than the runtime contract it already documented.

### Useful Insight

The best place to catch contract breakage is before the managed local server starts, not after routes begin loading.

## Root Cause

The repository had validation tools, but `pnpm dev` still treated startup and cache integrity as separate concerns.

## Final Solution

The managed `pnpm dev` workflow now:

- runs a shallow app-ready cache preflight before starting Next.js
- fails fast on real contract errors
- continues on warnings when the cache is usable but drifted
- preserves an escape hatch through `SKIP_APP_CACHE_CHECK=1` for intentional bypass cases

The same implementation phase also introduced a tracked GitHub Actions baseline so the repository now has both:

- local repo-owned preflight behavior
- remote repository validation on push and pull request

## Validation

Validation for this topic included:

- the real preflight failure shown above
- local cache rebuild through the tracked local generation path
- a clean rerun of `pnpm cache:check`
- `pnpm validate:full`
- manual `pnpm dev` startup after the preflight path was enabled

## Why This Matters

This topic matters because it aligns three layers that previously drifted apart:

- contract documentation
- startup workflow
- repository validation

## Residual Follow-Up

Future repository-operability improvements should keep following the same rule:

- if the repository already has a trusted validation path, normal startup and CI should reuse it instead of bypassing it
