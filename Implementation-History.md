# Implementation History

## Purpose

This section tracks the main implementation direction of the product in a form that is easier to scan than the raw commit graph.

It complements, but does not replace, the repository changelog.

## History Structure

The implementation history is organized with two views:

- chronological pages grouped by time
- thematic summaries grouped by product area

## Current History Pages

- [Implementation History 2026-04](Implementation-History-2026-04)

## Main Themes Tracked Here

- route differentiation
- circuit layout maturity
- pile rendering evolution
- profiler and simulator semantics
- runtime contract hardening
- documentation and operational structure

## Repository Areas That Matter In History

The same milestone can span several repository areas:

- `app/` for route framing and route-entry semantics
- `components/` for reusable UI and workspace behavior
- `lib/` for shared domain and rendering logic
- `lib/server/` for runtime contract loading and validation
- `tests/` for regression protection
- `docs/` and wiki pages for product-facing explanation

## Relationship To The Changelog

Use this history section when you want grouped implementation narrative.

Use the repository `CHANGELOG.md` when you want release-by-release tracked slices.
