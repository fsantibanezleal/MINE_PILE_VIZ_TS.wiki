# Version Alignment

## Purpose

This page exists to answer one practical maintenance question quickly:

is the wiki still aligned with the current tracked application version, or has documentation drifted behind the main app?

## Current Audit Result

Current audited tracked version:

- `1.00.017`

Primary sources checked during this audit:

| Source | Expected role | Current value | Status |
|---|---|---|---|
| `package.json` | package/release source of truth | `1.00.017` | aligned |
| `lib/app-config.ts` | runtime UI version constant | `1.00.017` | aligned |
| `CHANGELOG.md` | tracked release history | active tracked version `1.00.017` | aligned |
| `Home.md` | wiki landing summary | active tracked version `1.00.017` | aligned |
| `Implementation-History-2026-04.md` | latest wiki release narrative | latest row `1.00.017` | aligned |

Result:

- the wiki is currently aligned with the tracked app baseline at `1.00.017`
- historical references to older versions still exist in issue-topic pages and implementation history, but those are intentional historical records rather than documentation drift

## Recent Release Map

Use this shorter map when you need a fast explanation of what changed recently without scanning the full repository changelog.

| Version | Main product change |
|---|---|
| `1.00.013` | live piles and simulator gained simultaneous direct feeder evidence for multi-output pile reading |
| `1.00.014` | simulator moved to cache-driven `sims` playback instead of browser-side future projection |
| `1.00.015` | diagnostics route was added for runtime, dataset, and cache-contract status |
| `1.00.016` | simulator gained exportable HTML evidence and its `3D` controls were realigned with the other pile-focused routes |
| `1.00.017` | route-specific HTML export was extended into `Live State` and `Profiler` |

For the full release-by-release record, use the repository `CHANGELOG.md`.

## How To Check Drift Next Time

If you want to verify quickly whether documentation is behind the app again, use this order:

1. check `package.json`
2. check `lib/app-config.ts`
3. check the active tracked version in `CHANGELOG.md`
4. check the version shown in wiki `Home.md`
5. check the latest release mentioned in `Implementation-History-2026-04.md`

If those five points disagree, the documentation is drifting.

## Runtime Version Checks Inside The App

There are also two runtime-facing checks that help when a local cache may be stale:

- `/diagnostics` compares repository version and cache version inside the app
- `pnpm cache:check` warns when the app-ready cache advertises an `appVersion` different from the current repository version

Those checks answer a different question than this page:

- this page checks whether the documentation is aligned with the tracked codebase
- diagnostics and cache-checks verify whether the local dataset/cache is aligned with the current repository version

## Scope Boundary

This page is for current version alignment only.

It should not remove older version mentions from:

- issue-topic pages
- changelog entries
- implementation history

Those older mentions are valid when they describe when a change happened.
