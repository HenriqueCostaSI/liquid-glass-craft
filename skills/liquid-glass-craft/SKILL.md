---
name: liquid-glass-craft
description: Use when building, restyling, or reviewing translucent "liquid glass" / refractive UI controls (tabs, docks, switches, sliders, media players, popovers, dialogs). Prevents glassmorphism slop by enforcing a surface budget, one physical verb per control, legibility, idle pause, and CSS fallbacks. Pairs with ui-craft.
user-invocable: true
---

# Liquid Glass Craft

Glass is an optical material for floating controls, not a wallpaper for every box.
Every translucent surface must earn its cost by separating a control plane from
the content underneath it. If the user cannot tell why it is glass, make it solid.

## Phase 1: Surface Budget & Stack (before any code)

Write 4 short lines before writing UI:

1. **Backdrop:** what sits behind the glass (artwork, photography, canvas, warm/dark
   surface). Glass on a flat solid gray looks broken.
2. **Glass plane (allowed):** list the exact floating controls using glass (at most
   one layer deep — e.g. tab lens, dock, media control, popover).
3. **Solid plane (forbidden):** explicitly keep tables, long text, dense charts,
   and multi-field forms on opaque surfaces.
4. **Stack route:**
   - **React 19 + Tailwind v4 + `@/` alias:** install/copy `bilalgursen/liquid-glass`
     via shadcn CLI (`https://liquidglass.onemorethink.dev/r/liquid-glass.json`) or
     consult `https://liquidglass.onemorethink.dev/llms.txt`. Do not hand-roll WebGL
     refraction shaders from scratch.
   - **Other stacks (Flutter, SolidJS, Tauri, plain CSS):** keep the exact same optical
     and motion rules using native primitives (layered blur/tint, specular hairline,
     spring curve).

## Phase 2: Build rules

- **One physical verb per control.** Match motion to interaction, not decoration:
  - *Press* (buttons): subtle swell/compression under pointer, instant release.
  - *Travel* (segmented tabs): single sliding lens that stretches with velocity.
  - *Drag* (switches, sliders, slide-to-confirm): spring-linked thumb that snaps back
    if released early.
  - *Merge* (async action buttons): calm state morph between pending and settled.
  - *Layer* (popovers, dialogs, frames): quiet blur/dim separation over the content.
- **No glass-on-glass nesting.** Never stack two blurred/refracting containers inside
  each other. Inside a glass frame, use space, typography, or subtle opaque dividers.
- **Optical legibility first.** Text and icons over a moving lens must stay sharp with
  contrast >= 4.5:1 across all backdrop states (light highlights and dark shadows).
  Use crisp specular edges (1px inner hairline), never neon halos or purple glow.
- **Idle & GPU discipline.** Optical shaders/loops pause completely when nothing is
  moving or offscreen. Limit simultaneously active glass lenses on mobile/low-power GPUs.
- **Mandatory fallbacks & accessibility.**
  - `prefers-reduced-motion: reduce`: remove spring travel/stretch; keep clean static
    state indicator.
  - No WebGL2 / weak GPU: fall back to a readable translucent CSS surface (high-opacity
    tint + thin border) with zero broken layout.
  - Keyboard and ARIA stay intact (single tab stop for tabs, arrow navigation, visible
    focus ring, hit targets >= 40px).
- **Avoid glassmorphism slop:** no rainbow aurora blobs added just to "show the blur",
  no default `#6366f1`/`#8b5cf6` tint, no floating glass cards on every data widget,
  no ambient pulsing or looping shimmer on idle controls.

## Phase 3: Review (before saying done)

Inspect the rendered result (light and dark backdrops, idle and mid-interaction,
plus `prefers-reduced-motion`) and check every row:

| Check | Fails when |
|---|---|
| Surface budget | glass used on tables, dense data grids, forms, or body text |
| Nesting | glass container inside another glass container |
| Verb match | animation exists without user input or state change |
| Legibility | text drops below 4.5:1 over bright/busy backdrop regions |
| Rest state | shader/animation keeps consuming CPU/GPU while idle |
| Fallback | broken or unreadable with reduced motion or no WebGL2 |
| Backdrop fit | blur sits over a flat plain background with nothing to refract |
| Tint discipline | neon glow, rainbow blobs, or purposeless purple accent |

Finish with three one-line answers in the reply:
1. Does glass genuinely separate controls from content here?
2. Is every moving element tied to a single physical verb?
3. Does the screen still look crisp with WebGL and motion turned off?

If any answer is no, replace that surface with a solid token before finishing.

## Review mode

When asked only to review existing glass UI: run Phase 3 and report one line per
failure as `file:line - smell - fix`. Change nothing unless asked.
