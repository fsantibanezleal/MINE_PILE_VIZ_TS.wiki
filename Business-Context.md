# Business Context

## Product Intent

Mine Pile Visualizer exists to turn app-ready outputs from a mineral tracking simulation engine into a coherent operator-facing reading surface.

The main goal is not to replace the engine. The goal is to make its outputs inspectable in a way that preserves:

- circuit structure
- current transport state
- internal stockpile structure
- historical summary evolution

## Why The Product Is Needed

Operational review often requires moving between multiple questions that are hard to answer from raw files alone:

- How is the modeled area connected from stage to stage?
- What is currently moving through transport objects?
- What does the inside of one pile look like right now?
- How does summarized content change through time?
- How does one pile organize downstream discharge structure?

Those questions are related, but they are not the same question. The product is therefore organized into separate routed workspaces instead of one overloaded screen.

## Primary Operator Questions

| Route | Primary Question |
|---|---|
| `Circuit` | How is the modeled circuit organized structurally? |
| `Live State` | What is moving through tracked transport objects right now? |
| `Stockpiles` | What does the current inside of one pile look like? |
| `Profiler` | How do summarized snapshots change through time? |
| `Simulator` | How does one selected pile organize downstream discharge routes? |

## Reading Philosophy

The product uses a progressive reading flow:

1. Start with structure in `Circuit`
2. Move to current transport state in `Live State`
3. Inspect dense pile internals in `Stockpiles`
4. Review historical summarized change in `Profiler`
5. Use `Simulator` when one pile becomes the center of the discharge-reading problem

## Boundaries

The product intentionally avoids exposing upstream internal modeling details. It is documented and presented as a visualizer over app-ready outputs, not as a direct window into upstream engine internals.
