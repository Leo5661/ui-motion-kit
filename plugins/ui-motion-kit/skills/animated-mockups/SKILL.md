---
name: animated-mockups
description: Make screen mockups that animate, so motion is designed and reviewed together with layout before any app code is written. Builds HTML mock screens that share one animation stylesheet and loop their entrance choreography every 7–9 seconds, with dark and light versions. Use when designing new screens or a redesign, when the user wants to see how screens will feel, or wants motion on a design canvas or prototype.
---

# Animated mockups

Static mockups hide the most important part of how an app feels. Design screens **with their motion**: every mock
plays its entrance on a loop so the team reviews layout and motion together. The approved choreography is then built
once in the app with the same names.

Mockups are plain HTML/CSS (works anywhere: a browser, a design canvas that renders HTML, a shared page). They are
not the app; they are a precise spec of it.

## Workflow

1. **Shared animation file first** (`motion.css` or equivalent) containing:
   - CSS variables for the motion tokens from `motion-system` (durations, stagger; springs approximated with
     `linear()` easing or a cubic-bezier close to each spring).
   - Keyframes and utility classes for the presets: `.rise`, `.slide`, `.pop`, `.fade`, each reading a `--i` index
     for stagger (`animation-delay: calc(var(--i) * var(--stagger))`).
   - Keyframes for the chosen signature effects: odometer roll, chevron trail, light sweep, ring/bar fill, shimmer,
     success check draw.
   - A **loop wrapper**: the whole screen's choreography restarts every 7–9 s (e.g. animation with a long idle tail,
     or a tiny script that toggles a class). Everything resets cleanly — no jumps.
   - `@media (prefers-reduced-motion: reduce)` turning loops off.
2. **One frame per screen** at the target device size (e.g. 390×844 for phones), using design tokens as CSS
   variables (see `design-tokens`), real-looking content, and the shared file. No per-screen keyframes.
3. **Prove one screen**, get approval on its motion, then do the rest.
4. **Dark + light**: each screen gets a light copy driven by the same tokens; when a dark screen changes, update its
   light copy.
5. **Flows**: lay screens out in flow order (row per flow) and link taps between them where the viewer supports it.
6. **Hand-off note** per screen: which blocks use which preset and index, which signature effects, and any
   interaction that isn't visible in the loop (press, drag, error).

## Content rules

- Realistic content (names, amounts, dates) — never lorem ipsum; it changes how motion reads.
- Placeholders: generated avatars or initials, icon-on-gradient tiles for places/items. Don't fake photos of real
  people or places unless the user supplies them.
- Numbers that will roll in the app should roll in the mock.

## Checks before showing

- Open every mock and watch at least two loops: nothing jumps at the reset, stagger reads top-to-bottom, only one
  attention effect per screen.
- Text contrast passes in both modes.
- The motion uses only shared classes; grep for stray `@keyframes` in screen files.
