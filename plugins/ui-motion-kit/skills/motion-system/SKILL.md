---
name: motion-system
description: Set up and apply one consistent motion system (springs, durations, stagger, entrance presets, signature effects) across every screen of an app or site, on any platform or UI library. Use when designing or building screens that should feel premium and alive, when the user asks for animations, transitions, "make it feel smooth", motion design, or when animations in a project are inconsistent or one-off.
---

# Motion system

Good motion comes from **a few rules applied everywhere**, not from clever one-off animations. Define the system
first, prove it on one screen, then use only the system on every other screen.

Platform and library agnostic: the rules are expressed as intent + numbers. Map them to the project's stack with
`references/platform-mapping.md`. The full pattern catalogue is in `references/patterns.md`.

## Workflow

1. **Find the stack.** Check the project (package files, imports) for the platform and the animation tool already in
   use. Reuse it; add a new animation library only if nothing suitable exists, and say so.
2. **Write the motion tokens** next to colour and spacing tokens (see below). Same names in design and in code.
3. **Write the four entrance presets** as small helpers, each taking an index for stagger.
4. **Pick 3–5 signature effects** that suit the brand (see below) and build each once as a reusable component.
5. **Prove it on one screen.** Apply presets + signature effects to the most important screen and show the user.
   Get approval before touching the rest. This step is what keeps every later screen consistent.
6. **Roll out.** Every new screen uses only tokens, presets and signature components. No hand-tuned numbers in screens.
7. **Check** against the rules at the end of this file.

## 1. Motion tokens

| Token | Intent | Spring (damping / stiffness / mass) | Fallback easing |
|---|---|---|---|
| `spring.snappy` | buttons, toggles, chips, press feedback | 18 / 320 / 0.6 — settles ~150 ms, no visible overshoot | ease-out, 160 ms |
| `spring.smooth` | cards, sheets, panels, layout changes | 22 / 180 / 1 — ~300 ms, no overshoot | ease-out, 280 ms |
| `spring.bouncy` | success moments only | 11 / 160 / 0.9 — clear overshoot, ~450 ms | back-out, 420 ms |
| `spring.hero` | shared-element / screen-to-screen | 26 / 140 / 1 — slow, steady | ease-in-out, 380 ms |

Durations (for non-spring things like fades, colour): `instant 90`, `fast 160`, `base 240`, `slow 380`, `story 700` ms.
`stagger 40–50 ms` between items entering in sequence (cap the total cascade at ~400 ms; items past ~8 share the last delay).
`pressScale 0.96` for anything tappable.

Spring numbers are in the common damping/stiffness/mass model. If the platform uses response + damping ratio
(SwiftUI, Compose) or duration + bounce, use the conversion table in `references/platform-mapping.md`.

## 2. Entrance presets (the only ways content appears)

- `rise(i)` — fade 0→1 + translateY 12–16 px→0, `spring.smooth`, delay `i × stagger`. **Default for content blocks.**
- `slide(i)` — fade + translateX from the trailing edge (24 px), `spring.smooth`. Pushed panels, list rows.
- `pop(i)` — scale 0.6→1 + fade, `spring.bouncy`. Badges, success marks, the main action button.
- `fade(i)` — opacity only, `duration.base`. Backgrounds, scrims, overlays.

Give each screen's blocks indexes top to bottom so the screen **builds itself in a quick cascade**. Entrances play
**once** on mount, never again on re-render or on returning to a cached screen.

## 3. Signature effects (pick 3–5, reuse everywhere)

- **Rolling odometer numbers** for key figures (tabular/monospace digits; each digit column rolls).
- **Chevron trail** on the main call-to-action: three chevrons lighting up left→right on a ~1.4 s loop.
- **Light sweep**: a soft diagonal highlight crossing the primary button every few seconds.
- **Filling progress**: rings and bars animate from 0 to value when they come into view.
- **Press feedback**: scale to `pressScale` on press-in with `spring.snappy`, plus a light haptic where available.
- **Success pop**: check mark draws + `pop` + success haptic.
- Others in `references/patterns.md` (shimmer skeletons, count-up, pulse dot, confetti burst, tab indicator…).

Signature effects are what make an app recognisable. Use the same ones on every screen; don't invent new ones per screen.

## 4. Design stage vs build stage

- **Design (mockups):** one shared animation stylesheet/spec imported by every mock screen; each screen's entrance
  **loops every 7–9 s** so motion is reviewed together with layout. See the `animated-mockups` skill.
- **Build:** the same choreography, same names, plays **once** on mount.

## 5. Rules (check before you finish)

- Animate only **transform and opacity** (and colour where cheap). Never animate layout properties per frame.
- **60 fps or better** on a mid-range device; run animations on the UI/compositor thread where the platform allows.
- **Reduce motion**: when the OS setting is on, turn off loops, parallax and bounces; keep short plain fades.
- Motion **explains what changed** (where something came from, where it went). It never blocks input or delays a tap;
  interactions are interruptible.
- **Only success moments are playful.** Errors are short and calm (a small shake at most); everything else is smooth.
- No numbers hard-coded in screens: tokens and presets only.
- Exits are faster than entrances (~70% of the duration).
- Long lists: stagger only the first screenful.

## Output when asked to "add animations" to an existing project

1. Short summary of the stack and the animation tool you'll use.
2. The tokens + presets file(s).
3. The signature components.
4. One screen converted, then pause for approval (unless the user said to do everything).
5. A checklist of the rules above with pass/fail.
