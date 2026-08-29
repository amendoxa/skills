# Chart Selection — data shape → visual

The question is never "which chart looks good" — it's "what is this data,
structurally, and what about it is the story?" Work the decision tree, then
apply the composition rules.

## Decision tree

| The data is... | The story is... | Reach for | Avoid |
|---|---|---|---|
| A few magnitudes | size of the gap | Bar / race bars (animated growth) | Pie; 3D anything |
| Share of a whole (sums to 100%) | composition | Meter/radial fill, stacked bar, treemap (if hierarchical), pictogram grid (if unit-countable) | Pie past 3 slices; donut legend-hunting |
| Repeated unit counts | visceral scale ("1 icon = 1 X") | Pictogram / isotype grid | Abstract bars that hide the count |
| Values over time | trend, turning point | Line; area (volume); streamgraph (many categories); ridgeline (a moving distribution) | Dual axes — never; smoothing that invents data |
| A distribution | spread, skew, outliers | Histogram, beeswarm, box/violin, ridgeline (over time) | A bar of the mean, hiding the shape |
| Two variables | relationship | Scatter (+ trend line only with stated fit) | Implying causation via visual pairing |
| Ranks across a peer field | where the subject sits | Dot plot / lollipop, rank strip (small multiples), bump chart (rank over time) | Truncated bar axes inflating gaps |
| Geographic | where it happens | Choropleth (sequential fill), symbol map (magnitudes on geography) | Choropleth of raw counts (population bias — normalize first) |
| A hierarchy | nesting, containment | Treemap (flat-ish), sunburst/icicle (2+ real levels) | Sunburst for flat data |
| A network | connection structure | Node-link (hub-labeled), chord (dense matrix), arc (sequential) | Hairballs — suppress labels past hubs, always |
| Flows between states | movement, conversion | Sankey / alluvial | Sankey past ~2 stages of spaghetti |
| Qualitative claims | the content itself | Evidence card grid (HTML, not SVG), tag-frequency (only from a real corpus) | Forcing prose into fake numbers |
| One overwhelming number | the number | BigStat — typographic, huge, alone | A chart wrapping one value |

## Composition rules

- **One idea per chart.** If the caption needs "and," split it.
- **Variety with discipline**: no visual type twice in a row; 3+ distinct
  treatments when there are 4+ chart sections. Variety serves attention,
  never novelty for its own sake.
- **Honest axes, always**: zero-based bars; no dual axes; uncertainty shown
  where it exists; source line under every chart.
- **Color is meaning**: series color follows the entity/category, never rank
  or vibe. Fixed slot order (colorblind-validated on the site). Text in ink
  tokens, never series colors. Verdict/status colors are sacred — never
  restyled.
- **Label safety at density**: cap inline labels to a priority top-N,
  suppress on collision, tooltip the rest. Never a raw size threshold —
  adjacent same-size items collide regardless of individual size.
- **Animation**: one entrance per visual (grow/fill on scroll-into-view),
  honoring `prefers-reduced-motion` with a complete static frame. Charts
  never loop.
- **Mobile is the real render target**: test at ~390px width; a chart that
  only works at desktop width isn't done.

## The signature moment

Each piece gets exactly one bespoke, memorable visual — the hero moment that
carries the synthesis. Everything else is a disciplined standard chart. Two
bespoke moments compete for attention; zero means the piece has no visual
thesis.

## Site-mode component mapping

When publishing to dialecticaldata.com, implement through the site's
existing machinery rather than freehand:

- Standard charts → `PlotFigure.astro` (declarative Observable Plot spec;
  `tip: true` on marks, `color: { legend: true }` at 2+ series).
- Bespoke moments → `D3Island.astro` + a `chart.js` module in the analysis's
  own content folder. Promote to `_shared/` only after a second real use.
- The full per-format catalog (race bars, meter duel, pictogram grid, circle
  cluster, treemap, network, choropleth, rank strip, evidence map — with
  module paths and per-format constraints) lives in
  `site/src/components/viz/README.md`. Read it before choosing; it also
  records which types are banned per format and why.
- All colors from `src/styles/tokens.css` — never raw hex in a chart.
