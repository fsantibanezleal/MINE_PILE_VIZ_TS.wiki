# Functional Views

## Overview

The application is intentionally split into routes that should feel necessary and non-redundant.

There is also one auxiliary maintenance route, `/diagnostics`, but it is not treated as another operator workspace. It exists to expose runtime and cache status inside the app without polluting the main reading flow.

## Route Comparison

| Route | Main Reading Mode | Time Basis | Resolution Bias | Best Used For |
|---|---|---|---|---|
| `Circuit` | structural | static graph context | staged topology | understanding how the modeled area is organized |
| `Live State` | current dense runtime | latest snapshot | belt and pile detail | seeing what is currently inside tracked belts and piles, including simultaneous direct feeder outputs under multi-output piles |
| `Profiler` | historical summary | selected timestamp | summarized history | comparing reduced snapshots through time |
| `Simulator` | pile-centered simulated discharge reading | latest real pile state + generated future sim steps | one pile plus simultaneous feeder columns | following one pile through future discharge while keeping every configured feeder visible together |

## Reading Flow Diagram

![Suggested route reading flow](assets/diagrams/route-reading-flow.svg)

This is not a hard workflow lock. It is a recommended reading sequence:

1. understand the circuit structure
2. inspect dense current state
3. inspect historical change
4. inspect one pile-centered discharge scenario

That ordering matters because it reduces the chance of reading the simulator or profiler as if they were just alternative ways to see the same thing.

## Circuit

### Purpose

Structural reading of the modeled area.

### Unique Evidence

- stage progression
- object relationships
- illustrative `2D` and `3D` circuit views
- abstract diagram view
- configured pile feed/discharge anchor context
- oblique startup view for the full-circuit `3D` illustration so stage depth and object height are legible immediately
- compact visual reading notes inside the inspector so stage frames, object forms, and anchor marks do not stay implicit

### Primary Controls

- illustration mode selection
- object selection
- structural inspector panels

### Use It When

- you need to understand flow structure before looking at content
- you need to see how one object sits inside the broader sequence

### Do Not Use It As

- the main current-state material-content view
- the main historical playback view

## Live State

### Purpose

Dense current-state reading of belt and pile content.

### Unique Evidence

- current belt block strips
- current dense pile views for `1D`, `2D`, and `3D`
- mass-weighted histograms for the selected quality
- current object summaries
- one direct feeder evidence card per configured output under multi-output pile readings
- complementary `Top Surface` mode for `3D` piles
- persistent per-workspace vertical compression and `3D` point-of-view state
- workspace-level reading notes that explain what color, shape, and histogram evidence mean for the current dense object
- route-specific HTML report export for the active dense belt or live pile selection

### Primary Controls

- selected subview
- selected object
- selected quality
- current-belt or current-pile focus

### Use It When

- you want to know what is on belts now
- you want to inspect the latest dense internal content of one pile without leaving the live route
- you need current transport detail rather than historical summary

### Do Not Use It As

- the main historical route

## Profiler

### Purpose

Historical summarized reading through time.

### Unique Evidence

- historical timestamps
- reduced summary rows, bands, or cells
- object-level summarized history
- selected-quality series through time
- workspace-level reading notes that separate summarized snapshot evidence from dense live-state reading
- route-specific HTML report export for the selected snapshot plus tracked-quality history

### Primary Controls

- timestamp selection
- selected profiled object
- selected quality

### Use It When

- you need time navigation
- you need summary-level change rather than the latest dense state

### Do Not Use It As

- the densest current-state route
- a substitute for current live belt detail

## Simulator

### Purpose

Pile-centered discharge reading.

### Unique Evidence

- one pile or virtual pile kept at the center
- generated future steps loaded from the `sims` folder of the reporting cache
- simultaneous direct feeder evidence cards for every configured output of the selected pile
- read-only discharge-rate context already defined by the generated scenario
- central object simulation playback without per-feeder tab switching
- workspace-level reading notes that separate the simulated pile state from the simulated feeder outputs
- one exportable HTML report for the active simulated pile state and all simultaneous feeder outputs
- the same left-panel `3D` control grammar used by the other pile-focused routes, including vertical compression

### Primary Controls

- selected central pile
- selected quality
- play / pause / reset
- selected simulation step
- export HTML report

### Use It When

- the main question is what material would leave each feeder if the generated discharge scenario continues
- you want to compare the simulated pile state against all feeder columns at the same time

### Do Not Use It As

- the broadest structural route
- the pure current-belt inspection route
- a place to edit discharge rates interactively, because those rates already belong to the generated scenario inputs

## Cross-Route Principle

Routes can share building blocks, but they should not answer the same question. Shared components are acceptable only when the surrounding evidence and decision intent remain route-specific.

## Why Route Separation Matters

The route split is part of the product model, not only part of the URL structure.

If route purposes collapse, several failures follow:

- the operator sees the same summary repeated in different places
- dense current state and historical summary become hard to distinguish
- the simulator becomes a second stockpile viewer instead of a reclaim-route reader
- circuit reading loses its value as a structural-first page

## Shared Components Across Views

Shared panels are acceptable when they preserve consistent meaning:

- route-basis framing
- reading-notes / evidence-note framing
- profiled quality summaries
- mass-weighted distributions
- cell focus detail
- quality label formatting
- workspace-jump links

The presence of shared components does not justify duplicated route purpose.

## Diagnostics

### Purpose

Runtime and dataset-status inspection.

### Unique Evidence

- active dataset label
- repo version versus cache version
- cache root
- capability flags
- loader-based runtime contract health from the same server path used by cache checks

### Use It When

- you need to confirm which cache is currently loaded
- you need to inspect whether the current runtime contract is healthy without leaving the app

### Do Not Use It As

- a primary operator route
- a replacement for terminal-side validation when a deeper rebuild or recovery workflow is required

## Legacy Alias

`/stockpiles` is still present only as a compatibility redirect into `/live?view=piles`. It should not be treated as a fifth active workspace when evaluating route purpose or operator flow.
