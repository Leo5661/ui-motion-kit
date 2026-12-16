---
name: design-tokens
description: Build a token-based design system (colour, type, spacing, radius, elevation, motion) with light and dark themes before styling screens, on any platform. Use when starting a UI redesign, when a project has hard-coded colours or inconsistent spacing, when adding dark/light mode, or when the user asks for a design system, theme, or tokens.
---

# Design tokens

Screens should never contain raw hex values, pixel numbers or easing curves. They use **named tokens**. Tokens are
defined once, have a dark and light value where needed, and carry the same names in design files and in code.

## Workflow

1. **Audit** what exists: colours, fonts, radii, spacing and shadows in use (grep the codebase). List duplicates and
   near-duplicates.
2. **Raw palette** — the brand ramps (e.g. `neutral 0–900`, `brand 50–900`, `accent 50–900`) plus semantic ramps
   (success, warning, danger, info). Nothing in screens uses the raw palette directly.
3. **Semantic tokens** — what screens use, each with dark + light values:
   - surfaces: `background`, `surface`, `surfaceRaised`, `surfacePressed`, `scrim`
   - strokes: `stroke`, `strokeStrong`
   - text: `text`, `textSecondary`, `textTertiary`, `textDisabled`, `textOnAction`, `textInverse`
   - actions: `action`, `actionSoft`, `accent` (e.g. AI/secondary)
   - status: `positive`, `negative`, `warning`, `info` (keep "money/danger" colours distinct from button colours)
4. **Type scale** — named variants (`display`, `titleL/M/S`, `bodyL`, `body`, `bodyStrong`, `label`, `caption`,
   `overline`, `number`) with size, line height, weight, letter spacing. A tabular/mono variant for numbers.
5. **Spacing** — a 4 pt scale (`space[1]=4 … space[10]=64`). **Radius** — `sm, md, lg, xl, pill`. **Elevation** —
   2–4 named levels (in dark mode, raise by lighter surface rather than shadow).
6. **Motion** — tokens from the `motion-system` skill.
7. **Theme provider** — one way for screens to read the current theme; theme preference `dark | light | system`
   stored on device; no flash of the wrong theme at launch.
8. **Reference page** — render every token (swatches in both modes, type specimens, spacing ruler) so people can check.

## Light-mode rules that are easy to miss

- Brand fill on buttons can stay the same in both modes; **text/icon accents need deeper shades on light**
  to pass contrast.
- Text on bright accent fills stays dark in both modes.
- Glass/frosted surfaces become white frosted glass over a light scrim.
- Logos, avatars and illustrations usually stay the same in both modes.
- Every time a dark screen changes, its light version needs the same change.

## Checks

- Contrast: body text ≥ 4.5:1, large text and icons ≥ 3:1, in **both** modes.
- No raw hex / px in screen code (grep for `#` colours and numeric font sizes outside the token files).
- Token names are about **role**, not colour (`negative`, not `red`).
- Dark mode is designed, not inverted: surfaces get lighter as they rise.
