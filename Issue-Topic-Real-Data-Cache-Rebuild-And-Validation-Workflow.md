# Real-Data Cache Rebuild And Validation Workflow

## Related GitHub Records

- Issue `#151` `Add a repo-managed cache rebuild command with tests`
- Issue `#152` `Validate regenerated real app-ready cache in CI`
- PR `#153` `Add repo-managed real-data cache rebuild and validation workflow`

## Context

By `1.00.009`, the repository could:

- validate the app-ready cache with the same runtime contract used by the app
- run that validation automatically before `pnpm dev`
- enforce the normal build and browser baseline in GitHub Actions

But one gap remained: the recovery path still depended on calling a local Python script directly, and the repository had no tracked workflow for validating a freshly rebuilt cache against the real local dataset.

## Symptom

The repo could detect stale or broken app-ready caches, but it still lacked a repo-owned way to regenerate them and validate the regenerated output in a disciplined workflow.

The first attempt to turn cache rebuild into a tracked command exposed two environment-specific problems immediately:

1. Windows Python resolution from `tsx` did not match interactive terminal behavior.
2. The exporter needed external reference code (`mineral_tracking`) to unpickle the raw joblib state.

## Evidence

### First Real Failure

The first local `pnpm cache:rebuild --root .local/app-data/v1-test` run failed before any cache output was generated:

```text
Missing Python dependency for the app-ready cache exporter: joblib.
```

That proved the new repo-managed entry point was exercising a different Python path than the manually working local workflow.

### Second Real Failure

Once the launcher used the correct Python environment, the raw exporter failed later during model-state loading:

```text
ModuleNotFoundError: No module named 'mineral_tracking'
```

That proved the raw-state unpickling path still depended on the external reference source tree and could not be treated as a standalone pure-data export without documenting that dependency.

## Investigation Path

### Hypothesis 1: the new launcher itself was broken

The initial suspicion was that the TypeScript launcher was invoking Python incorrectly.

That turned out to be incomplete. The launcher was working, but its command-resolution logic was not matching the same executable that the interactive shell used.

### Hypothesis 2: `py -3` was the most stable Windows default

The first launcher version preferred `py -3` on Windows.

That looked reasonable on paper, but it was wrong for this environment. The repository already had a working `python` command with the needed packages, while `py -3` pointed to a different Python context.

### Hypothesis 3: a manual PATH file-existence check was sufficient

The launcher originally tried to resolve Python by checking candidate executable files across `PATH` entries.

That failed on Windows App Execution Aliases. Inside `tsx`, the manual file check and the actual process launch resolution did not behave the same way.

The final fix was to switch to OS-level command resolution:

- `where.exe` on Windows
- `which` on Unix-like systems

### Hypothesis 4: the exporter no longer needed the reference source tree

That was false.

The tracked exporter does not import the reference code in normal control flow, but the joblib model-state load still requires the `mineral_tracking` module to exist when unpickling the raw state object graph.

## Final Solution

The tracked fix included four parts:

1. A repo-managed rebuild command:
   - `pnpm cache:rebuild`

2. A tracked exporter path in the repository:
   - `scripts/generate_actual_cache.py`
   - `scripts/generate_actual_cache.requirements.txt`

3. A tested launcher surface:
   - `scripts/cache-rebuild.ts`
   - `lib/server/app-cache-rebuild.ts`

4. A manual self-hosted GitHub Actions workflow for real private datasets:
   - `.github/workflows/real-data-cache.yml`

The exporter now has explicit recovery guidance for:

- missing Python dependencies
- missing reference-repo import resolution

It also supports:

- `APP_CACHE_ROOT`
- `RAW_DATA_ROOT`
- `REFERENCE_ROOT`
- `PYTHON_BIN`

## Validation

The completed slice was validated with:

- `pnpm test -- app-cache-rebuild app-cache-check`
- `pnpm cache:rebuild --root .local/app-data/v1-test`
- deep cache check against the rebuilt alternate root
- `pnpm validate:real-data`
- `pnpm validate:full`

The key successful proof points were:

- alternate cache root rebuild succeeded
- rebuilt cache passed the deep contract check
- default cache rebuild succeeded and produced `appVersion 1.00.010`
- full lint, unit/component, build, and browser validation still passed afterward

## What This Topic Preserves

The important lesson is not only that the repository can now rebuild the cache. The more reusable lesson is this:

- repo-managed local workflows must be validated against the real environment, not only against the intended command shape
- Windows command resolution can diverge from manual PATH inspection
- raw-state exporters that unpickle model objects may still depend on source modules even when the output contract itself is fully repo-owned

Those details are easy to lose if the history is preserved only as “added `pnpm cache:rebuild`”.
