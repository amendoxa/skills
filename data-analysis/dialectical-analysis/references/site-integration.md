# Site Integration — publishing to dialecticaldata.com

Site mode is the default when the repo is available at
`~/Hermes/dialectical-data` (Alex's environment). The contract: the phrase
"dialectical analysis of <topic>" means run the skill end-to-end and publish,
unless "--report-only" / "don't publish" was said.

## Steps

1. **Author the MDX** at `site/src/content/analyses/<slug>/index.mdx` using
   the site's schema (`site/src/content.config.ts`). Required frontmatter
   varies by format (single/comparison/deepdive) — read the schema, don't
   guess. Data files go in `site/src/content/analyses/<slug>/data/`.
2. **Set `skill: v2`** in frontmatter (the site's internal marker for this
   skill's output — the value is config, not public copy). It renders the
   "DIALECTICAL ANALYSIS SKILL" tag in the hero and this skill's provenance
   line in the footer. Omitting it marks the page as legacy-era output —
   wrong for new work from this skill.
3. **Design-variety pass**: read `DESIGN-LEDGER.md` (repo root) and pick
   `theme` / `heroStyle` / `motif` differing from the previous analysis in
   ≥2 of {theme, heroStyle, motif, bespoke moment}; never reuse the previous
   theme. Append the new row to the ledger.
4. **Charts** per `references/chart-selection.md` and the site's
   `site/src/components/viz/README.md` catalog. Comparison format: ship
   `data/scoreboard.json` (the tally is always derived by `computeTally()`,
   never hand-typed).
5. **Category**: pick from the existing enum in `content.config.ts`;
   extending the enum is allowed when genuinely needed.
6. **Verify**: `npm run build` from `site/` must pass, then visual QA per
   Phase 6 (desktop + ~390px, label collisions, console errors).
7. **Publish**: `status: published`, commit in the repo's existing message
   style, `git push origin main`. GitHub Actions builds and SFTP-deploys to
   dialecticaldata.com within ~2 minutes. Note: the deploy step has flaked
   once with an SFTP timeout — if the run fails there, `gh run rerun <id>
   --failed` fixes it.
8. **Report the live URL** (`https://dialecticaldata.com/analyses/<slug>/`)
   after confirming it returns 200.

## House rules (binding)

- Never touch `--series-*`, `--seq-*`, `--div-*`, `--verdict-*`, or
  ink/surface/grid tokens — chart-data and verdict colors are constant
  across every page and colorblind-validated.
- Entity order in comparison frontmatter is permanent once set
  (`ENTITY_SERIES_SLOTS` maps entity i → series slot i+1).
- The published copy never names Alex or the assistant, and body text does
  not cross-link other analyses.
- Legacy URLs stay live; never rename or move an existing analysis slug.
