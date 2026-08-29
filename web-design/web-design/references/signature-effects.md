# Signature Effects — generative, ASCII, and WebGL moments

The signature element is the ONE thing a page is remembered by. These are
the high-craft options for when the brief earns something generative or
technical. Pick by brand fit, not novelty; a signature that could appear on
any site is not a signature.

## ASCII / character-based scenes

Motion rendered entirely with text characters — lightweight, distinctive,
and native to terminal/hacker/retro aesthetics.

- **Brightness ramp**: map luminance 0..1 to characters ordered dark→light
  (short ramp: ` .:-=+*#%@`). Index = `round(lum * (ramp.length - 1))`.
- **Cell aspect correction** (the #1 gotcha): monospace cells are ~2× taller
  than wide — sample fewer rows than columns (`rows ≈ cols * imgAspect *
  0.5`) or output stretches vertically.
- **Generative fields**: stack 3–4 sines (plasma) or seeded noise; layer
  parallax ridgelines for landscape scenes; deterministic seeds (mulberry32
  or similar) so a frame is reproducible.
- **Rendering**: `<pre>` + textContent up to ~120×60 chars at 24fps; canvas
  `fillText` for per-character color or bigger grids. Pre-render static
  layers to offscreen canvases; per-frame work should be drawImage +
  the few dynamic elements.
- **Discipline**: throttle to 12–24fps for the retro feel (also cheaper);
  pause off-screen via IntersectionObserver; reduced motion renders one
  composed static frame.

## Generative canvas (non-ASCII)

- Particle drift, paw-print/footstep trails, constellation twinkles,
  flowing lines: same rules — seeded determinism, pre-rendered static
  layers, capped frame rate, off-screen pause, static reduced-motion frame.
- Cursor parallax: lerp toward the target (`pos += (target - pos) * 0.04`)
  — never bind motion 1:1 to pointer events.
- Mask edges (radial/linear gradients) so the effect sits *behind* content;
  a scrim under text keeps contrast honest.

## WebGL / shader moments

Small always-on visuals (orbs, iridescent surfaces, animated identity
marks) inside a normal page:

- **One context, many instances**: a single shared WebGL context drawing
  into multiple placements outlives the ~8–16 context browser cap.
  One `requestAnimationFrame` loop total.
- **Cost = fragment shader × pixels**: cap devicePixelRatio at 1.5–2, size
  the canvas to the element (not the viewport), and let shader complexity
  decide resolution.
- Pause when off-screen; stop entirely (show the fallback) on
  `webglcontextlost`.
- **The fallback is a production surface**: a static image/gradient render
  of the same visual, shipped alongside — machines without hardware
  acceleration, reduced-motion users, and SSR all see it. Design the
  fallback first; the shader upgrades it.

## Three.js ASCII hybrid

`AsciiEffect` wraps a renderer and renders any 3D scene as characters —
`effect.render(scene, camera)` instead of the renderer's. Strong for
retro-tech brands wanting depth without breaking the character aesthetic.

## Placement rules (all effect types)

- Behind or beside content, never between the reader and the first
  paragraph. z-index below text, pointer-events none.
- The effect earns the hero; secondary sections get echoes at most (a
  motif reference, not a second full scene).
- Budget: the signature moment gets the page's entire "wow" budget —
  everything else stays disciplined. Two signatures compete; the page
  loses.
