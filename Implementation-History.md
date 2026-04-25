# Implementation History

## Purpose

This section tracks the main implementation direction of the product in a form that is easier to scan than the raw commit graph.

It complements, but does not replace, the repository changelog.

## History Structure

The implementation history is organized with three complementary views:

- chronological pages grouped by time
- thematic summaries grouped by product area
- problem-topic pages that preserve evidence, reasoning, and validation for relevant debugging paths

## Current History Pages

- [Implementation History 2026-04](Implementation-History-2026-04)
- [Implementation History By Area](Implementation-History-By-Area)
- [Issue Topics](Issue-Topics)

## Main Themes Tracked Here

- release baselines and version shifts
- route differentiation
- circuit layout maturity
- pile rendering evolution
- profiler and simulator semantics
- runtime contract hardening
- stack and rendering-tool evolution
- validation, evidence, and debugging discipline
- documentation and operational structure

## Repository Areas That Matter In History

The same milestone can span several repository areas:

- `app/` for route framing and route-entry semantics
- `components/` for reusable UI and workspace behavior
- `lib/` for shared domain and rendering logic
- `lib/server/` for runtime contract loading and validation
- `tests/` for regression protection
- `docs/` and wiki pages for product-facing explanation

## Relationship To Issue Topics

Use the issue-topic section when you want one concrete problem captured end to end:

- symptom
- evidence
- reasoning path
- intermediate failed hypotheses
- final solution
- proof and regression coverage

That section is especially useful for debugging-heavy topics where the value is not only the final code change, but also the investigation path that made the solution reliable.

## Relationship To The Changelog

Use this history section when you want grouped implementation narrative.

Use the repository `CHANGELOG.md` when you want release-by-release tracked slices.

Use [Version Alignment](Version-Alignment) when you want to confirm quickly whether the wiki is still synchronized with the current tracked app version.
