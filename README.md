# UI Motion Kit

Six platform- and library-agnostic skills for Claude that make apps feel premium and consistent:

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

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add <github-user>/ui-motion-kit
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
