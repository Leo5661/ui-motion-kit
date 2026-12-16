# Motion pattern library

Every pattern uses the tokens from SKILL.md. Format: **when** · **spec** · **avoid**.

## Navigation and screens

- **Push (forward navigation)** · new screen `slide` in from trailing edge, old screen shifts 20–30% back and dims
  slightly; `spring.smooth` · don't animate both screens at full distance (feels heavy).
- **Back** · reverse of push, ~70% duration; follow the finger on swipe-back with velocity hand-off.
- **Modal / bottom sheet** · scrim `fade` to ~60% black; sheet translateY from 100% with `spring.smooth`; drag to
  dismiss follows the finger, releases with velocity; dismiss if dragged > 30% or flung · avoid bounce on sheets.
- **Shared element (hero)** · a card's image/title morphs into the next screen's header with `spring.hero` · only one
  shared element per transition.
- **Tab switch** · content crossfade `fast`; tab indicator slides with `spring.snappy`; icon of the new tab `pop`s
  slightly (scale 0.9→1) · don't slide whole tab content sideways.
- **Theme switch (light/dark)** · crossfade colours over `base`; no flash of the wrong theme at launch.

## Content entering

- **Screen cascade** · blocks `rise(i)` top to bottom, stagger 45 ms, cap ~400 ms total.
- **List insert** · new row `slide` in + height expands with `spring.smooth`; neighbours move with layout animation.
- **List remove** · row fades + collapses height, ~70% duration; swipe-to-delete continues the swipe direction.
- **Reorder** · dragged item lifts (scale 1.03, shadow up), others shift with `spring.snappy`.
- **Grid / gallery** · stagger by diagonal (row + column) so it sweeps from a corner.
- **Content update (pull to refresh, new data)** · changed numbers roll (odometer), changed rows briefly highlight
  (background tint fading out over `slow`). Never re-run the whole screen cascade.

## Feedback and micro-interactions

- **Press** · scale to 0.96, `spring.snappy`, release springs back; light haptic on primary actions.
- **Toggle** · thumb slides with `spring.snappy`, track colour crossfades `fast`, haptic selection tick.
- **Checkbox / select** · check mark stroke draws over `fast`, box `pop`s 0.9→1.
- **Success** · check draws + circle `pop` with `spring.bouncy` + success haptic; optional small confetti burst for
  big moments only (completing a payment, finishing onboarding).
- **Error** · horizontal shake 3 cycles, ±6 px, ~300 ms total + error haptic; field border turns error colour.
- **Copy / save confirmation** · small toast `rise` from bottom, auto-hide after ~2 s with `fade`.
- **Like / favourite** · icon `pop` with bouncy + colour fill; a few particles optional.

## Numbers and progress

- **Odometer** · each digit column rolls to its new value, stagger digits 20–30 ms right to left; tabular digits.
- **Count-up** · for first appearance of a big number; ease-out over `slow`–`story`.
- **Progress ring / bar** · fill from 0 when it enters view, `spring.smooth` or ease-out `slow`; for completion, a
  final `pop` on the label.
- **Stepper (onboarding steps)** · active dot widens into a pill with `spring.snappy`.

## Attention (use sparingly — max one per screen)

- **Chevron trail** · three chevrons on the main button light up left→right, ~1.4 s loop.
- **Light sweep** · diagonal highlight crosses primary button every 4–6 s.
- **Pulse dot** · live/active status: ring scales 1→2 while fading, 1.6 s loop.
- **Nudge** · an element the user should notice wiggles once (rotate ±3°) after a few seconds idle; never loops.

## Loading, empty and error states (see `ui-states` skill)

- **Skeleton shimmer** · gradient band moves across placeholders every ~1.2 s; skeleton matches final layout;
  content replaces skeleton with `fade`, not a cascade.
- **Spinner** · only for waits under ~1 s inside a button; the button keeps its size.
- **Empty state** · illustration `pop`s, text `rise`s; optional slow idle loop (float 4 px, 3 s) on the illustration.

## Scroll

- **Collapsing header** · large title shrinks into the nav bar title tied to scroll position (not time-based).
- **Sticky header fade** · header background fades in as content scrolls under it.
- **Reveal on scroll (web/long pages)** · `rise` when an element enters the viewport, once.
- **Parallax** · ≤ 20% offset on hero images only; disabled with reduce-motion.

## Gestures

- Gestures drive animations directly (no delay); on release, hand the finger's velocity to the spring.
- **Rubber band** at edges: resistance increases with distance (≈ distance × 0.55 curve).
- Thresholds: commit on > 30–50% distance **or** a fling above a velocity threshold.

## Celebration and story

- **Big success** (first payment, trip booked): `pop` + bouncy + haptic + optional confetti for ≤ 1.5 s.
- **Onboarding / intro stories**: see `intro-stories` skill (scene timing, hold to pause, skip).

## Anti-patterns

- Different durations/easings on every screen.
- Bounce on everything (bouncy is for success only).
- Animating width/height/top/left per frame.
- Re-running entrance cascades on every re-render or tab return.
- Loops that never stop on screens people stay on (except subtle attention effects, one per screen).
- Motion that delays the user (e.g. waiting for an animation before a tap works).
