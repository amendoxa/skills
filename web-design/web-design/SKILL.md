---
name: web-design
description: "Design and build distinctive, production-grade web interfaces: landing pages, portfolios, personal sites, redesigns, and interactive moments. Use whenever the user asks to design, redesign, restyle, polish, or 'uplift' a web page or site, complains an interface looks generic/templated/'AI slop', wants animations or motion added, or requests a visually striking hero/section/effect — even if they don't say 'design'. Covers aesthetic direction, tokens, typography, layout discipline, choreographed motion, generative/ASCII/WebGL signature moments, 60fps performance, and reduced-motion accessibility."
---

# Web Design

Ship interfaces with a point of view. This skill's job is threefold: pick a
direction that fits the brief (not a template), execute it with discipline,
and make it move without jank. It consolidates a working library of design
skills into one procedure; the references hold the deep material.

## Process: five passes

### 1. Read the room
Before any code, infer what the user actually wants. Most generated design
is bad because the model jumps to a default aesthetic instead of reading
the brief:
- **Page kind** — landing, portfolio, editorial, product UI, experience piece.
- **Mode** — persuade (visitor acts), operate (visitor completes tasks),
  read (visitor understands), experience (visitor is inside the work).
  The mode decides how loud the design may be.
- **Vibe words and references** the user gave — "minimal", "brutalist",
  "premium", linked URLs, named brands. The brief always wins over your
  taste; honoring a pinned aesthetic beats redirecting it.
- **Audience** — the audience picks the aesthetic, not you.
- On a **redesign**, audit first: what is the incumbent identity, what must
  survive (content, function, URLs), what is explicitly rejected? Never
  split the difference between the old look and the new one.

### 2. Plan a token system (before any layout)
Write it down, then critique it against the brief before building:
- **Color**: 4–6 named values. Know the current AI-slop clichés and avoid
  spending a free choice on them: warm-cream + serif + terracotta;
  near-black + single acid accent; hairline-rule broadsheet. (Use one only
  when the brief itself asks.)
- **Type**: 2–3 roles — a characterful display face used with restraint, a
  complementary body face, optionally a utility/mono face for labels and
  data. Type carries the personality of the page; the pairing must be a
  choice, not a default.
- **Layout concept**: one sentence + a rough wireframe. Structure encodes
  meaning — numbered markers, dividers, and eyebrows only where the content
  genuinely has sequence or hierarchy.
- **Signature element**: the ONE thing the page will be remembered by.
  Exactly one per page — two compete, zero means no thesis. For generative,
  ASCII, or WebGL signature moments read `references/signature-effects.md`.
- Self-check: if another model given a similar brief would land on the same
  plan, it's a default, not a decision. Revise the generic parts.

### 3. Build with layout discipline
The hard rules that separate shipped work from broken work (full list with
rationale in `references/craft-rules.md`):
- Hero fits the initial viewport: headline ≤2 lines desktop, subtext ≤20
  words, CTA visible without scrolling, ≤4 text elements total.
- Every button: text contrast passes WCAG AA, label fits one line, one
  label per intent across the whole page.
- Forms: label above input, never placeholder-as-label, error below.
- Spacing on a scale (not ad-hoc), one container rhythm per page.
- Copy is design material: active voice, specific over clever, an element
  does exactly one job.

### 4. Choreograph motion
Motion exists to clarify, orient, confirm, and delight — in that order.
Full timing tables, primitives, and the candidate gate live in
`references/motion.md`. The core discipline:
- **Gate every candidate**: name its purpose (orient / feedback / continuity
  / emphasis / delight). "It looks cool" fails the gate. Expect to reject
  most candidates — a short high-conviction list beats a wishlist.
- **Three layers**: primary (the hero moment, full amplitude), secondary
  (supporting, 30–50%), ambient (background life, 10–20%). Nothing starts
  and stops all at once; stagger group entrances 60–90ms.
- **Timing by element size**: micro-feedback 80–150ms, cards 200–350ms,
  modals 300–400ms, dramatic reveals 600–1200ms. Entrances ease-out;
  exits 65–75% of entrance duration.
- **Personality scales duration**: playful ≈ 250ms standard, corporate ≈
  300ms, premium ≈ 500ms.
- Animate data and content *in* (draw, sweep, settle, count) on first
  scroll-into-view; play once; never loop decorative motion.

### 5. Verify in bounded passes
Build fully, then inspect once with a batched round — desktop AND ~390px
mobile screenshots together — fix everything it shows in one batch, confirm
with at most one more round, and stop polishing. Open-ended self-QA loops
waste effort doing worse what a finish pass does better. Check:
- Contrast (text, buttons, forms) at WCAG AA.
- No clipped text, no wrapped CTAs, no layout overflow at mobile width.
- Console clean; fonts loaded (no FOUC-dependent metrics).
- Motion: 60fps (compositor-only properties), reduced-motion tier applied,
  every animation has a complete static end state.
- Remove one thing before shipping (Chanel rule) — the design should
  survive the subtraction; if it can't, it was load-bearing, keep it.

## Performance and accessibility are not optional passes

- **Animate only `transform` and `opacity`** — everything else (width,
  height, top, left, margin, box-shadow, filter) re-runs layout/paint per
  frame and stutters. Position/size changes go through transforms or FLIP;
  shadows animate via a pre-rendered pseudo-element's opacity. Details and
  patterns: `references/motion.md`.
- **Reduced motion is tiered, not nuked**: Tier 1 remove (parallax,
  large translates, zooms, spins, scroll-jacking); Tier 2 soften (replace
  movement with ≤200ms fades); Tier 3 keep (opacity, color, focus rings,
  loaders, meaning-bearing motion). Every animated surface renders a
  complete static frame when reduced motion is on.
- Keyboard focus visible; hover-only affordances have non-hover
  equivalents; decorative motion pauses off-screen (IntersectionObserver)
  and never blocks reading.

## Example

**Input:** "My portfolio homepage looks like AI slop — same card grid
everywhere. Make it striking but keep my dark green theme."

**Output:** a redesign that (1) audits the incumbent and keeps the theme
tokens, (2) replaces uniform card grids with an editorial hierarchy — one
hero-scale signature moment (e.g. a generative field in the brand hue),
rows whose size encodes importance, one accent moment per section,
(3) choreographs entrances (hero draws in, rows stagger 80ms, one count-up
stat), (4) passes the bounded QA round at desktop + 390px with reduced-motion
fallbacks, and (5) documents the token system so future edits stay coherent.

## What this skill does NOT do

- No dashboards/data-table product UI deep-dives — it handles their shell
  and polish, but dense operational UX patterns are their own domain.
- No invented brand assets — logos, photography, and copy claims come from
  the user; placeholders are marked as placeholders.
- No motion for its own sake — the gate in `references/motion.md` rejects
  decoration that doesn't serve orientation, feedback, continuity,
  emphasis, or (sparingly) delight.
