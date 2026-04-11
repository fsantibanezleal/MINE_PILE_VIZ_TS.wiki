# Rendering Stack And Licensing

## Purpose

This page groups the main rendering technologies used by the product and explains:

- the license of each technology
- where it is used in the application
- why it was chosen

## Licensing Baseline

The current evaluation assumes that `MIT`-licensed libraries are acceptable for the product baseline without requiring enterprise editions.

## Diagram Rendering

- `@xyflow/react` + `dagre`
  - license: `MIT` + `MIT`
  - used for: abstract circuit diagram rendering and automatic left-to-right graph layout
  - why: this combination is a strong fit for node-edge interaction, selection, zoom, panning, and flow-oriented graph arrangement

## Custom `2D` Illustration Rendering

- `React` + `SVG` + `CSS`
  - license: `MIT` for React; `SVG` and `CSS` are web standards
  - used for: custom `2D` circuit illustration and simple dense symbolic surfaces
  - why: `SVG` gives direct control over custom symbolic drawing such as belts, pile shapes, anchors, feed markers, and discharge markers

## `3D` Scene Rendering

- `@react-three/fiber` + `three` + `@react-three/drei`
  - license: `MIT` + `MIT` + `MIT`
  - used for: circuit `3D` illustration and pile `3D` views
  - why: this stack provides a real `3D` scene with camera control, labels, lines, geometry, and a React-friendly programming model

## High-Density Voxel Rendering

- `three` using `instancedMesh`
  - license: `MIT`
  - used for: pile voxel rendering in dense `3D` scenes
  - why: `instancedMesh` scales far better than creating one mesh per voxel, which is important for large pile content

## Lightweight Dense `1D` And `2D` Rendering

- `React` + `HTML/CSS`
  - license: `MIT` for React
  - used for: column views, heatmaps, and other simple dense current-state representations
  - why: for these surfaces, a full `3D` stack would add complexity without value; HTML/CSS is lighter and easier to maintain

## Domain-Specific Rendering Logic

- project-owned logic in `lib/`
  - used for: circuit placement, color mapping, quality formatting, and distribution logic
  - why: those rules depend on product-specific semantics and therefore should stay under direct project control rather than being delegated to a generic rendering package

## Where Rendering Stops Being Purely Graphical

Several surfaces in this product are not "just rendered"; they are computed before they are rendered.

Examples:

- a numerical histogram is mass-weighted, not count-weighted
- a categorical dominant value is selected by represented mass, not by numeric average
- a `Top Surface` pile view computes one visible height per occupied `(x, y)` column before drawing the surface
- vertical compression in pile `3D` views changes rendered geometry without changing the represented pile footprint or quality values

That is why rendering decisions and semantic decisions cannot be documented independently here. The main equations and transformations are captured in [Computation And Visualization Semantics](Computation-And-Visualization-Semantics).

## Practical Conclusion

The product does not rely on one rendering technology for every surface. Instead, it uses:

- graph-native tools for diagrams
- symbolic web-native rendering for custom `2D` illustrations
- `three`-based rendering for true `3D` scenes
- lightweight HTML/CSS for simple dense surfaces

That split keeps each surface aligned with the kind of evidence it needs to communicate.
