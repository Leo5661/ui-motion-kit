# Mapping the system to a stack

Use what the project already has. These are starting points, not requirements.

| Stack | Springs / presets | Layout & list animation | Reduce motion | Haptics |
|---|---|---|---|---|
| Web (plain CSS) | CSS transitions/keyframes; springs via `linear()` easing generated from spring values | View Transitions API, FLIP | `prefers-reduced-motion` media query | Vibration API (Android only) |
| React (web) | Framer Motion / Motion (`spring` with stiffness/damping/mass) | `layout` prop, `AnimatePresence` | `useReducedMotion` | — |
| Vue / Svelte | built-in transitions + a spring helper (e.g. Svelte `spring`) | `TransitionGroup` / `animate:flip` | media query | — |
| GSAP (any web) | timelines; `elastic`/`back` for bouncy | Flip plugin | `gsap.matchMedia` | — |
| React Native / Expo | Reanimated (`withSpring`, entering presets like `FadeInDown.springify()`) | Layout animations (`LinearTransition`) | `useReducedMotion` | expo-haptics / react-native-haptic-feedback |
| SwiftUI | `.spring(response:dampingFraction:)`, `.transition`, `matchedGeometryEffect` | `withAnimation` + implicit layout | `@Environment(\.accessibilityReduceMotion)` | `UIImpactFeedbackGenerator` / `.sensoryFeedback` |
| UIKit | `UIViewPropertyAnimator` with `UISpringTimingParameters` | collection view diffable animations | `UIAccessibility.isReduceMotionEnabled` | feedback generators |
| Jetpack Compose | `spring(dampingRatio, stiffness)`, `AnimatedVisibility` | `animateItem()` in lazy lists | `Settings.Global.ANIMATOR_DURATION_SCALE` | `HapticFeedback` / `View.performHapticFeedback` |
| Flutter | `SpringSimulation`, `AnimationController`, `flutter_animate` | `AnimatedList`, `Hero` | `MediaQuery.disableAnimations` | `HapticFeedback` |
| Unity / games UI | DOTween / LeanTween | — | own setting | platform plugin |

## Converting spring numbers

The tokens use damping / stiffness / mass. Approximate conversions:

- dampingRatio = damping / (2 × √(stiffness × mass))
- response (period, seconds) ≈ 2π × √(mass / stiffness)

| Token | dampingRatio | response |
|---|---|---|
| snappy 18/320/0.6 | ≈ 0.65 | ≈ 0.27 s |
| smooth 22/180/1 | ≈ 0.82 | ≈ 0.47 s |
| bouncy 11/160/0.9 | ≈ 0.46 | ≈ 0.47 s |
| hero 26/140/1 | ≈ 1.1 (no overshoot) | ≈ 0.53 s |

Tune by feel after converting: snappy must feel instant, smooth must not overshoot visibly, bouncy must visibly
overshoot once.
