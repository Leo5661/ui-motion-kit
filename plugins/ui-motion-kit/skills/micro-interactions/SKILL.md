---
name: micro-interactions
description: Design and build the small reusable interactive components that make an app feel premium — pressable with scale + haptic, toggle, chips, rolling odometer numbers, chevron-trail and light-sweep buttons, progress rings, success check, error shake, toasts — on any platform. Use when building buttons, inputs or feedback components, when the user says the UI feels flat, static or cheap, or after the motion-system skill has defined tokens.
---

# Micro-interactions

Build each interaction **once** as a component that reads motion tokens (see `motion-system`), then reuse it.
Screens compose these components; they don't animate things themselves.

## The core set

| Component | Behaviour | Tokens |
|---|---|---|
| **Pressable** | scale to 0.96 on press-in, back on release; optional haptic; works with keyboard/focus | `spring.snappy`, `pressScale` |
| **Primary button** | pressable + optional leading icon well + loading state that keeps the button's size + optional chevron trail / light sweep | snappy; sweep every 4–6 s |
| **Toggle** | thumb slides, track colour crossfades, selection haptic, accessible as a switch | snappy, `duration.fast` |
| **Chip / segmented** | selected background slides between options (one moving indicator, not per-chip fades) | snappy |
| **Odometer number** | digits roll in columns to new values; tabular digits; formats currency/units; announces final value to screen readers | smooth, digit stagger 20–30 ms |
| **Progress ring / bar** | fills from 0 on first view, then animates between values | smooth or `duration.slow` |
| **Success check** | stroke draws, circle pops, success haptic | `duration.fast`, `spring.bouncy` |
| **Error shake** | ±6 px × 3 over ~300 ms + error haptic; never on every keystroke | `duration.base` |
| **Toast** | rises from bottom/top, auto-hides ~2 s, swipe to dismiss, polite live region | smooth, `fade` exit |
| **Skeleton** | shimmer band ~1.2 s loop matching final layout | — |

## Building rules

- Every component has: default, pressed, focused, disabled, loading (where relevant) states. Disabled has no motion.
- Interactions are **interruptible**: pressing again mid-animation retargets the spring, never queues.
- Haptics: light impact on primary presses, selection tick on toggles/chips, success/error notifications on outcomes.
  Never on scroll or every list item.
- Respect reduce-motion: drop loops (sweep, chevrons, shimmer → static), keep state changes as quick fades.
- Accessibility: correct roles (`button`, `switch`, `radio`, `progressbar`), labels, and state; touch targets ≥ 44 pt
  (iOS) / 48 dp (Android) / 24 px minimum on web with comfortable spacing.
- Numbers: animate the visual only; the accessible value is the final number.

## Output

1. A component per row above that the project needs (skip what it won't use).
2. A small showcase screen/page showing every component in every state, in light and dark.
3. A note of any new dependency added and why.
