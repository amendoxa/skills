# Visual Language — chart choice AND anti-flatness

Two jobs: pick the structurally right chart (Part 1), then make the page
visually alive (Part 2). Part 2 exists because a real audit of 17 shipped
analyses found the failure mode: 79% of all chart marks were plain bars or
lines, 50 of 52 standard charts shared one identical height, 53% of
hardcoded series colors were the same single blue, and the standard chart
path had zero animation. Every chart was defensible; the pages were dead.
Correct is the floor, not the goal.

## Part 1 — Decision tree: data shape → chart family

| The data is... | The story is... | Reach for | Avoid |
|---|---|---|---|
| A few magnitudes | size of the gap | Bar / race bars (animated growth) | Pie; 3D anything |
| Share of a whole (sums to 100%) | composition | Radial fill, stacked bar, treemap (hierarchical), waffle/pictogram (unit-countable) | Pie past 3 slices |
| Repeated unit counts | visceral scale ("1 icon = 1 X") | Pictogram / isotype grid | Abstract bars hiding the count |
| Values over time | trend, turning point | Line; area (volume); streamgraph (many categories); ridgeline (moving distribution) | Dual axes — never; smoothing that invents data |
| A distribution | spread, skew, outliers | Histogram, beeswarm, box/violin, ridgeline | A bar of the mean hiding the shape |
| Two variables | relationship | Scatter (+ trend line only with stated fit) | Implying causation via visual pairing |
| Ranks across a peer field | where the subject sits | Dot plot / lollipop, rank strip, bump chart | Truncated axes inflating gaps |
| Geographic | where it happens | Choropleth (normalized!), symbol map | Choropleth of raw counts |
| A hierarchy | nesting | Treemap, sunburst/icicle (2+ real levels) | Sunburst for flat data |
| A network | connection structure | Node-link (hub-labeled), chord, arc | Hairballs — suppress labels past hubs |
| Flows between states | movement, conversion | Sankey / alluvial | Sankey spaghetti past ~2 stages |
| Qualitative claims | the content itself | Evidence card grid (HTML), tag-frequency (real corpus only) | Forcing prose into fake numbers |
| One overwhelming number | the number | Count-up BigStat — typographic, huge, alone | A chart wrapping one value |

## Part 2 — Anti-flatness rules (binding, checked at Phase 6)

A page must vary along **all four axes**. Uniformity on any axis is a bug:

### 1. Type variety
- No visual family twice in a row; ≥3 distinct families when 4+ charts.
- Bars and lines may not exceed half the page's visuals combined. If the
  decision tree keeps yielding bars, the data framing is too narrow — find
  the distribution, the flow, the ranking, or the unit-count angle in the
  same data.

### 2. Size rhythm (visual mass = importance)
- Exactly **one hero-scale visual** per piece: 1.5–2× the height of a
  standard chart, the most important finding, ideally full-bleed or
  edge-to-edge. It carries the synthesis.
- At least one **small moment**: inline sparkline, a compact stat row, or
  side-by-side small multiples at half height. Standard charts fill the
  middle register.
- Never three consecutive same-height charts.

### 3. Color as narrative
- Series colors follow entities/categories in fixed slots (colorblind-safe
  order, never re-sorted by rank). But *which* slot leads should shift
  section to section — a thesis section anchored by one hue, the antithesis
  by another, so the argument's turn is visible in the page's color.
- Text never set in series colors; verdict/status colors reserved for
  verdicts only.
- One deliberate accent moment (a single highlighted bar, one colored line
  among gray peers) beats coloring everything.

### 4. Motion that argues
- Every chart animates its data *in* on scroll-into-view — bars grow, lines
  draw, dots settle, fills sweep, counters count. One entrance each,
  600–900ms, eased, then still. Charts never loop.
- Stagger series entrances (~80ms apart) so multi-series charts read as
  sequence, not wallpaper.
- The hero visual earns the most choreography (e.g. draw the first line,
  pause, then draw the counter-line that breaks the story).
- `prefers-reduced-motion`: every animation has a complete static end-state
  rendered immediately. Non-negotiable.

### Composition constants (unchanged by variety)
- One idea per chart; if the caption needs "and," split it.
- Honest axes: zero-based bars, no dual axes, uncertainty shown where it
  exists, source line under every chart.
- Label safety at density: cap inline labels to a priority top-N, suppress
  on collision, tooltip the rest.
- Annotate the story ON the chart (peaks, turning points, the gap that
  matters) — a reader should get the argument from the annotations alone.
- Mobile (~390px) is the real render target.

### The flatness check (run it in Phase 6, in writing)
1. List every visual with its family, height, lead color, and animation.
2. Any axis where all entries match → fix before delivery.
3. Point to the hero. If you can't, there isn't one — make one.
4. Read only the chart annotations top to bottom: do they tell the
   argument? If not, annotate until they do.
