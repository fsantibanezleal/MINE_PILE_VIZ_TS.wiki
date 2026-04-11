# Computation And Visualization Semantics

## Purpose

This page records the main computed semantics used by the product, especially where the UI is not just drawing raw values but applying one domain-specific transformation first.

The goal is to keep the reasoning stable across:

- dense live views
- profiler summary views
- simulator route summaries
- histograms and categorical distributions
- pile `3D` and `Top Surface` modes

## Core Principle

The visual layer should preserve mining meaning, not only produce a pleasant chart.

That means:

- numerical summaries are normally mass-weighted
- categorical dominant values are category selections, not numeric averages
- histograms are mass-weighted distributions, not raw-record counts
- `Top Surface` is derived from the occupied pile geometry, not from a synthetic height guess

## Mass-Weighted Numerical Mean

For a numerical quality `q`, with block or cell masses `m_i`, the default weighted mean is:

```text
q_bar = (sum over i of (m_i * q_i)) / (sum over i of m_i)
```

Interpretation:

- a block with more represented tonnage contributes more to the mean
- two blocks with the same quality do not matter equally if one represents much more mass

This is the main summary primitive behind:

- live summaries
- pile quality averages
- profiler summaries
- simulator route summaries

## Dominant Categorical Value

For a categorical quality `c`, the dominant category is not computed as a numeric mean.

Instead:

```text
c_star = argmax over category k of (sum of m_i where c_i = k)
```

Interpretation:

- the dominant category is the one that accumulates the largest represented mass
- category dictionaries map stored codes to operator-facing labels and colors

This is the main primitive behind:

- dominant categorical quality summaries
- categorical inspector panels
- categorical route summaries
- top-surface column coloring when categorical mode is aggregated by column

## Mass-Weighted Numerical Histogram

For numerical qualities, the application uses a literal histogram.

Each bin `B_k` accumulates mass, not raw record count:

```text
H_k = sum over i of (m_i * 1[q_i belongs to B_k])
```

Where:

- `m_i` is the represented mass of block or cell `i`
- `1[...]` is the indicator that the value falls inside the bin
- the x-axis is the value interval
- the y-axis is represented mass in that interval

This is why the histogram is meaningful for mineral-content reading:

- a narrow group of heavy blocks can dominate the distribution
- a large number of tiny blocks does not automatically dominate the reading

## Categorical Distribution

For categorical qualities, the equivalent surface is not a numerical histogram but a mass distribution by category:

```text
M_k = sum over i of (m_i * 1[c_i = k])
P_k = M_k / (sum over j of M_j)
```

Where:

- `M_k` is the mass assigned to category `k`
- `P_k` is the proportion of total represented mass in category `k`

This is what supports:

- pie charts
- categorical distribution panels
- dominant category summaries

## `Top Surface` Geometry

For pile `3D` `Top Surface`, the height of each column is derived from occupied pile cells:

```text
z_star(x, y) = max z such that cell(x, y, z) is occupied
```

Interpretation:

- every occupied `(x, y)` column contributes one visible top height
- empty columns do not contribute a height
- the surface is not smoothed; it is derived from the actual current occupancy

### Surface Color Modes

Two complementary color modes are supported.

#### Top Cell Quality

```text
q_surface(x, y) = q(x, y, z_star(x, y))
```

This shows the quality of the top visible material only.

#### Mass-Weighted Column Quality

```text
q_column(x, y) = (sum over z of (m(x, y, z) * q(x, y, z))) / (sum over z of m(x, y, z))
```

This shows one aggregate quality for the full vertical column.

The two views answer different questions:

- `Top cell` is closer to what the visible skin of the pile suggests
- `Mass-weighted column` is closer to the representative content of the column as a whole

## Vertical Compression In `3D`

The `3D` pile views support a vertical-compression factor `s`, with integer range `1..1000`.

Rendered vertical position becomes:

```text
z_render = z / s
```

Interpretation:

- `s = 1` means no compression
- larger `s` values flatten the pile vertically
- horizontal footprint stays unchanged

This is a visual transformation only. It does not modify:

- actual cell count
- mass
- quality values
- surface topology in index space

## Dense Versus Historical Semantics

The product uses two different evidence families:

- dense current state from `06_models`
- summarized historical state from `08_reporting`

This distinction matters mathematically:

- live dense views operate on full block or cell payloads
- profiler views operate on reduced summarized structures
- simulator views are profiler-oriented and should not silently fall back into live dense semantics unless that is explicitly declared

## Why These Equations Matter

Without these explicit semantics, the UI could drift into visually plausible but misleading behavior:

- count-weighted histograms instead of mass-weighted ones
- numeric averages applied to categories
- synthetic pile surfaces disconnected from occupied geometry
- route summaries that blend dense and summarized evidence without marking the difference

The product becomes trustworthy only if the operator can assume that the visual summary still respects represented mass and route meaning.
