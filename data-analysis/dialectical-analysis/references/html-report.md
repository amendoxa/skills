# HTML Report — the output contract

The deliverable is **one self-contained `.html` file** that opens directly
in any browser. No build step, no server, no external assets beyond a CDN
d3 `<script>` (with a graceful text fallback if it fails to load).

## Structure (in order)

1. **Hero** — topic as an open-loop question, the belief under test quoted,
   date and format tag. The verdict does NOT appear here.
2. **The belief** — what people hold true, with the falsifiable version
   spelled out ("if true, we'd expect A, B, C").
3. **Thesis** — the steelmanned case for the belief, with its charts.
4. **Antithesis** — the steelmanned case against, with its charts.
5. **The complication** (optional) — what neither side owns, when the data
   forces a third reading.
6. **Synthesis** — verdict (or tally/profile payoff), scored explicitly
   against each testable part of the claim, each enumerated perspective
   addressed by name. The hero visual lives here or in whichever section
   carries the decisive evidence.
7. **Appendix** — sources table (name, publisher, tier, access date, link),
   methodology, limitations, deviations log.

## Presentation

- **Dark editorial theme** by default: near-black page, one accent hue
  family, high-contrast type (a display face for headlines, a text face for
  body, monospace for annotations/stat labels). Respect any theme the user
  or environment specifies instead.
- Charts inline as SVG drawn by embedded d3 (CDN) or hand-written SVG for
  simple marks. Data embedded in the file as JSON — the report must not
  fetch anything at read time.
- Apply everything in `references/visual-language.md` — the four-axis
  variety rules, the single hero, scroll-triggered entrances via
  IntersectionObserver, `prefers-reduced-motion` static fallbacks.
- Verdict stamp styled distinctly (color + weight) and used exactly once.
- Print/PDF-friendly: no element relies on hover alone; tooltip content
  that matters is also visible or annotated.

## Verification before delivery

- Open the file headless at 1440px and 390px; screenshot both; check for
  clipped marks, label collisions, console errors.
- Confirm the file works offline except the d3 CDN line, and that the
  no-JS/no-CDN state still shows readable content (headline numbers and
  annotations in HTML, not only inside generated SVG).
