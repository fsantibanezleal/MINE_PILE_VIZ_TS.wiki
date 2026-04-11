# App-Ready Cache Validation Workflow

## Context

This topic captures the repository-side validation workflow added in issue `#146` and PR `#147`.

The purpose was to catch cache-contract problems before opening product routes, instead of discovering them later through route failures or manual browsing.

## Symptom

Before this workflow existed, the repository had no repo-owned command that answered a simple question:

- does the current app-ready cache actually satisfy the tracked runtime contract?

That meant contract problems were often discovered indirectly:

- by opening a route
- by hitting a runtime unavailable state
- by manually inspecting `.local/app-data/v1/`

## Investigation Path

### Initial Observation

The repository already had strong runtime loaders and explicit contract documentation, but there was no direct command to run those loaders against the current local cache as a repository workflow.

### Useful Insight

The right fix was not another ad-hoc shell script that checks a few files.  
The right fix was to reuse the same tracked runtime contract and data loaders the application already trusts.

## Root Cause

The repository had:

- a documented app-ready contract
- typed runtime loaders
- route-level error shaping

But it lacked:

- one explicit cache-validation command for local operation

## Final Solution

The repository now exposes:

- `pnpm cache:check`
- `pnpm cache:check:deep`

These commands validate the current app-ready root through the tracked runtime contract and check:

- manifest
- quality definitions
- registry
- circuit graph
- live summaries
- live dense belts
- live dense piles
- profiler index
- profiler manifests
- profiler snapshots

The deep mode walks all registered profiler snapshots instead of only the latest one per profiled object.

## Important Finding From The First Real Run

The first real repository run exposed a useful warning:

- the local cache still advertised `appVersion = 1.00.005`
- the repository had already moved to `1.00.008`

That did not mean the cache was unusable, but it was exactly the kind of drift that should be visible explicitly.  
After that warning appeared, the local cache was rebuilt and the check was rerun successfully.

## Validation

Validation for this workflow included:

- targeted unit coverage for the cache-check service
- contract-loader regression coverage
- `pnpm lint`
- `pnpm validate:build`
- `pnpm cache:check`
- `pnpm cache:check:deep`

## Why This Matters

This topic matters because it converts one recurring operational question into a repo-owned workflow:

- “is the current local cache actually valid for this app?”

That reduces the gap between:

- contract documentation
- runtime behavior
- local repository operation

## Residual Follow-Up

The cache-check workflow is now part of the repository, but future improvements should still prefer:

- reusing tracked loaders
- exposing actionable warnings, not just pass/fail
- keeping the local runtime story explicit and repeatable
