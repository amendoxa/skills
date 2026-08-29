# Motion — timing, primitives, the gate, performance, reduced motion

## The gate (run per animation candidate)

1. **Frequency** — how often will a user see it? High-frequency surfaces
   (buttons, list items) get the subtlest motion; rare surfaces (first
   hero view) may get choreography.
2. **Purpose** — name it: *orient* (where did this come from), *feedback*
   (did my action land), *continuity* (these are the same thing), *emphasis*
   (look here first), *delight* (rare, earned). "Looks cool" → reject.
3. **Speed** — can it stay inside budget (below)? If the motion needs to be
   slow to be seen, it's decoration.
4. **Function** — does it help or hinder the task? Motion in a task loop
   (form submit, list filter) must never add perceived latency.

Expect to reject most candidates. A short high-conviction list wins.

## Timing tables

| Element | Duration |
|---|---|
| Tooltip / micro-feedback | 80–120ms |
| Button / toggle | 120–180ms |
| Icon transition | 150–250ms |
| Card enter/exit | 200–350ms |
| Modal / dialog | 300–400ms |
| Page transition | 400–600ms |
| Dramatic reveal | 600–1200ms |
| Ambient background | 2s–20s |

- Distance scales duration: 100px = 1.0×, 200px = 1.3×, full screen = 2×.
- Exit = 65–75% of entrance. Entrances ease-out, exits ease-in.
- Interactive latency caps: hover <100ms, press <150ms, drag start <50ms.
- Personality: playful ≈ 150/250/400ms, corporate ≈ 200/300/450ms,
  premium ≈ 350/500/800ms (quick/standard/slow registers).

## Emotional intent → curve

| Emotion | Character | Timing | Easing |
|---|---|---|---|
| Trust | smooth, predictable | 300–400ms | gentle symmetric curves |
| Delight | bouncy, surprising | 200–300ms | slight overshoot |
| Urgency | sharp, direct | 100–200ms | snappy ease-out |
| Calm | slow, flowing | 500–1000ms | sine |
| Confidence | direct, decisive | 200–400ms | strong ease-out |

Springs vs easing: springs for physical/interruptible interactions (drag,
toggle, sheet); easing curves for orchestrated sequences and anything that
must land on a beat. Bouncy defaults read as toy-like in serious UI.

## Primitives (build these once, reuse everywhere)

- **Fade + rise** — default entrance: opacity 0→1, translateY 8–26px→0,
  ease-out. The workhorse; stagger groups 60–90ms.
- **Draw** — SVG paths via stroke-dasharray/offset; the argument of a chart
  or diagram becomes its animation order.
- **Sweep** — bars/areas grow along their meaning axis via clip-path.
- **Count-up** — a hero number counts to its value once, eased, 1–1.5s.
- **Morph/continuity** — FLIP or View Transitions for element-to-element
  identity (card → detail, button → dialog).
- **Ambient** — slow drift/twinkle at 10–20% amplitude, paused off-screen,
  never looping foreground content.

Choreography: lead with the hero (largest displacement, most interesting
curve), supporting elements subtler in every dimension, shared spatial
origin (mixed entrance directions read as chaos), 100–200ms stillness after
a sequence resolves before anything else moves.

## Performance: compositor or it doesn't ship

Browsers render layout → paint → composite. `transform` and `opacity` run
compositor-only (GPU); animating anything that re-runs layout or paint
(width, height, top, left, margin, padding, box-shadow, filter,
background-position) stutters on the main thread.

- Position/size → `transform: translate()/scale()`; true size changes via
  **FLIP** (measure First and Last, apply the Inverting transform, Play it
  back to identity — DOM lands in real layout, motion is pure compositor).
- Shadow "animation" → pre-render the blurred shadow on a pseudo-element,
  animate its opacity.
- `height: auto` reveals → grid-template-rows 0fr→1fr, or FLIP.
- Batch all layout reads (getBoundingClientRect) before any writes — read/
  write interleaving forces synchronous reflow per iteration.
- Scroll-linked motion: passive listeners + rAF, or CSS
  `animation-timeline: scroll()` where supported (always with a static
  fallback).
- Test at 4× CPU throttle; a 60fps animation on a dev machine is a 20fps
  animation on the audience's laptop.

## Reduced motion: tier, don't nuke

- **Tier 1 — remove**: parallax, large-area translates, zoom/scale of large
  elements, 3D spin, auto-playing carousels/marquees, scroll-jacking,
  pinned scenes. These trigger vestibular responses.
- **Tier 2 — soften**: keep the *fact* of the transition, strip the
  displacement: a 600ms slide becomes a ≤200ms cross-fade.
- **Tier 3 — keep**: opacity fades, color/background transitions, focus
  rings, loading indicators, and motion essential to meaning.

Implementation: a global `prefers-reduced-motion` media-query backstop plus
intentional per-surface overrides so Tier 3 survives. In JS, check
`matchMedia('(prefers-reduced-motion: reduce)')` before wiring observers,
and render the complete final frame immediately. Every animated surface
must have a finished static state — screenshots, printing, and no-JS
readers all see the complete design.
