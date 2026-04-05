# Business Context

## Product Intent

Mine Pile Visualizer exists to turn app-ready outputs from a mineral tracking simulation engine into a coherent operator-facing reading surface.

The goal is not to replace the engine. The goal is to make its outputs inspectable in a way that preserves:

- circuit structure
- current transport state
- current internal pile structure
- historical summary evolution

## Why The Product Is Needed

Operational review often requires moving between multiple questions that are difficult to answer from raw files alone:

- How is the modeled area connected from stage to stage?
- What is currently moving through transport objects?
- What does the inside of one pile look like right now?
- How does summarized content change through time?
- How does one pile organize downstream discharge structure?

Those questions are related, but they are not the same question. The product is therefore organized into separate routed workspaces instead of one overloaded screen.

## Who The Product Is For

The product currently serves three broad reading needs:

- operators or engineers who need a fast visual read of the modeled area
- reviewers who need to compare current state versus historical summary
- developers or analysts who need to verify that the runtime cache is being interpreted correctly

These audiences overlap, but they do not need the same evidence first.

## Primary Operator Questions

| Route | Primary Question |
|---|---|
| `Circuit` | How is the modeled circuit organized structurally? |
| `Live State` | What is physically present right now inside tracked belts and piles? |
| `Profiler` | How do summarized snapshots change through time? |
| `Simulator` | How does one selected pile organize downstream discharge routes? |

## Operator Reading Flow

The product is built around a progressive reading flow:

1. Start with structure in `Circuit`
2. Move to current dense state in `Live State`
3. Stay in `Live State > Piles / VPiles` when the question becomes internal pile content
4. Review historical summarized change in `Profiler`
5. Use `Simulator` when one pile becomes the center of the discharge-reading problem

That flow matters because the same object can be structurally relevant, currently active, historically summarized, and pile-centric at different moments of the same review.

## Decisions The Product Supports

The application is meant to support decisions such as:

- whether the modeled circuit structure is being interpreted correctly
- whether the current transport picture matches expectations
- whether the selected quality distribution inside one pile looks plausible
- whether summarized historical snapshots are shifting in the expected direction
- whether one pile's reclaim structure is being read coherently through its downstream routes

## Current Route Baseline

The active operator surface now has four routed workspaces:

- `Circuit`
- `Live State`
- `Profiler`
- `Simulator`

`/stockpiles` remains only as a compatibility alias that redirects into `Live State > Piles / VPiles`. It is no longer treated as a distinct operator workspace.

## Product Principles

- One route should answer one main question first.
- Shared UI is acceptable only when the surrounding meaning remains route-specific.
- The runtime contract must stay explicit and inspectable.
- The product must remain usable from a local cache without hidden services.

## Boundaries And Non-Goals

The product intentionally avoids:

- exposing upstream internal modeling details
- embedding raw-source conversion logic in tracked code
- turning the wiki or repository docs into a substitute for private operational documents

The product is documented and presented as a visualizer over app-ready outputs, not as a direct window into upstream engine internals.
