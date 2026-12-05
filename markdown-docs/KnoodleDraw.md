# KnoodleDraw

Reference material for the Mathematica Documentation Center page(s) at
`Documentation/English/ReferencePages/Symbols/KnoodleDraw.nb`. Written from
the session that built this function; intended as a source of truth for a
future session filling out the full "Details and Options" / "Examples"
sections of the real reference page (currently skeletal: one option
mentioned, one example).

## What it does

`KnoodleDraw[input]` renders a knot or link diagram as a `Graphics` object,
using the Knoodle CLI tool `knoodledraw` under the hood (invoked via
`RunProcess`, not LibraryLink). Crossings are drawn in the usual over/under
style on a square grid, with rounded corners. All geometry, decoration, and
label placement follows the internal normative spec `DRAWING-SPEC.md` (repo
root); none of those placement/sizing rules are user-tunable options, and
they should *not* be restated on the user-facing reference page — `LabelStyle`
(text styling) is the one deliberate hook.

## Calling convention

```
KnoodleDraw[input]
KnoodleDraw[input, opts]
```

Returns a `Graphics` object — or, when the input yields several diagrams
(a multi-summand `PlanarDiagramComplex`, a composite/split input), a
`List` of `Graphics` rendered at one common scale (deliberately *not* a
`GraphicsGrid`/`Grid`, which would renormalize cell sizes and break that
common scale). Each `Graphics` is wrapped in `Legended[...]` if
`PlotLegends -> Automatic` is given. Returns `$Failed` (with a
`KnoodleDraw::badinput` message) if `input` isn't a recognized
representation.

## Input formats

All handled by the internal `toTSV` normalizer, which every one of the
three public functions shares:

- **KnotData specification**: `Knot[3, 1]`, `{3, 1}`, `"Trefoil"` — anything
  `KnotData` itself accepts. (A string is first checked for the SnapPy
  PD-code form below; no KnotData name can match it.) Internally resolved via
  `KnotData[spec, "SpaceCurve"]` (sampled at 160 points) and then treated as
  a 3D space curve (see below). Default-simplifies (see `"Simplify"` option).
- **A `Function`**: sampled as a space curve, `f[t]` for
  `t` in `0` to `2 Pi` at 160 points (`Most@Table[f[t], {t, 0., 2 Pi, 2 Pi/160}]`).
  Default-simplifies.
- **List of 3D points** (a single space curve): `{{x,y,z}, ...}`. Written to
  stdin as TSV. Default-simplifies (the raw projection is generally
  arbitrary/degenerate-prone).
- **List of lists of 3D points** (multi-component link, one list per
  component): `{{{x,y,z},...}, {{x,y,z},...}, ...}`. Knoodle up to 1.1 only
  read this format (blank-line-separated vertex blocks) from a *file* with a
  `.kndlxyz` extension, never stdin — so this is written to a scratch file
  and passed as `File[...]`; `runGeometry`/`runSimplifyPdc`/`runIdentify`
  all know how to draw/simplify/identify directly from a `File[...]`.
  (Knoodle 1.2 reads blank-line-separated components from stdin too, and an
  optional `#color N` line before a component sets its color; the paclet
  still uses the file route, which works on every version.)
  Default-simplifies.
- **Native Knoodle PD code, one summand**: a list of crossing rows, each row
  4, 5, 6, or 7 integers. Column counts: 4 = unsigned PD, 5 = signed PD (5th
  = handedness ±1), 6 = unsigned + 2 color columns, 7 = signed + 2 color
  columns. The last two columns (when present) are the incoming
  under-/over-arc's explicit color — this is how a link's components are
  tagged on the wire, and how `knoodlesimplify`/`knoodleidentify` preserve
  component identity through simplification/lookup when given colored
  input. Does *not* default-simplify (drawn as-is unless `"Simplify"->True`
  is given explicitly).

  **Arcs may be numbered from 0 or from 1.** Knoodle itself numbers the arcs
  of an n-crossing diagram 0..2n-1, and the tools reject any label above
  2n-1 outright (`PlanarDiagram::FromPDCode`: "There is an entry greater than
  number of arcs - 1"). KnotTheory\`, SnapPy and the printed tables number
  them 1..2n. `toTSV` (`pdIndexBase`/`pdToZeroIndexed`) accepts both: a valid
  code's labels are exactly {0..2n-1} or exactly {1..2n}, and the two sets
  differ (one contains 0, the other 2n), so the numbering is read off the
  labels, never guessed. A 1-based code is shifted down by one in its first
  four columns only — the sign and color columns are left alone. A code
  whose labels fit neither set is invalid either way and is passed through
  unchanged, so the tool's own error names the bad crossing (and the
  wrapper returns `$Failed`). Every row of one input must have the same
  number of columns: the tools reject a mix ("Inconsistent PD code format
  (expected 7 values per line, got 4)").
- **SnapPy PD-code string**: a `String` such as
  `"[(1,4,2,5),(3,6,4,1),(5,2,6,3)]"` — SnapPy's printed form, with
  parenthesized tuples; `PD_code()`'s bracketed `[[1,4,2,5],...]` works
  too, as does any whitespace or line breaks picked up copying it out of a
  session. Tuples may have 4 to 7 entries, numbered from 0 or 1 as above.
  `snappyPDStringQ` recognizes the form (one or more bracketed integer
  tuples and nothing else); `snappyPDRows` reads the digits directly —
  deliberately not `ToExpression`, so a pasted string is never evaluated —
  and the result goes down the native PD path above. Any other string is a
  KnotData name. Does not default-simplify.
- **Multiple summands**: a list where each entry is itself a summand's row
  list (as above), or `{}` for a bare unknot summand. Represents a
  connect-sum factorization or a split link — Knoodle's own wire format
  doesn't distinguish the two (see `KnoodleSimplify.md`'s `"Unite"` section
  for how that distinction actually gets made). `{{}}` (a list containing
  one empty summand) is the standalone unknot — this is the one-summand
  degenerate case of this same pattern, so no special-casing was needed to
  support it. Each summand carries its own arc labels from 0 (checked
  against `knoodlesimplify`'s serialization of a two-summand input, where
  both blocks run 0..5), so the 0-or-1 numbering above is detected and
  converted summand by summand: one summand may be 0-based and the next
  1-based. Does not default-simplify.
- **KnotTheory `PD[X[...]]`**: converted to Knoodle's native 4-column
  unsigned form, 0-indexed (`(List @@ # & /@ List @@ p) - 1`). Does not
  default-simplify.
- **KnotTheory `DTCode`/`GaussCode`**: routed through `KnotTheory`PD[...]`
  (calls `Needs["KnotTheory`"]`) and then the PD path above.
- **`PlanarDiagramComplex`** (from `KnoodleSimplify`): its `"serialized"`
  string (`PlanarDiagramComplex`'s own native `WriteToFile`/`FromInString`
  format) is passed straight through as TSV content. Does not
  default-simplify (it's already simplified) — but *can* be re-simplified
  if `"Simplify" -> True` is given explicitly, since `knoodlesimplify`'s
  shared reader (`ReadKnot`) also understands this format transparently.

## Options

| Option | Default | Meaning |
|---|---|---|
| `"Simplify"` | `Automatic` | Whether to run `knoodlesimplify` before drawing. `Automatic` resolves per input type (see above): geometry/KnotData inputs default to `True` (the raw projection is arbitrary), explicit PD-code inputs default to `False` (draw *this* diagram as given). |
| `"LayoutOptions"` | `{}` | Forwards arbitrary layout-tuning flags to `knoodledraw`. `"name" -> n` or `"name" -> "s"` become `--name=...`; `"name" -> True`/`False` become `--name`/`--no-name`. E.g. `"LayoutOptions" -> {"randomize-bends" -> 3}` or `{"compaction" -> "topo-order", "redistribute-bends" -> False}`. See `knoodledraw --help` for the full flag list. |
| `"Checkerboard"` | `False` | Shades the diagram's two-colorable faces (theme-aware wash colors: `Accent1` for `Color->+1` faces, a faint foreground wash for `Color->-1`). |
| `"Labels"` | `{}` | A subset of `{"Crossings", "Arcs", "Faces"}` (a single string is also accepted, not just a list). Annotates the diagram with 0-based element ids. Placement follows DRAWING-SPEC.md §5–7 and is not user-tunable: crossing and face labels sit in reserved 2×1-subgrid-unit regions of a host grid cell (crossing labels left-justified at the region's crossing-side edge, face labels centered); arc labels are *inline* — the strand is cut for one subgrid unit at the midpoint of every drawing edge the arc traverses and the label sits in the gap, upright on horizontal edges, rotated to read along the arc's orientation on vertical edges. An arc spanning k edges shows its label k times; this density is intentional (labels are a debugging view of the PD code, not a presentation default). |
| `LabelStyle` | `{}` | The one user-facing styling hook (DRAWING-SPEC.md §8.4–8.5): styles label *text* only — font family, weight, slant, color, etc. — never placement. The default pins `FontFamily -> "Source Sans Pro"` (bundled in every Wolfram installation's `SystemFiles/Fonts`, so guaranteed present, and measurable by the kernel at drawing time). User directives merge *after* the default, so `LabelStyle -> Bold` bolds the pinned font while `LabelStyle -> {FontFamily -> ...}` swaps it. Text is sized by a global largest-fit rule — the largest size at which every label fits its reserved box, measured (rendered extent, not character count) under the fully resolved style across *all* drawings of the call — so all labels of an output share one size. A numeric `FontSize` inside `LabelStyle` is honored only when no explicit `ImageSize` is given, in which case it *sets the drawing scale* (every drawing's `ImageSize` is derived from it); with an explicit `ImageSize`, `ImageSize` wins and the largest-fit rule applies. **Reference-page caveat worth one sentence**: if a user names a `FontFamily` that is not installed, the front end silently falls back to another font and the measured fit may mismatch the rendering. |
| `"ExteriorFace"` | `Automatic` | Which face OrthoDraw lays out as the unbounded exterior region — a non-negative integer, 0-based. `Automatic` is OrthoDraw's own default (the face with the largest number of edges). Applies uniformly to every summand of a multi-summand diagram. |
| `PlotLegends` | `None` | `Automatic` adds a `LineLegend` matching each link component's color to its (global, 0-based) component number — numbered consistently with how colors are assigned across summands (see below), not per-summand. |
| `"Projection"` | `Automatic` | Knoodle 1.2's `--projection`: how 3D input becomes a diagram. `"Z"`, `"X"`, `"Y"` project straight down that axis, **exactly** (integer coordinates as given, floating-point ones after scaling onto Knoodle's integer grid; vertical edges and other degeneracies are resolved by symbolic perturbation, never by moving the curve — `x` and `y` permute the axes cyclically, so nothing is mirrored). `"Random"` projects after a **uniformly random rotation** of the whole link (an exact integer-quaternion rotation for integer coordinates). Case is ignored. `Automatic` defers to `"RandomizeProjection"`: `"Random"` when it is `True` (the default), `"Z"` when `False`. Anything else is `KnoodleDraw::badproj` and `$Failed`. Goes to whichever tool reads the 3D geometry — `knoodlesimplify` when simplifying first, `knoodledraw` otherwise — for both the single-curve (stdin) and multi-component (`.kndlxyz` file) paths. No-op for PD-code/`PlanarDiagramComplex` input: a PD code is already a diagram, and the tools never embed and re-view it. To view a diagram's own embedding from the side, embed it first (`"DrawingDimension" -> 3`, take the `Tube` points) and draw *those* with `"Projection" -> "X"` — see "Side views" below. |
| `"RandomizeProjection"` | `True` | The older form of `"Projection"`, kept so existing code keeps its meaning: `True` = `"Random"`, `False` = `"Z"`. Only consulted when `"Projection"` is `Automatic`. Since Knoodle 1.2 the random projection is a uniformly random rotation for every input shape; up to 1.1 3-column input got a random *shear* (an oblique view at most ~35° off the z axis) and only `.kndlxyz` input a rotation. |
| `"ExactInput"` | `False` | `True` passes `--exact-input`: refuse 3D input that cannot be projected exactly — floating-point coordinates that do not land exactly on Knoodle's integer grid (dyadic values like 0.25 do, 0.01 does not), that sit too far from the origin for their spread, or that `"Random"` would have to rotate. Integer coordinates always pass, under any projection. A refusal is the tool's error, surfaced as `KnoodleDraw::knoodletool` quoting it (e.g. "rounding the coordinates onto Knoodle's integer grid (scale 2^57) would move a vertex by up to 0.5 grid units") and `$Failed`. KnotData's curves are floating point, so they are refused. |
| `RandomSeeding` | `Automatic` | The built-in WL option, mapped to `--seed`. `Automatic`: each tool draws its own seed (the CLI default). `Inherited`: one seed drawn from Wolfram's generator (`RandomInteger[2^64 - 1]`), so `SeedRandom` governs it. An integer `n`: `--seed=Mod[n, 2^64]`. A string: its SHA-256 hash mod 2^64. Anything else is `KnoodleDraw::badseed`. One seed is drawn per call and given to **every** tool the call runs (simplify, then draw). The seed pins the random projection and Reapr's own random choices — but **not** the bend randomization of the OrthoDraw layout inside Reapr, which seeds itself from `std::random_device` (out of reach without a `src/` change). So: an unsimplified random projection (`"Simplify" -> False`) repeats exactly; the full pipeline and the embedding do not. Seeds repeat only on the same build of the tools. |
| `"EmbeddingGridSize"` | `Automatic` | `"DrawingDimension" -> 3` only. The embedding's grid spacing: `n` (all three axes) or `{nx, ny, nz}`, each a positive integer or `Automatic`. `nx`, `ny` are `knoodledraw --x-grid-size`/`--y-grid-size`, which under `--embedding` size the OrthoDraw layout *inside Reapr* (default 20; vertices fall on multiples of half the pitch, so even values give integer x and y). `nz` is `--z-grid-size`: consecutive levels `nz` apart (z = `nz`·level, an integer). `Automatic` z keeps Reapr's own spacing: levels stretched until the z extent is `reapr-scaling` (1.0) times the smaller horizontal extent, so z is often not a whole number. `nz` together with `"LayoutOptions" -> {"reapr-scaling" -> s}` is refused by the tool (both set the z spacing). Malformed values are `KnoodleDraw::badgrid`. The 2D drawing ignores this option: the renderer is built around its own fixed grid (`$gridSize` = 4, DRAWING-SPEC.md). |
| `"ReaprEnergy"` | `Automatic` | `"DrawingDimension" -> 3` only: `--reapr-energy`, the energy Reapr's layout minimizes. `Automatic` = the tool's default (TV), else `"TV"`, `"Height"` or `"TV_MCF"` (case ignored), validated exactly as `KnoodleSimplify`'s option — see "Energies" below for why the others are refused. |
| `ImageSize` | `340` | Applies to the **widest** drawing of the output (in coordinate units, padding included); on multi-summand output every other drawing gets a proportionally smaller `ImageSize` so all drawings share one points-per-subgrid-unit scale (DRAWING-SPEC.md §9). Overrides any `FontSize` in `LabelStyle` when both are given explicitly. |
| `"Orientation"` | `False` | `True` puts a solid arrowhead in **every** traversed arrowhead subgrid square — two per drawing edge, superimposed on the continuous strand, centered in its square, pointing along the arc's orientation, at most 1×1 subgrid unit so it survives any rescaling (DRAWING-SPEC.md §4; the head is a coordinate-space `Polygon`, not an `Arrowheads[]` spec, precisely so its size tracks the grid rather than the image). The density — a straight run of n cells shows 2n heads — is intentional; like arc labels, this is a debugging view. The former `True`/`All` distinction (one head per component vs. per arc) collapsed to a boolean; `All` is still accepted as a synonym for `True`. Arc polylines are emitted by `knoodledraw` in orientation order (verified: heads circulate consistently). Unknot-marker summands (`<\|"Unknot"->True\|>`) carry no arc data and draw without arrowheads. |
| `"Thickness"` | `Automatic` | Strand stroke width. `Automatic` draws strands u/3 (one third of a subgrid unit) wide at the common scale, additionally capped at `AbsoluteThickness[7]` — the u/3 proportional bound is mandatory (DRAWING-SPEC.md §3.1: strokes must never reach a cell's interior or swallow the crossing gaps at any scale), the 7 pt cap keeps small diagrams at their familiar weight. An explicit number is `AbsoluteThickness[n]` in printer's points, clamped to the same u/3 bound. Any other value is passed through as a raw `Graphics` directive, unclamped (escape hatch, at the user's own risk). Under `"DrawingDimension" -> 3` it means something different — a `Tube` radius in the embedding's own coordinate units; see below. |
| `"DrawingDimension"` | `2` | `2` draws the planar diagram; `3` returns a `Graphics3D` of a **3D embedding** of the same link — one `Tube` per physical link component. Any other value is a `KnoodleDraw::baddim` error. See "3D embedding output" below. |

## Rendering details worth knowing

- **Grid**: one square = `$gridSize` (4) coordinate units. Square (not
  rectangular) unlike the ASCII-art tools' character-cell grid.
- **Component coloring** (resolved 2026-07-04; the earlier "two numbering
  schemes" tension is gone): strands are colored by the **raw wire color**
  each arc carries — `knoodledraw --format=wl` exports it as `"Color"` on
  every arc and on colored `<|"Unknot"->True|>` markers since Knoodle
  `3fe15b0` (our handoff `knoodledraw-wl-arc-colors`). Wire colors are the
  physical link components and are stable across every summand of one call,
  so all summands share ONE `ColorData[97]` palette keyed by the distinct
  color classes: the connect-sum factors of a knot all draw in a single
  color, and a split link's components keep their colors across factors
  (same color = same component — the drawn semantics of `KnoodleSimplify`'s
  split shape). Colorless unknot markers (bare `s` summands) get fresh
  palette slots after the wire classes. `PlotLegends -> Automatic` labels
  swatches with the wire color values themselves. Fallback: when `"Color"`
  is absent (binaries older than `3fe15b0`), each summand claims its own
  run of palette colors keyed by the per-summand `"Component"` index plus a
  running offset — the old behavior, in which a composite knot's factors
  wrongly got different colors (the bug that prompted the fix). Note
  `"Color"->0` also covers *uncolored* input (the tool defaults it), which
  is exactly right: a knot is one component.
- **The subgrid**: the internal unit of account is the subgrid unit
  u = 1 coordinate unit = 1/4 of the grid pitch (DRAWING-SPEC.md §1–2). Every
  decoration lives in its own reserved 1×1 subgrid square (arrowheads, arc
  labels, crossing gaps) or 2×1 region (crossing/face labels), which is why
  nothing ever collides at any scale. Bends are quarter-circles of radius
  exactly u/2 (forced by tangency + containment in the corner square — the
  reason the former `"CornerRadius"` option was removed); caps are flat
  (`CapForm["Butt"]`), which makes crossing gaps and inline label gaps read
  as deliberate cuts.
- **Under-strand gaps**: the spec wants the under-strand cut exactly u/2
  either side of the crossing (total gap 1u), but `knoodledraw`'s
  `--gap-size` is integer-only (inset 1 unit per side as emitted); the WL
  side identifies under-strand endpoints (arc endpoints at Manhattan distance
  exactly 1 from a crossing) and extends them halfway back in.
- **Multi-summand output**: one `Graphics` per summand, returned as a
  `List`, all at one common points-per-subgrid-unit scale (widest drawing
  gets the requested `ImageSize`, the others proportionally less). The old
  side-by-side single-`Graphics` layout is gone.
- **Face label placement**: a discretized "pole of inaccessibility"
  algorithm, not a plain polygon centroid (which can land outside a
  non-convex face entirely — face polygons from real diagrams are often
  extremely non-convex). Candidates are restricted to grid-square centers
  strictly inside the face polygon (`RegionMember`); the winner maximizes
  distance to the face boundary (`RegionDistance`), ties broken
  lexicographically (rightmost then topmost), and the label snaps to the
  host cell's reserved (2,2)–(3,2) subgrid region — u/2 right of the cell
  center. The exterior face (unbounded) is handled separately: candidates
  are the ring of grid cells framing the diagram's bounding rectangle that
  belong to no interior face; if that set is empty (the diagram fills its
  box edge-to-edge), the rectangle grows one column to the right, all of
  whose cells are exterior — one extension always suffices, and the plot
  range stretches to keep such a label unclipped.
- Uses `RegionDistance`/`RegionMember`/`RegionUnion`/`RegionBoundary`
  throughout rather than hand-rolled point/polygon geometry — an explicit
  style preference from the person who built this ("write short, idiomatic
  WL code... it is usually a matter of correctly leveraging existing
  functions and their options, not re-implementing things ourselves").
- **Graphics directive scoping gotcha** (real bug hit and fixed): a
  directive *list* like `{Opacity[...], color}` must be spliced via
  `Sequence @@ {...}` into the surrounding primitive list — nesting it as
  `{{Opacity[...], color}, Polygon[...]}` silently drops the styling
  (renders solid black/default), since Graphics directive scoping doesn't
  propagate out of a nested sub-list.
- **Label font is pinned, not inherited** (reversed 2026-07-04, per
  DRAWING-SPEC.md §8.4): the earlier design inherited the notebook
  stylesheet's font, but the largest-fit sizing invariant cannot survive a
  font the kernel can't observe at drawing time, so labels now default to
  `FontFamily -> "Source Sans Pro"` with user `LabelStyle` directives merged
  on top. Label extents are measured by `Rasterize[..., "BoundingBox"]`
  under the fully resolved style (once per distinct label text, linear in
  `FontSize`), with a headless fallback estimate if no front end is
  reachable, and sized to a 0.96 safety fraction of each reserved box.
  Color/opacity still use the theme system (`ThemeColor`) rather than fixed
  grays, so labels and checkerboard shading track light/dark mode and custom
  notebook themes automatically.

## 3D embedding output (`"DrawingDimension" -> 3`)

Added 2026-08-03, from the upstream handoff
`~/Knoodle/handoff/paclet-3d-embedding-output/ROUND-1.md` (Knoodle branch
`knoodledraw-reapr-embedding-output`, commit `9020e02c` — **not yet on
Knoodle `main`**; the paclet gates on it at runtime, see "Gating" below).

`KnoodleDraw[input, "DrawingDimension" -> 3]` returns a `Graphics3D` instead of a
`Graphics`: Reapr's 3D embedding of the diagram, one closed `Tube` per
physical link component, colored from the same wire-color palette the 2D
drawing uses. It is the same `knoodledraw` invocation as always, with
`--embedding` replacing the grid flags (which are 2D-only).

### The guarantee

**The emitted curves have precisely the link type of the input diagram** —
that is the whole design goal of the upstream feature, and it is not free.
`knoodlesimplify` hands over a list of *summands*, and that list does not say
whether two summands were once **one** closed curve (a connect sum, cut
apart) or **two** (a split link). Arc colors are the only record, so
`--embedding` uses them: same-colored summands are rejoined by arc surgery
(`PDC::ConnectedSum()`), disjoint-colored ones are left separate and
translated apart in space.

Verified locally (2026-08-03, all round-tripped through the paclet itself):

- two trefoil summands both color 0 → **one** closed curve;
  colors 0 and 1 → **two** curves with disjoint bounding boxes and lk = 0;
- two linked circles → 2 curves, |lk| = 1 (Gauss integral on the emitted
  points);
- feeding the emitted points *back* into `KnoodleIdentify` returns the input's
  own knot — 3_1, 8_2, and 3_1 # 3_1 (multiplicity 2) — with matching
  chirality coset, across repeated randomized runs.

### The wire schema

`--embedding --format=wl` emits one association per input knot, one per line,
so `runGeometry`'s existing `ToExpression /@ Select[..., StringStartsQ["<|"]]`
line splitter reads it unchanged:

```wl
<|"Components" -> {
    <|"Color" -> 0, "Closed" -> True, "Points" -> {{x,y,z}, ...}|>, ... }|>
```

- **`"Color"` is the wire color**, the same `ArcColors()` identity the 2D
  emitter puts on every arc — so a component draws in the same palette color
  in both views. `embeddingColorIndex` keys the shared `ColorData[97]` palette
  by it exactly as `wireColorIndex` does for the 2D path.
- **`"Closed" -> True` means the polyline closes implicitly**: the last point
  is *not* a repeat of the first. `embeddingCurve` appends it.
- **Split pieces are already translated apart** — that relative placement is
  what keeps unlinked components unlinked, so nothing here re-lays-out or
  per-component-rescales the result.
- **`<|"Components" -> {}|>`** is the embedding's analogue of "produced no
  geometry" (emitted per knot so the stream stays line-aligned); the paclet
  answers it with `KnoodleDraw::failed`, same as the 2D path.
- **Unknot components do appear**: a 0-crossing unknot has no diagram to lay
  out, so the tool converts each to a 1-crossing kink first. `KnoodleDraw[{{}},
  "DrawingDimension" -> 3]` gives a real closed curve, not an empty picture.

### The grid (Knoodle 1.2)

Up to Knoodle 1.1, `--embedding` rotated its output randomly: Reapr takes x and
y straight off the OrthoDraw grid, so the over/under jump at each crossing is
an exactly vertical edge, which the floating-point projector could not read
back. Knoodle 1.2's exact projector resolves such degeneracies by symbolic
perturbation, so **the embedding is now emitted exactly as Reapr builds it,
never rotated** (Knoodle `19e9138e`):

- every edge is parallel to an axis;
- x and y lie on the grid of the OrthoDraw layout inside Reapr — pitch 20 by
  default, vertices on multiples of *half* the pitch (measured: the shortest
  edge of a default embedding is 10 or 20);
- z lies on Reapr's integer levels, by default stretched so the z extent is
  `reapr-scaling` (1.0) times the smaller of the x and y extents, so z is
  often not a whole number.

`"EmbeddingGridSize"` sets all three spacings (`--x-grid-size`,
`--y-grid-size`, `--z-grid-size`; see the options table). With an even size,
e.g. `"EmbeddingGridSize" -> 2`, every coordinate is an integer: a lattice
knot, which the 3D input options can then project exactly from any side.
Measured 2026-11-11 (paclet-built 1.2.0 tools, trefoil):

| flags | z levels | bounding box (x, y, z) |
|---|---|---|
| (default) | −40, 0, 40 | 80, 80, 80 |
| `--z-grid-size=20` | −20, 0, 20 | 80, 80, 40 |
| `--reapr-scaling=0.5` | −20, 0, 20 | 80, 80, 40 |
| `--x-grid-size=10 --y-grid-size=10` | −20, 0, 20 | 50, 40, 40 |

(Single runs; the layout is random, so extents vary from run to run.)

### Side views

The embedding's z-projection is (up to the layout) the diagram Reapr laid
out; its x- and y-projections are different diagrams of the same link. The
CLI pipes `knoodledraw --embedding | knoodledraw --projection=x`; the WL
equivalent takes the points out of the `Graphics3D`:

```wl
g = KnoodleDraw[Knot[5, 2], "DrawingDimension" -> 3, "EmbeddingGridSize" -> 2];
lattice = Cases[g, Tube[p_, _] :> Most[p], Infinity][[1]];
KnoodleDraw[lattice, "Projection" -> #, "Simplify" -> False, "ExactInput" -> True] & /@ {"X", "Y", "Z"}
```

Measured on five such lattices of 5_2: x/y/z views of 7–13 / 9–13 / 5–6
crossings, and `KnoodleIdentify` names 5_2 from every view. Two views can
occasionally coincide, so the reference page says "generally" different.

### Randomization — what tests may and may not assert

The run is randomized: Reapr defaults to `permute_randomQ`, and its OrthoDraw
layout randomizes bends. Two runs on one input give different — equally
valid — coordinates, and **the vertex count varies too**. Assert on component
counts, colors, and topology; never on coordinates or point counts.

**No seed pins it.** Knoodle 1.2's `--seed` (the paclet's `RandomSeeding`)
reaches Reapr's own engine but not the OrthoDraw layout inside it, which seeds
itself from `std::random_device`: two `knoodledraw --embedding --seed=7` runs on
one trefoil gave 26 and 20 vertices (measured 2026-11-11). The CLI help says
so: since Knoodle 1.2.1 it lists what `--seed` cannot reach, "the layout's own
random choices", namely `--randomize-bends`, `--randomize-virtual-edges`, and
the layout inside every `--embedding` run. (1.2.0's help named only the
`--embedding` case.) By contrast, an
unsimplified random projection *does* repeat under a fixed seed (verified:
three `-s=0 --projection=random --seed=5` runs on a 200-gon, identical
output), so 2D drawings of `"Simplify" -> False` input are reproducible with
`RandomSeeding -> n`. Consequences:

- Doc-notebook regeneration draws different 3D curves every run. That is
  accepted, not a bug to chase; the 3D reference-page examples deliberately
  carry no `SeedRandom`. The generators do set
  `SetOptions[..., RandomSeeding -> Inherited]` (invisibly), so their
  `SeedRandom` calls now pin the 2D projections that used to be decorative.
- Any test must assert on topology alone.
- Making the embedding reproducible needs a `src/` change (OrthoDraw's engine
  seeded from Reapr's) — Henrik's code; not requested.

### Rendering

- **One `Tube` per component**, on the closed cycle, colored
  `ColorData[97][idx["Color"]]`.
- **Tube radius** (`embeddingRadius`): two scales compete. Tubes must not
  merge, which bounds the radius by the embedding's pitch — every edge is a
  whole number of grid steps and non-adjacent strands stay at least one step
  apart, so the shortest edge measures the pitch and pitch/3 still leaves a
  third of a pitch of daylight. Measured: min edge = min non-adjacent segment
  separation, exactly, on the three handoff samples (10.0) and again on the
  unrotated 1.2 output for 3_1, 5_2, 8_2 at the default grid (10 or 20), at
  `"EmbeddingGridSize" -> {Automatic, Automatic, 2}` (2) and at
  `"EmbeddingGridSize" -> 2` (1 or 2) — a small z spacing lowers the bound
  with it, and the radius follows (0.25–0.67 there). But tubes
  must also stay *visible*, and the embedding's extent grows with the crossing
  number while its pitch does not — a fixed multiple of the pitch draws 8_2 as
  hairlines at the `ImageSize` that suits a trefoil (8_2's bounding box is ~5×
  the trefoil's at the same pitch). So the radius tracks the bounding-box
  diagonal (diag/80, a constant fraction of the rendered image), clamped into
  `[pitch/8, pitch/3]`. An explicit numeric `"Thickness"` is a radius in the
  embedding's own coordinate units — *not* printer's points, unlike the 2D
  meaning; any other `"Thickness"` value falls back to `Automatic`, since
  `Tube` takes a radius, not a directive.
- **`PlotRange` is shared across all knots of one call** (union bounding box,
  grown by the radius) and `SphericalRegion -> True` fits the image to that
  range's bounding sphere — so multi-knot output is at one common scale, the
  3D analogue of the 2D common-scale rule, and each picture holds still under
  interactive rotation.
- `Lighting -> "Neutral"` (the default 3D lights tint the palette colors),
  `Boxed -> False`. `PlotLegends -> Automatic` labels swatches with the wire
  color values, exactly as in 2D.
- Coordinates are grid-derived (order 10–1000), *not* normalized to a unit
  box. Nothing rescales them.

### Which options apply

`"Simplify"`, the 3D input options (`"Projection"`, `"RandomizeProjection"`,
`"ExactInput"`, `RandomSeeding` — they act on the *input*, before any
embedding), `ImageSize`, `"Thickness"`, and `PlotLegends` all apply, and so do
the two dimension-3-only options `"EmbeddingGridSize"` and `"ReaprEnergy"`.
The 2D layout/decoration options — `"Checkerboard"`, `"Labels"`, `LabelStyle`,
`"ExteriorFace"`, `"Orientation"` — have no meaning for an embedding and are
ignored (`--exterior-face` is not even sent). Reapr's remaining knob is
reached through the `"LayoutOptions"` passthrough:

```wl
KnoodleDraw[Knot[4, 1], "DrawingDimension" -> 3, "ReaprEnergy" -> "Height",
  "LayoutOptions" -> {"reapr-scaling" -> 2.0}]
```

`--reapr-scaling` defaults to `1.0`; it and a z grid size both set the z
spacing, and `knoodledraw` refuses the pair (`KnoodleDraw::knoodletool`:
"--z-grid-size and --reapr-scaling both set the z spacing; use one or the
other").

Not exposed: `-q`/`--quiet` (Knoodle 1.2) — the paclet never shows the tools'
stderr except to quote a failure, and quieting it would only remove context
from those quotes.

### Energies

`"ReaprEnergy"` (since paclet 1.2 a named option here too, validated like
`KnoodleSimplify`'s) accepts only **`"TV"` (default), `"Height"`,
`"TV_MCF"`**: `Dirichlet` and `Bending` need a `KNOODLE_USE_UMFPACK` build and
`TV_CLP` needs `KNOODLE_USE_CLP`, neither compiled into the paclet's bundled
binaries. Knoodle 1.2's `--help` lists "this build's" energies, but the tool
still *parses* all six, and an unavailable one is **not** an error: the tool
warns on stderr ("Energy_T::Dirichlet is only supported if compiled with
UMFPACK support ... Using default (Energy_T::TV) instead"; re-verified
2026-11-11) and silently proceeds with TV — and the paclet does not show
stderr on success, so the user would get a perfectly good embedding computed
with an energy they did not ask for. Hence the WL-side refusal
(`KnoodleDraw::badenergy`). A value passed through `"LayoutOptions"` instead
still bypasses it.

### Gating

`--embedding` is newer than the oldest `knoodledraw` this paclet supports, and
an older binary **exits non-zero on the unknown flag** rather than ignoring
it. So `$embeddingSupportedQ` probes `knoodledraw --help` once per session and
caches the answer; without it `KnoodleDraw` issues `KnoodleDraw::noembedding`
and returns `$Failed`. Note the help text goes to **stderr**, not stdout (the
probe reads both streams — reading only `"StandardOutput"` silently reports
"unsupported" on every binary).

### Naming

The option is `"DrawingDimension" -> 2 | 3`, not a boolean. The dimension *is*
the thing the user is choosing, and reading `2`/`3` off a call says what comes
back — a `Graphics` or a `Graphics3D` — where a boolean names an implementation
detail (whether an embedding step ran). It also leaves room for a value to mean
something later without another boolean. Anything but `2` or `3` is rejected up
front with `KnoodleDraw::baddim` rather than silently falling back to a diagram.

### Geometric repair (reference-page example `ex8e`)

The link-type guarantee makes dimension 3 a **topology-preserving way to fix bad
geometry**, which is the most persuasive demonstration of the feature and is what
the reference page leads with. `SeedRandom[933]; K = RandomPoint[Ball[], 50]` is
a 50-gon chosen (by sweeping 3000 seeds, `n = 50` and `n = 30`) to be a *trefoil*
— almost all random 50-gons in a ball simplify to 30–60 crossings, far past what
KLUT can name, so a seed that lands on a 3-crossing knot has to be hunted for.
About 1 seed in 60 identifies at all, and only a handful of those are trefoils;
`n = 50` proved to have enough hits that dropping to `n = 30` was unnecessary.

What makes the picture worth showing, measured on that polygon:

| | raw 50-gon | its embedding |
|---|---|---|
| vertices | 50 | 20–27, varying per run |
| longest edge / shortest | **19.2×** | a small integer ratio (grid pitches) |
| closest non-adjacent approach | **0.0128** — a *seventh* of its own shortest edge (0.092) | exactly one grid pitch, i.e. equal to the shortest edge |
| `KnoodleIdentify` | `KnotSymbol[3, 1, True, e/r]` | `KnotSymbol[3, 1, True, e/r]` |

So the raw polygon has near-misses seven times finer than its own edge scale —
the geometry is far worse than the topology — while the embedding's tightest
approach is a full pitch, the same bound `embeddingRadius` relies on. The two
identify identically, chirality coset included, across repeated randomized runs.

## Comparison with KnotTheory's DrawPD (documentation examples)

The reference page's example section compares KnoodleDraw with the `DrawPD`
function of the KnotTheory` package (its manual page:
https://katlas.org/wiki/Drawing_Planar_Diagrams), positioning KnoodleDraw
as a drop-in replacement — it accepts KnotTheory's `PD[X[...], ...]`
objects directly. The narrative: two comparisons where both programs
succeed (the Millett unknot from DrawPD's own manual page; 13a_1 from
KnotInfo), then **"KnoodleDraw is more robust than DrawPD"** with three
examples — it draws diagrams with R1 loops, diagrams which are not prime,
and complicated diagrams.

- **Assets**: every DrawPD picture on the page is a pre-rendered PNG
  bundled as the `DrawPDGallery` asset (`Resources/ExampleData/DrawPDGallery`,
  generated by `ci/docs/gen-drawpd-gallery.wls` — the ONLY script that
  evaluates DrawPD, with a time-constrained self-check because DrawPD's
  convergence is environment-sensitive; see `ci/docs/README.md`). The page
  generator itself never runs DrawPD — the drop-in example evaluates
  `KnoodleDraw` on a KnotTheory `PD[X[...]]` object and only displays the
  equivalent DrawPD call — so the examples display without KnotTheory
  installed and the page regenerates under plain wolframscript. Four
  entries: the "Millett unknot" (`Gap -> 0.03` as the manual page
  recommends), the granny knot, a Gaussian random 50-gon projection, and
  13a_1 (PD code from KnotInfo, https://knotinfo.org).
- **R1 loops (empirical, 2026-07-04)**: DrawPD does not terminate on any
  diagram containing a monogon — its circle-packing radii go complex and
  the minimization runs forever; tested across a dozen random polygon
  projections, 7–56 crossings, while monogon-free diagrams draw in
  ~0.1–0.2 s. Raw closed-polygon projections always contain a few kinks, so
  the example shows KnoodleDraw drawing the fully raw 21-crossing 50-gon
  projection that DrawPD cannot.
- **Non-prime**: on the granny knot (trefoil # trefoil, one 6-crossing PD),
  DrawPD terminates but crushes the two summands into tiny corner tangles;
  KnoodleDraw gives both summands equal weight.
- **Complicated**: the 50-gon projection with only its three monogons
  removed (15 crossings, otherwise unsimplified; the reduction lives in
  `gen-drawpd-gallery.wls`) — DrawPD draws it with wildly non-uniform
  crossing sizes, KnoodleDraw's grid keeps every crossing the same size.
- *Aside*: at the time this was built, `knoodlesimplify` levels 1–3 were
  silent no-ops, so the monogon removal was first done WL-side. Upstream
  rewired the levels the same day (Knoodle `34ba537`; see
  `~/Knoodle/handoff/knoodlesimplify-simplify-levels-rewired/`), and
  `gen-drawpd-gallery.wls` now derives the 15-crossing PD with
  `"SimplifyLevel" -> 1` (Reidemeister I only) — verified to reproduce the
  committed literal exactly.
- **Layout variety**: a further example draws one PD code (13a_1) three
  ways — default, `"LayoutOptions" -> {"compaction" -> "topo-order"}`, and
  `{"randomize-bends" -> 4}` — to show that the code determines the diagram
  but not the drawing. The randomize-bends panel differs between doc
  regenerations, even though the generators now pass a seed: `--seed` does
  not reach OrthoDraw's bend randomization in 2D either (three
  `--randomize-bends=4 --seed=5` runs on one trefoil, three different
  drawings; checked 2026-11-11 on 1.2.0. Since 1.2.1 the CLI help names
  this case too; 1.2.0's named only `--embedding`).

## Example

```
Needs["Knoodle`"]
KnoodleDraw[Knot[3, 1]]
```

Draws the trefoil.

```
KnoodleDraw[Knot[7, 4], "Checkerboard" -> True, "Labels" -> {"Crossings", "Arcs", "Faces"}]
```

Draws 7_4 with checkerboard shading and all three label types.

```
KnoodleDraw[{{}}]
```

Draws the standalone unknot (a rounded 1×1-cell box — the same orthogonal
drawing language as every other summand, per DRAWING-SPEC.md §9.4).

```
KnoodleDraw[Knoodle`KnoodleSimplify[Knot[6, 2], "Unite" -> True], PlotLegends -> Automatic]
```

Full pipeline: simplify, connect-sum back to one diagram per split
component, draw with a component-color legend.

```
KnoodleDraw[Knot[8, 2], "DrawingDimension" -> 3]
```

A 3D embedding of 8_2 instead of a diagram — a `Graphics3D` of one closed
tube, rotatable, of precisely the input's knot type.

```
KnoodleDraw[{c1, c2}, "DrawingDimension" -> 3, PlotLegends -> Automatic]
```

Two linked circles embedded as a 2-component link, each component in its own
color, with the wire-color legend.

```
SeedRandom[933]; K = RandomPoint[Ball[], 50];
Graphics3D[Tube[Append[K, First[K]], 0.015], Boxed -> False]
KnoodleDraw[K, "DrawingDimension" -> 3]
{KnoodleIdentify[K], KnoodleIdentify[emb]}
```

Geometric repair: an awful random 50-gon, then the same knot re-embedded on
Reapr's grid, then the proof that both are the trefoil. See "Geometric repair"
above for the measurements and for why that seed.

```
KnoodleDraw[Knot[5, 2], "Projection" -> #, "Simplify" -> False] & /@ {"X", "Y", "Z"}
```

Knoodle 1.2's exact projections: KnotData's 5_2 curve seen down the x, y and z
axes, each drawn without simplification, so the crossing counts differ. (`"X"` and
`"Y"` permute the axes cyclically; `"Random"` is a uniformly random rotation.)

```
KnoodleDraw[Knot[5, 2], "Simplify" -> False, RandomSeeding -> #] & /@ {1, 1, 2}
```

A fixed seed repeats a random projection exactly; another seed gives another
diagram.

```
KnoodleDraw[Knot[5, 2], "Projection" -> "Z", "ExactInput" -> True]
```

`KnotData` coordinates are floats, so `"ExactInput"` refuses them
(`KnoodleDraw::knoodletool`, quoting the tool's "--exact-input: rounding the
coordinates ..." error) and returns `$Failed`.

```
g = KnoodleDraw[Knot[5, 2], "DrawingDimension" -> 3, "EmbeddingGridSize" -> 2];
lattice = Cases[g, Tube[p_, _] :> Most[p], Infinity][[1]];
KnoodleDraw[lattice, "Projection" -> #, "Simplify" -> False, "ExactInput" -> True] & /@ {"X", "Y", "Z"}
KnoodleIdentify[lattice, "Projection" -> #] & /@ {"X", "Y", "Z"}
```

A lattice knot from Reapr, its three side views, and the check that every view
is 5_2 (see "Side views" above). The reference page also shows the z spacing
`"EmbeddingGridSize" -> {Automatic, Automatic, s}` for s = 5, 20, 60 from the
front.
