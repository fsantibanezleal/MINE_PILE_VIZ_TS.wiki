# 3D Stockpile Voxel Rendering And Color Visibility

## Related Delivery Records

- Issue: [#86](https://github.com/fsantibanezleal/MINE_PILE_VIZ_TS/issues/86)
- Pull requests:
  - [#122](https://github.com/fsantibanezleal/MINE_PILE_VIZ_TS/pull/122)
  - [#123](https://github.com/fsantibanezleal/MINE_PILE_VIZ_TS/pull/123)
  - [#124](https://github.com/fsantibanezleal/MINE_PILE_VIZ_TS/pull/124)

## Why This Topic Mattered

The `3D` stockpile view is one of the most visible parts of the product. When the voxels are black, or disappear entirely, the route stops answering its main operator question.

Because the issue looked at first like a color-mapping problem, then a shading problem, then a camera problem, the debugging path itself became important project knowledge.

## Symptom Timeline

### Symptom A

- voxels were present but rendered black or nearly black
- changing the selected property did not produce reliable visible differences

### Symptom B

- after one mitigation pass, the black appearance was reduced
- the voxels then stopped being visible in practice, even after zooming or changing the camera

This second symptom was critical because it proved the problem was deeper than view framing.

## Evidence Gallery

### Before The Fix

Black or unusable voxel rendering:

![3D stockpile before fix](assets/issues/2026-04/stockpile-3d-before-black.png)

### Intermediate State

Evidence gathered while the rendering path still needed work:

![3D stockpile with partial color and histogram work](assets/issues/2026-04/stockpile-3d-after-color-and-histogram.png)

### Final State

Categorical property rendering:

![3D stockpile categorical color result](assets/issues/2026-04/stockpile-3d-after-merged-qcat.png)

Numeric property rendering:

![3D stockpile numeric color result](assets/issues/2026-04/stockpile-3d-after-merged-qnumfe.png)

## Investigation Path

### Initial Reading

The first working hypothesis was that the selected quality was being mapped into an invalid or too narrow numeric color domain.

That was reasonable because the user reported persistent black rendering and the `3D` color pipeline depended on dynamic domains and configured ranges.

### Second Hypothesis

The next hypothesis was that colors were technically present, but lighting and shading were collapsing them visually.

That led to a pass on material behavior and evidence capture, which improved understanding but did not fully solve the problem.

### Clarifying Observation

The user then confirmed an important point: the problem was not camera framing. Even when zooming in and moving the scene, the voxels were still not truly visible.

That observation eliminated one of the easiest misleading explanations.

### Final Technical Diagnosis

The fragile part of the rendering path was the per-instance colored voxel pipeline itself.

The view depended on instance-level color behavior that was not stable enough for the actual stockpile cases being rendered. The symptoms changed between "black voxels" and "no visible voxels", but both originated in the same weak rendering path.

## Root Cause

The root cause was not only the numeric color domain.

The deeper problem was the chosen rendering strategy for `3D` visible voxels:

- it relied on a brittle instance-color path
- visibility and color interpretation could both fail in ways that looked like unrelated symptoms
- changes in shading or camera did not fix the underlying instability

## Final Solution

The final fix replaced the fragile instance-color route with a merged visible-voxel mesh:

- visible cells are gathered explicitly
- one combined `BufferGeometry` is built for the visible voxel surfaces
- per-vertex color attributes are written directly
- the mesh uses a vertex-colored material with predictable behavior
- hover mapping is preserved by tracking triangle-to-cell ownership

This changed the problem from "try to make the instance-color path behave" to "build the visible colored geometry directly and deterministically".

## Why The Final Solution Was Better

The final solution was more trustworthy because it aligned with what the route actually needed:

- stable visibility
- deterministic color application
- support for both numeric and categorical properties
- preserved interaction behavior

It also made the debug surface more interpretable. If colors or visibility fail again, the geometry and color attributes can now be reasoned about directly.

## Validation

### Visual Proof

- before and after screenshots were attached to the issue
- the same evidence was copied into this wiki topic for long-term traceability

### Automated Validation

- targeted component coverage was updated for `pile-3d-canvas`
- repository validation passed after the final fix:
  - `pnpm test`
  - `pnpm lint`
  - `pnpm build`

## Follow-Up Discipline

This topic established an important practice for the repository:

- when a problem is visual, attach evidence in the GitHub issue or PR
- when the reasoning path is non-trivial, preserve it in a wiki topic page
- keep the validation trail close to the explanation
