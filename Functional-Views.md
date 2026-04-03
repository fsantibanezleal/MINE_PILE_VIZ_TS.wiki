# Functional Views

## Overview

The application is intentionally split into routes that should feel necessary and non-redundant.

## Route Comparison

| Route | Main Reading Mode | Time Basis | Resolution Bias | Best Used For |
|---|---|---|---|---|
| `Circuit` | structural | static graph context | staged topology | understanding how the modeled area is organized |
| `Live State` | current dense runtime | latest snapshot | transport detail | seeing what is currently on tracked belts |
| `Stockpiles` | current dense runtime | latest snapshot | internal pile detail | inspecting the inside of one current pile |
| `Profiler` | historical summary | selected timestamp | summarized history | comparing reduced snapshots through time |
| `Simulator` | pile-centered mixed reading | central historical or current + current route context | discharge-route organization | following one pile into downstream reclaim structure |

## Circuit

### Purpose

Structural reading of the modeled area.

### Unique Evidence

- stage progression
- object relationships
- illustrative `2D` and `3D` circuit views
- abstract diagram view
- configured pile feed/discharge anchor context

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

Dense current-state reading of transport content.

### Unique Evidence

- current belt block strips
- mass-weighted histograms for the selected property
- current object summaries

### Primary Controls

- selected object
- selected property
- current-belt focus

### Use It When

- you want to know what is on belts now
- you need current transport detail rather than historical summary

### Do Not Use It As

- the main internal pile inspection route
- the main historical route

## Stockpiles

### Purpose

Dense current-state reading of one accumulation object.

### Unique Evidence

- `1D`, `2D`, and `3D` pile representations
- property-driven coloring
- current internal occupied structure
- near-pile feed and discharge anchor overlays

### Primary Controls

- selected pile
- selected property
- dimensional view mode
- `3D` render mode for voxel scenes

### Use It When

- you need to inspect the internal distribution of one current pile
- you want to compare the same object under different selected properties

### Do Not Use It As

- the main route for dense belt content
- the main route for historical playback

## Profiler

### Purpose

Historical summarized reading through time.

### Unique Evidence

- historical timestamps
- reduced summary rows, bands, or cells
- object-level and circuit-level summarized history

### Primary Controls

- timestamp selection
- circuit mode versus detail mode
- selected profiled object
- selected property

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
- configured discharge-route organization
- downstream route context grouped by active output
- central object history where available

### Primary Controls

- selected central pile
- selected discharge output
- selected property
- selected historical snapshot when available for the central object

### Use It When

- the main question is about one pile and its reclaim structure
- you want downstream route context from a pile-centric point of view

### Do Not Use It As

- the broadest structural route
- the pure current-belt inspection route

## Cross-Route Principle

Routes can share building blocks, but they should not answer the same question. Shared components are acceptable only when the surrounding evidence and decision intent remain route-specific.

## Shared Components Across Views

Shared panels are acceptable when they preserve consistent meaning:

- route-basis framing
- profiled property summaries
- mass-weighted distributions
- cell focus detail
- quality label formatting

The presence of shared components does not justify duplicated route purpose.
