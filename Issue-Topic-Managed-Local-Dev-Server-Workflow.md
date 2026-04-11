# Managed Local Dev Server Workflow

## Context

This topic captures the local-development workflow changes delivered in repository PR `#142` and the follow-up hardening in PR `#145`.

The objective was not to change product behavior. It was to make local repository operation predictable and to stop normal development from falling into ambiguous multi-server states.

## Symptom

The repository could enter a confusing local state when `pnpm dev` was started more than once from the same checkout.

Observed behavior:

- port `3000` was already in use
- Next.js silently shifted the new session to another port
- the terminal still reported that another dev server was already running
- developers had to fall back to ad-hoc `taskkill` usage instead of one repo-owned workflow

## Evidence

The clearest local evidence came from the repo-local error log:

```text
Port 3000 is in use by process 65228, using available port 3001 instead.
Another next dev server is already running.
```

That was enough to prove that the problem was not a product route failure or a cache issue. It was a local operability problem around duplicated `next dev` processes.

The follow-up improvement then added another useful piece of evidence: when the port is occupied by a different local process, the managed workflow now reports the blocking PID and process name directly in the terminal.

## Investigation Path

### First Observation

The repo already kept `.local/dev-server.err.log`, which showed the duplicated-server state clearly.

### Misleading Direction

It would have been easy to treat the problem as "just a stale port" and keep relying on manual process killing.

That would not have fixed the real issue:

- no repo-owned state
- no consistent developer command set
- no single preferred recovery path

### Useful Insight

The right fix was to treat the local dev server as a managed repository workflow, not as an informal terminal convention.

## Root Cause

The repository used raw `next dev` as its default local entry point.

That meant:

- no repo-local record of the active dev server
- no clear distinction between "this repo already has a server" and "some other process owns the port"
- no first-class stop or restart command

## Final Solution

The repository now wraps `pnpm dev` in a repo-managed launcher:

- `pnpm dev`
- `pnpm dev:status`
- `pnpm dev:stop`
- `pnpm dev:restart`
- `pnpm dev:raw`

The managed flow now:

- records one explicit local state file under `.local/`
- keeps the default workflow pinned to one explicit port
- refuses to drift silently into a second port for the normal path
- gives the repository an intentional status/stop/restart surface
- reports the blocking PID and process name when the default port is occupied by a different local process and the operating system can resolve that owner

The same change also introduced combined validation helpers:

- `pnpm validate`
- `pnpm validate:build`
- `pnpm validate:full`

## Validation

The fix was validated in three ways.

### Manual Lifecycle Validation

- `pnpm dev`
- `pnpm dev:status`
- `pnpm dev`
- `pnpm dev:stop`

That proved the repo could now detect and manage its own local dev server explicitly.

### Manual Occupied-Port Validation

- bind an external listener to `127.0.0.1:3000`
- run `pnpm dev:status`
- run `pnpm dev`

That proved the repo could now explain which other local process was blocking the normal startup path.

### Full Repository Validation

- `pnpm validate:full`

This covered:

- `eslint`
- `vitest`
- `next build`
- `playwright`

## Why This Matters

This topic is useful because it captures a class of issue that often disappears from memory once the commands work again.

The important reusable lesson is:

- when a repository has repeated local operational friction, it should usually expose a repo-owned workflow instead of relying on terminal folklore

## Residual Follow-Up

The managed local workflow is now documented and versioned, but future local tooling work should still prefer:

- repo-owned commands
- explicit validation surfaces
- minimal ambiguity about active local processes
