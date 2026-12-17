# UI Motion Kit

Six platform and library-agnostic skills for Claude that make apps feel premium and consistent.

**[Add it from the Claude directory](https://claude.ai/customize/plugins/id/524a9036-5ac2-41fa-ab75-bbb1d9da0128%40anthropic-plugin-directory?via=directory)**, or see [Install](#install) for Claude Code commands.

<p align="center">
  <img src="assets/cascade.svg" width="300" alt="Screen entrance: blocks rise in a staggered cascade and the action button pops">
  &nbsp;
  <img src="assets/intro-story.svg" width="300" alt="Intro story: segmented progress bars fill while scenes pop and rise in turn">
</p>

## What it can do

Every sample below is built only from the kit's tokens and presets: one spring set, one stagger, four entrance styles.

| | |
|---|---|
| <img src="assets/micro-interactions.svg" width="380" alt="Chevron trail, light sweep and press on a button, a toggle and a segmented control"> | **Micro-interactions** — the main button has a chevron trail, a light sweep and a press scale of 0.96. The toggle and segmented control move on the *snappy* spring. |
| <img src="assets/odometer.svg" width="360" alt="Odometer: digit columns roll to the value"> | **Rolling numbers** — each digit column rolls to its value, right to left, on the *smooth* spring. The chip *pops* in after. |
| <img src="assets/progress.svg" width="360" alt="Progress ring and bar fill, then a success check pops and draws"> | **Progress and success** — the ring and bar fill when they appear. Success is the only playful moment: a *bouncy* pop and a check that draws itself. |
| <img src="assets/ui-states.svg" width="360" alt="Shimmer skeleton replaced by content rising in"> | **UI states** — the skeleton matches the final layout, and content replaces it with a staggered *rise*. Never a full-screen spinner. |

The samples are animated SVGs. With *reduce motion* on, they stop moving.

## The skills

| Skill | What it does |
|---|---|
| `motion-system` | One motion system for every screen: spring tokens, stagger, four entrance presets (rise, slide, pop, fade), signature effects, rules. Includes a pattern library and a per-platform mapping (web, React, React Native, SwiftUI, Compose, Flutter, …). |
| `design-tokens` | Token-based design system with dark + light themes before any screen is styled. |
| `micro-interactions` | Reusable pressable, toggle, chips, odometer numbers, chevron-trail / light-sweep buttons, progress rings, success check, error shake, toasts. |
| `animated-mockups` | HTML mock screens that share one animation stylesheet and loop their entrance every 7–9 s, so motion is reviewed with layout. |
| `intro-stories` | Auto-playing onboarding / feature intros: short scenes, progress bars, hold to pause, skip, one final action. |
| `ui-states` | Loading skeletons, empty, error, offline, partial, success and "coming soon" states with consistent motion. |

They work together: `design-tokens` → `motion-system` → `micro-interactions` → `animated-mockups` → build screens,
checking each with `ui-states`. Each also works alone.

## Example prompts

| Ask | Skill | You get |
|---|---|---|
| "Add animations to this app, it feels flat." | `motion-system` | A motion tokens file, `rise / slide / pop / fade` helpers in your stack's animation library, one key screen converted, and a pass/fail checklist. Then it waits for your OK before the rest. |
| "Set up a design system with dark and light mode." | `design-tokens` | An audit of hard-coded colours, a raw palette plus semantic tokens with dark and light values, a type scale, spacing, radius, a theme provider and a reference page. |
| "Make our buttons and toggles feel premium." | `micro-interactions` | Pressable, button, toggle, chips, odometer, progress, success check, error shake and toast components, plus a showcase screen of every state. |
| "Mock up the checkout flow so we can see how it moves." | `animated-mockups` | One shared animation stylesheet and HTML mock screens that loop their entrance every 7–9 s, with dark and light copies. |
| "Build onboarding that shows the three main features." | `intro-stories` | Three to five auto-playing scenes with segmented progress, tap to go forward or back, hold to pause, skip, and one final action. |
| "This list just shows a spinner — fix the states." | `ui-states` | Skeleton, empty, error, offline, partial and success states for each data source on the screen. |

A typical first output from `motion-system` (shown here for a web app using CSS):

```css
:root {
  --spring-smooth: linear(0, 0.42 12%, 0.82 26%, 0.97 40%, 1.01 55%, 1);
  --spring-bouncy: cubic-bezier(.34, 1.56, .64, 1);
  --stagger: 45ms;
  --press-scale: .96;
}
.rise { animation: rise 480ms var(--spring-smooth) both; animation-delay: calc(var(--i) * var(--stagger)); }
@keyframes rise { from { opacity: 0; transform: translateY(14px); } }
@media (prefers-reduced-motion: reduce) { .rise { animation: fade 160ms both; } }
```

The same names become `rise(i)` helpers in Reanimated, Framer Motion, SwiftUI, Compose or Flutter.

## Install

### Claude directory (Claude apps, Cowork and Claude Code)

Open [UI Motion Kit in the Claude directory](https://claude.ai/customize/plugins/id/524a9036-5ac2-41fa-ab75-bbb1d9da0128%40anthropic-plugin-directory?via=directory) and select **Add**.

### Claude Code (plugin marketplace)

From your terminal:

```bash
claude plugin marketplace add Leo5661/ui-motion-kit
claude plugin install ui-motion-kit@ui-motion-kit
```

Or inside a Claude Code session:

```
/plugin marketplace add Leo5661/ui-motion-kit
/plugin install ui-motion-kit@ui-motion-kit
```

### Claude Code (just the skills, no plugin)

Copy the folders in `plugins/ui-motion-kit/skills/` into `~/.claude/skills/` (all projects) or `.claude/skills/`
in one project.

### Claude apps (claude.ai / desktop)

Zip one skill folder (for example `motion-system/`, with `SKILL.md` at its top level) and upload it under
Settings → Capabilities → Skills. Repeat for each skill you want.

## Use

Just ask naturally, e.g. "add animations to this app", "set up a design system with dark and light mode",
"make onboarding that shows the features", "design the empty and loading states for this screen". Claude picks the
matching skill. In Claude Code you can also call one directly, e.g. `/ui-motion-kit:motion-system`.

Start every project with: *"Show me one screen with the full motion kit first."* Agreeing on one screen keeps every
later screen consistent.

## Updating

Auto-update is off by default. To get the latest version:

```bash
claude plugin marketplace update ui-motion-kit
claude plugin update ui-motion-kit@ui-motion-kit
```

## License

MIT — see [LICENSE](LICENSE).
