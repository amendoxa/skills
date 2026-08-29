---
name: dialectical-analysis
description: "Run a full end-to-end dialectical analysis of any topic: frame the beliefs in play, research multiple points of view against primary sources, test claims against validated data, and tell the result through an animated, story-driven HTML report. Use whenever the user says 'dialectical analysis of X', asks to put a belief on trial, fact-check a common claim with data, compare rivals axis by axis, settle an 'X vs Y' debate, or wants a data-driven deep dive on a topic — even if they don't use the word 'dialectical'. Self-judging (no human gates). Output: a single self-contained HTML report."
---

# Dialectical Analysis

Thesis, antithesis, synthesis — applied to real questions with real data.

No human approval gates: the method is built-in adversarial judgment. Every
phase produces something, and every phase's output is attacked before the
next phase consumes it. Be your own opposing counsel, in writing.

## Invocation

- `dialectical analysis of <topic>` — full run, ending in a standalone HTML
  report (see `references/html-report.md` for the output contract).
- The topic can be a belief ("everyone knows X"), a matchup ("X vs Y"), or a
  subject to map ("everything measurable about X").
- Downstream integrations (publishing the result into a site or CMS) are
  environment-specific extensions layered on top of the report — they don't
  change the method.

## The Method

Structure every analysis as a living argument, not a report:

1. **Thesis** — the common belief, steelmanned. Find the best evidence FOR
   it, not a strawman.
2. **Antithesis** — the strongest case against, built from data. Also
   steelmanned: if the contrarian case is weak, say so.
3. **Synthesis** — what survives contact with the evidence. Not "the
   middle": the actual state of knowledge, including irreducible uncertainty.

**Multi-perspective mandate.** Before analyzing, enumerate the genuine
points of view (minimum 3 where they exist): the popular belief (cite
polling/trends/media framing, don't just assert it), the expert consensus,
the informed contrarian (serious dissent held by credible people), and
optionally stakeholder lenses (who benefits from each framing). Research
each on its own terms before judging any. The synthesis must address every
enumerated perspective explicitly — a perspective that turned out wrong gets
shown wrong, not silently dropped.

## Formats

| Format | Shape | Resolves to |
|---|---|---|
| `single` | One belief on trial | Verdict: supported / refuted / mixed / inconclusive |
| `comparison` | 2–4 named entities, axis by axis | Derived tally (ties are legitimate) |
| `deepdive` | One subject mapped across dimensions | No verdict — a profile with a held-back payoff stat |

Pick in Phase 1 from the topic's phrasing. Ambiguous → `single`.

## Pipeline

### Phase 1 — Frame
- Record the topic verbatim. Choose format. Name the perspectives in play.
- Write the falsifiable version of each claim: "X is true" becomes "if X,
  we'd expect to see A, B, C in the data." If no falsifiable version exists
  after one honest rephrase, stop and say so — the one hard stop (values
  questions, advice requests, topics centering private individuals).
- Design the hook now: the most counter-intuitive thing the analysis might
  show. The verdict/tally/payoff never appears in the title or opening —
  an open loop is what earns the scroll.

### Phase 2 — Research (adversarial)
- Research each perspective separately: what would a proponent cite? Find
  the actual primary sources behind it.
- Source tribunal: for every source log tier (primary / reputable secondary
  / weak), availability (fetched, not assumed), license, and one line on
  known bias. A claim resting only on weak sources is marked as such in the
  final piece — visibly, not in a footnote.
- If the whole topic has no reputable data, that IS the finding ("nobody
  actually knows X — here's why"). An honest absence-of-data piece is a
  valid deliverable; a forced verdict is not.

### Phase 3 — Gather & validate
- Pull real data from tribunal-passed sources only. Keep a provenance log
  per number: source, URL, access date, transformation applied.
- Number audit: re-derive every figure that will appear in prose or chart
  from its source once before use. A number that can't be re-derived
  doesn't ship.
- Log every deviation (dropped metric, substituted source) in the piece's
  methodology section. Deviations are data about the analysis; hiding them
  is the failure mode.

### Phase 4 — Analyze
- Test each perspective's falsifiable claims against the gathered data.
- Conclusions follow the data, full stop. "The popular belief is right" is
  a good result. So is "mixed." The only failure is nudging toward the most
  interesting verdict rather than the supported one.
- Quantify uncertainty (ranges, confidence, data-quality caveats) and show
  it in the visuals, not just the prose.

### Phase 5 — Visualize
Read `references/visual-language.md` before building any chart. It holds
two things: the data-shape → chart decision tree, and — just as binding —
the **anti-flatness rules**. A page of correct-but-uniform charts fails
this phase. Every analysis must vary its visuals along all four axes
(type, size, color, motion), give exactly one chart hero scale, and animate
data into view. The reference exists because past runs produced pages where
every chart was the same height, the same color, and static — technically
right, visually dead.

### Phase 6 — Judge (replaces all human gates)
Run three adversarial passes over the finished piece, in writing:
1. **The opponent's read** — for each perspective that lost, write the
   strongest objection a proponent would raise. If an objection can't be
   answered from the gathered data, address it in the piece or soften the
   claim.
2. **Number audit, round 2** — every stat in final prose and every chart
   value cross-checked against the provenance log. Exact matches only.
3. **Visual QA** — render at desktop and ~390px mobile width; check label
   collisions, clipped marks, console errors, reduced-motion behavior — and
   run the flatness check from `references/visual-language.md` (four-axis
   variety, one hero, motion present). One fix attempt per bug; a surviving
   bug is reported honestly with the deliverable.

### Phase 7 — Deliver
- Produce the standalone HTML report per `references/html-report.md`:
  one self-contained file — hero with the open loop, thesis / antithesis /
  synthesis sections, animated charts, verdict, sources + methodology +
  limitations + deviations. Opens directly in a browser, no build step.
- Always end with a run report: topic, format, verdict/tally, perspectives
  addressed, deviations, and anything you were less than fully confident
  about — stated plainly, not buried.

## Example

**Input:** "dialectical analysis of whether standing desks actually improve health"

**Output:** `standing-desks-health.html` — format `single`; perspectives:
popular wellness belief, occupational-health consensus, informed skeptic
(RCT meta-analyses); verdict `mixed`, withheld until the synthesis; charts
follow the visual language (hero-scale effect-size dot plot with animated
CIs, small-multiple adoption trends, one count-up stat); every number backed
by the provenance log; sources, methodology, limitations appended.

## What this skill deliberately does NOT do

- No human gates or approval pauses — judgment is built in (Phase 6). The
  Phase 1 hard stop escalates instead of guessing.
- No forced verdicts — ties, "mixed," "the data doesn't exist," and "the
  popular belief is simply correct" are all first-class outcomes.
- No invented numbers, ever. A figure without provenance doesn't ship. If a
  gap blocks the analysis, the gap IS the finding.
