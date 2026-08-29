# Craft Rules — layout, buttons, forms, copy (the shipped-vs-broken line)

Contextual judgment governs aesthetics; these rules govern craft. Failing
one is shipping broken work, not a style choice.

## Hero discipline

- Fits the initial viewport: headline, subtext, and primary CTA visible
  without scrolling at common desktop heights.
- Headline ≤2 lines at desktop. A 4-line headline is a font-size error,
  never a copy-length excuse: 3–5 word headlines may go display-huge;
  6+ word headlines start a size register lower.
- Subtext ≤20 words and ≤3–4 lines. If the value-prop needs more than 20
  words, the value-prop is unclear — fix the message, not the rule.
- ≤4 text elements total: (eyebrow OR brand strip OR neither) + headline +
  subtext + CTA row.
- Top padding capped ≈6rem desktop; hero content floating mid-viewport
  reads as a bug, not as breathing room.

## Buttons and CTAs

- Contrast: label vs button background passes WCAG AA (4.5:1 body, 3:1
  large text). White-on-white, ghost buttons over busy photos without a
  scrim, and accent-on-accent all fail.
- One line: CTA labels never wrap at desktop. Shorten the label (primary
  CTAs 1–3 words) or widen the button.
- One label per intent: "Get in touch" / "Contact us" / "Let's talk" are
  the same intent — pick one phrasing and use it everywhere on the page.
- Tactile press: `:active` gets a 1px translate or 0.98 scale.

## Forms

- Label above input, always. Placeholder-as-label is banned (it vanishes
  on focus, fails recall, and breaks autofill audits).
- Helper text optional; error text below the input, in text that passes
  contrast — not color alone.
- Inputs, placeholders, focus rings, and error text all pass WCAG AA
  against the actual section background.

## Layout

- Spacing on a scale (4/8-based or the project's tokens); no ad-hoc
  pixel nudges accumulating per section.
- One container rhythm per page: content width, wide width, and full-bleed
  are the three registers; sections don't invent new ones.
- Size encodes importance. Uniform grids of identical tiles say "these are
  all equally important," which is almost never true — feature one thing,
  quiet the rest.
- Mobile ~390px is a first-class render target: no horizontal overflow, no
  clipped labels, tap targets ≥44px.

## Copy is design material

- Words exist to make the design easier to understand and act on.
- Active voice; a control says what it does ("Save changes", not
  "Submit"); the action keeps its name through the flow (a "Publish"
  button toasts "Published").
- Specific beats clever; concrete numbers beat vague claims.
- Errors say what went wrong and how to fix it, without apologizing or
  vagueness. Empty states are invitations to act, not dead ends.
- Labels label, examples demonstrate — no element quietly does two jobs.

## Accessibility floor (non-negotiable, unannounced)

- Visible keyboard focus on every interactive element.
- Hover-revealed content has a non-hover path (focus, tap, or always-on).
- Landmarks/headings in order; images that carry meaning have alt text.
- Contrast rules above apply to every state (hover, disabled-looking-but-
  enabled, dark sections).
- Reduced motion handled per `references/motion.md`.
