# Development And Validation

## Purpose

This page describes how the repository is intended to grow and how changes should be validated.

## Development Style

The product is expected to evolve through small tracked slices rather than large uncontrolled jumps.

The preferred pattern is:

1. identify one focused improvement
2. implement it with reusable logic where appropriate
3. keep route meaning explicit
4. validate the slice
5. track the release in versioned history

One current example of that pattern is the operator export pipeline: the repository now exposes route-specific HTML artifacts for `Simulator`, `Live State`, and `Profiler`, and follow-up issues can focus on image-native export or richer layout without forcing one oversized export abstraction into the same slice.

## Reuse Expectations

The repository already documents a reuse-first direction:

- extract shared components when the same operator-facing pattern appears in two or more routes with the same meaning
- keep route-local orchestration local unless it becomes genuinely shared
- prefer extracting shared formatting, summary, and distribution helpers before copying route logic

## Documentation Expectations

- tracked documentation stays in English
- reusable logic and shared components should carry clear purpose documentation when needed
- route assumptions about source, resolution, and time basis should be explained in product-facing surfaces, not only in code

## Validation Surface

The baseline validation commands are:

- `pnpm lint`
- `pnpm test`
- `pnpm build`
- `pnpm test:e2e`

The repository now also exposes combined helpers:

- `pnpm validate`
- `pnpm validate:build`
- `pnpm validate:full`

Not every slice needs the full browser suite, but route or rendering changes should keep the most relevant end-to-end coverage in mind.

## Local Dev Server Workflow

The repository now treats the local Next.js server as a repo-managed workflow rather than as a raw terminal convention.

Preferred commands:

- `pnpm dev`
- `pnpm dev:status`
- `pnpm dev:stop`
- `pnpm dev:restart`
- `pnpm dev:raw`

There are now repo-local PowerShell helpers for clean-clone bootstrap, cache rebuild, and local startup, and they are intentionally numbered in execution order:

- `powershell -ExecutionPolicy Bypass -File scripts/local/01-install-machine-prerequisites.ps1`
- `powershell -ExecutionPolicy Bypass -File scripts/local/02-install-local-requirements.ps1`
- `powershell -ExecutionPolicy Bypass -File scripts/local/03-rebuild-local-app-data.ps1`
- `powershell -ExecutionPolicy Bypass -File scripts/local/04-start-local-app.ps1`

Current intent:

- `01-install-machine-prerequisites.ps1` is the optional elevated preflight for machine-scope Node.js and Python installation when a new workstation or machine policy requires administrator-installed toolchain prerequisites
- `02-install-local-requirements.ps1` is the clean-clone bootstrap entry point inside the repo; it verifies the local toolchain, attempts user-scope installation of missing Node.js or Python through `winget`, creates the repo-managed Python exporter environment under `.local/python-tools/cache-rebuild`, and installs repo dependencies
- `03-rebuild-local-app-data.ps1` takes a raw `data/` tree or an explicit `-RawDataRoot`, rebuilds `.local/app-data/v1/` or another `-AppDataRoot`, and can run cache validation immediately afterward
- `04-start-local-app.ps1` remains the thin local startup wrapper; it resolves the repository root, applies an optional `APP_DATA_ROOT`, supports `-SkipCacheCheck`, and exposes `-DryRun`

Together, these wrappers reduce ambiguous local setup, keep recovery explicit inside the repository itself, and make the clean-clone workflow easier to repeat without rereading all of the README or issue history.

The current workflow also reports the blocking PID and, when available, the blocking process name when the default local port is occupied by a different process.

The repository now also includes explicit cache-validation commands:

- `pnpm cache:check`
- `pnpm cache:check:deep`
- `pnpm cache:rebuild`
- `pnpm validate:real-data`

These commands reuse the tracked runtime contract instead of inventing a second unchecked validation path.

The application itself now exposes a lighter runtime-status view at `/diagnostics`. That route is not a replacement for terminal-side validation, but it does let maintainers confirm cache identity, version alignment, and loader-based contract health from inside the web app.

The managed `pnpm dev` workflow now reuses that same validation surface as a startup preflight before Next.js starts.

The rebuild path is now also repo-managed:

- `pnpm cache:rebuild` regenerates the app-ready cache from raw local data
- `--root` can redirect the generated cache target
- `--raw-root` can redirect the raw dataset source
- `PYTHON_BIN` can force one Python launcher
- `REFERENCE_ROOT` can point to the reference source tree when the raw model state needs the external `mineral_tracking` module
- `scripts/generate_actual_cache.requirements.txt` records the Python package baseline for the exporter

## GitHub Actions Baseline

The repository now also expects GitHub Actions to run the tracked validation surface on pushes and pull requests:

- `pnpm validate:build`
- `pnpm test:e2e`

For real private datasets, the repository now also tracks one manual self-hosted workflow:

- `.github/workflows/real-data-cache.yml`

That workflow rebuilds the app-ready cache from the configured raw-data root and then runs the deep cache contract check against the regenerated output.

## Versioning Policy

The tracked version format is fixed-width:

- `x.xx.xxx`

Interpretation:

- rightmost block: merged tracked slices
- middle block: broader grouped milestone when intentionally declared
- leftmost block: major baseline shift

## Release Tracking

Release tracking currently lives in:

- `CHANGELOG.md`
- `README.md`

The wiki history pages complement that release log with grouped narrative rather than replacing it.

## Local Runtime Expectations

The product is local-first:

- the runtime cache is expected under `.local/app-data/v1/`
- `APP_DATA_ROOT` can override that root
- `data/` remains excluded from the tracked repository

## Current Development Principles

- keep route differentiation explicit
- avoid repeating the same information across multiple panels or routes
- preserve shared semantics across workspaces
- keep runtime-contract failures visible and explicit
- prefer general parametric layout rules over hardcoded one-off behavior
