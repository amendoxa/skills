---
name: dialectical-analysis
description: Run a full end-to-end dialectical analysis of any topic — frame the beliefs in play, research every point of view against primary sources, test each claim against validated data, and tell the result through clean, story-driven visualizations. Self-validating and self-judging (no human gates). Invoke with a topic ("dialectical analysis of remote work productivity"). Output: a standalone report, or a published analysis on dialecticaldata.com tagged "v2 dialectical analysis skill".
version: 2.0.0
author: Alex Mendoza (amendoxa)
---

# Dialectical Analysis — v2

Thesis, antithesis, synthesis — applied to real questions with real data.

The v1 skill (dialectical-data's `auto-analysis`) proved the pipeline: research
→ gates → build → publish. v2 removes the gates and replaces them with
**built-in adversarial judgment**: every phase produces something, and every
phase's output is attacked before the next phase consumes it. The method isn't
"check with a human" anymore — it's "be your own opposing counsel, in writing."

## Invocation

- `dialectical analysis of <topic>` — full run, publishes if wired to a site.
- `dialectical analysis of <topic> --report-only` — same rigor, output is a
  standalone markdown/HTML report; nothing published anywhere.
- The topic can be a belief ("everyone knows X"), a matchup ("X vs Y"), or a
  subject to map ("everything measurable about X"). The dialectic frame fits
  all three — see Formats below.

## The Method (what makes it *dialectical*)

Every analysis is structured as a living argument, not a report:

1. **Thesis** — what people believe, stated in its strongest form. Steelman
   it: find the best evidence FOR the common belief, not a strawman of it.
2. **Antithesis** — the strongest case against, built from the data. Also
   steelmanned: if the contrarian case is weak, say so.
3. **Synthesis** — what survives contact with the evidence. Not "the middle" —
   the actual state of knowledge, including irreducible uncertainty.

**Multi-perspective mandate.** Before analyzing, enumerate the genuine points
of view on the topic (minimum 3 where they exist):
- The **popular belief** (what most people would say — cite polling/search
  trends/media framing where possible, don't just assert it)
- The **expert consensus** (what the relevant field's mainstream holds)
- The **informed contrarian** (the strongest serious dissent — a real position
  held by credible people, not a fringe strawman)
- Optional: **stakeholder lenses** (who benefits from each framing — industry,
  political actors, institutions) when incentives shape the discourse.

Each perspective gets researched *on its own terms* before any is judged.
The synthesis must address every enumerated perspective explicitly — a
perspective that turned out wrong gets shown wrong, not silently dropped.

## Formats

| Format | Shape | Resolves to |
|---|---|---|
| `single` | One belief on trial | Verdict: supported / refuted / mixed / inconclusive |
| `comparison` | 2–4 named entities, axis by axis | Derived tally (ties are legitimate) |
| `deepdive` | One subject mapped across dimensions | No verdict — a profile with a held-back payoff stat |

Pick in Phase 1 from the topic's phrasing. Ambiguous → `single`.

## Pipeline (no gates — every phase self-judges)

### Phase 1 — Frame
- Record the topic verbatim. Choose format. Name the perspectives in play
  (the multi-perspective mandate above).
- Write the **falsifiable version** of each claim: "X is true" becomes "if X,
  we'd expect to see A, B, C in the data." If no falsifiable version exists
  after one honest rephrase, stop and say so — that's the one remaining
  hard stop (values questions, advice requests, private individuals).
- Design the hook now: the single most counter-intuitive thing this analysis
  might show. The verdict/tally/payoff is never in the title or opening.

### Phase 2 — Research (adversarial)
- Research each perspective separately. For each: what's the best evidence a
  proponent would cite? Find the actual primary sources behind it.
- **Source tribunal** (replaces Gate A): for every source, log tier
  (primary / reputable secondary / weak), availability (fetched, not assumed),
  license, and one line on known bias. A claim resting only on weak sources is
  marked as such in the final piece — visibly, not in a footnote.
- Kill criteria: if the entire topic has no reputable data, report that
  honestly as the finding ("nobody actually knows X — here's why") rather
  than forcing a verdict. An honest "the data doesn't exist" piece is a valid
  deliverable.

### Phase 3 — Gather & validate
- Pull real data from tribunal-passed sources. Provenance log per number:
  source, URL, date accessed, transformation applied.
- **Number audit** (replaces half of Gate B): every figure that will appear
  in prose or chart gets re-derived once from its source before use. A
  number that can't be re-derived doesn't ship.
- Log every deviation from the research plan — a dropped metric, a
  substituted source — in the piece's methodology section. Deviations are
  data about the analysis; hiding them is the failure mode.

### Phase 4 — Analyze
- Test each perspective's falsifiable claims against the gathered data.
- Conclusions follow the data, full stop. "The popular belief is right" is a
  perfectly good result. So is "mixed." The only failure is nudging toward
  the most *interesting* verdict rather than the supported one.
- Quantify uncertainty where it exists (ranges, confidence, data quality
  caveats) — show it in the visuals, not just the prose.

### Phase 5 — Visualize (see the Chart-Choice Framework below)
- Every chart earns its place by advancing the argument. A chart that
  decorates gets cut.
- Order sections by surprise, not by data-collection order. Lead with the
  finding that most contradicts the loudest perspective.
- The synthesis section gets the strongest single visual — the one picture
  that carries the whole argument.

### Phase 6 — Judge (replaces all gates)
Run three adversarial passes over the finished piece, in writing:
1. **The opponent's read** — for each perspective that "lost," write the
   strongest objection a proponent would raise against your analysis. If any
   objection can't be answered from the gathered data, either address it in
   the piece or soften the claim. This is the dialectic applied to yourself.
2. **The number audit, round 2** — every stat in the final prose and every
   chart value cross-checked against the provenance log. Exact matches only.
3. **The visual QA** — render at desktop and mobile width; check label
   collisions, clipped marks, console errors, color-token compliance,
   reduced-motion behavior. One fix attempt per bug; a surviving bug blocks
   publication (report-only output instead, with the bug noted).

### Phase 7 — Deliver
- **Report mode**: a self-contained markdown or HTML document — thesis /
  antithesis / evidence / synthesis, charts embedded, sources + methodology
  + limitations + deviations appended.
- **Site mode** (when wired to dialecticaldata.com — see Integration):
  MDX analysis in the site's content collection, `skill: v2` frontmatter,
  status published, committed and pushed. CI deploys. Report the live URL.
- Always end with the run report: topic, format, verdict/tally, perspectives
  addressed, deviations, and anything you were less than fully confident
  about — stated plainly, not buried.

## Chart-Choice Framework

**The question is never "which chart looks good" — it's "what is this data,
structurally, and what about it is the story?"** Work the decision tree, then
apply the house rules.

### Decision tree: data shape → chart family

| The data is... | The story is... | Reach for | Avoid |
|---|---|---|---|
| A few magnitudes | size of the gap | Bar / race bars (animated growth) | Pie; 3D anything |
| Share of a whole (sums to 100%) | composition | Meter/radial fill, stacked bar, treemap (if hierarchical), pictogram grid (if unit-countable) | Pie past 3 slices; donut with legend hunting |
| Repeated unit counts | visceral scale ("1 icon = 1 X") | Pictogram / isotype grid | Abstract bars that hide the count |
| Values over time | trend, turning point | Line; area (if volume); streamgraph (many categories); ridgeline (a moving distribution) | Dual axes — never; smoothed lines that invent data |
| A distribution | spread, skew, outliers | Histogram, beeswarm, box/violin, ridgeline (over time) | A bar of the mean, hiding the shape |
| Two variables | relationship | Scatter (+ trend line only with stated fit) | Implying causation via visual pairing |
| Ranks across a peer field | where the subject sits | Dot plot / lollipop, rank strip (small multiples), bump chart (rank over time) | Truncated bar axes to inflate gaps |
| Geographic | where it happens | Choropleth (sequential fill), symbol map (magnitudes on geography) | Choropleth for raw counts (population bias — normalize first) |
| A hierarchy | nesting, containment | Treemap (flat-ish), sunburst/icicle (2+ real levels) | Sunburst for flat data |
| A network | connection structure | Node-link (hub-labeled), chord (dense matrix), arc (sequential) | Hairballs — suppress labels past hubs, always |
| Flows between states | movement, conversion | Sankey / alluvial | Sankey with more than ~2 stages of spaghetti |
| Qualitative claims | the content itself | Evidence card grid (HTML, not SVG), tag-frequency (only from a real corpus) | Forcing prose into fake numbers |
| One overwhelming number | the number | BigStat — typographic, huge, alone | A chart wrapping one value |

### Composition rules (what makes it clean)
- **One idea per chart.** If the caption needs "and," split it.
- **Variety with discipline**: across a piece, no visual type twice in a row;
  3+ distinct treatments when there are 4+ chart sections. Variety serves
  attention, never novelty for its own sake.
- **Honest axes, always**: zero-based bars; no dual axes; uncertainty shown
  where it exists; sources under every chart.
- **Color is meaning**: series color follows the entity/category, never rank
  or vibe. Fixed slot order (colorblind-validated). Text in ink tokens, never
  series colors. Verdict/status colors are sacred and never restyled.
- **Label safety at density**: cap inline labels to a priority top-N, suppress
  on collision, tooltip the rest. Never a raw size threshold — adjacent
  same-size items collide regardless of size.
- **Animation**: one entrance per visual (grow/fill on scroll-into-view),
  honoring `prefers-reduced-motion` with a complete static frame. Charts are
  never left looping.
- **Mobile is the real render target**: test at ~390px width; a chart that
  only works at desktop width isn't done.

### The signature moment
Each piece gets exactly one bespoke, memorable visual — the hero moment that
carries the synthesis. Everything else is a disciplined standard chart. Two
bespoke moments compete; zero means the piece has no visual thesis.

## Integration: dialecticaldata.com (the Workshop shelf)

When this skill runs in Alex's environment with the site repo available
(`~/Hermes/dialectical-data`), site mode is the default:

1. Build the analysis as MDX in `site/src/content/analyses/<slug>/` using the
   site's existing schema, components (`PlotFigure`, `D3Island`, viz catalog
   in `site/src/components/viz/README.md`), and design tokens.
2. Set `skill: v2` in frontmatter → the page renders the
   **V2 DIALECTICAL ANALYSIS SKILL** tag (SkillTag component) instead of v1.
3. Run the design-variety pass: theme/heroStyle/motif differing from the
   previous analysis (DESIGN-LEDGER.md), per the site's established rule.
4. `npm run build` must pass; visual QA per Phase 6; commit in repo style;
   push to main → GitHub Actions deploys to dialecticaldata.com.
5. Report the live URL when the deploy is green.

The trigger phrase is the contract: **"dialectical analysis of <topic>"**
means run this skill end-to-end and publish with the v2 tag. "--report-only"
or "don't publish" means report mode.

## What this skill deliberately does NOT do

- No human gates or approval pauses — judgment is built in (Phase 6).
  The one exception: the hard stops in Phase 1 (no falsifiable form, private
  individuals, no data landscape at all) escalate instead of guessing.
- No social/video pipeline — that was v1's reel machinery; if wanted later it
  becomes its own skill downstream of this one.
- No forced verdicts — ties, "mixed," "the data doesn't exist," and "the
  popular belief is simply correct" are all first-class outcomes.
- No invented numbers, ever. A figure without provenance doesn't ship. If a
  gap blocks the analysis, the gap IS the finding.
