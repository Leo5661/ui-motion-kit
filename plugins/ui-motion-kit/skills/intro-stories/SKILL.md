---
name: intro-stories
description: Design and build auto-playing intro stories — onboarding, feature intros, "what's new" and first-time explainers — made of short animated scenes with progress bars, hold to pause, tap to skip ahead, and a clear final action, on any platform. Use when the user wants onboarding, a feature introduction, a first-run tour, a splash-to-onboarding flow, or an explainer that teaches a feature in seconds.
---

# Intro stories

A feature intro should **show, not tell**: a handful of short animated scenes that play on their own, like a story,
and end in one clear action. People skim; motion carries the meaning.

## Structure

- **3–5 scenes**, 3–5 s each, total ≤ 20–25 s. One idea per scene, max ~8 words of headline + optional short line.
- Each scene: a **visual that acts out the idea** (the real UI in miniature doing the thing: a bill splitting, a
  vote filling, a route drawing) + headline `rise`s after the visual starts.
- Last scene ends on the **primary action** (e.g. "Start planning") plus a quieter secondary ("Not now").
- Show only once per user (store a "seen" flag — on the server if users switch devices), with a way to replay it
  from settings or help.

## Controls

- Segmented **progress bars** at the top, one per scene, filling over the scene's duration.
- **Tap right / left** → next / previous scene. **Hold** → pause (bars and animations freeze); release → resume.
  A long press must never also count as a tap.
- **Skip** always visible. Swipe down or back closes it.
- Reduce motion: no auto-advance; scenes become static cards with Next buttons.
- Accessible: each scene's text is announced; controls have labels; auto-advance pauses while a screen reader is on.

## Motion within a scene

- Scene enter: visual `fade` + slight scale 0.98→1, then content `rise(i)` cascade (motion-system tokens).
- Keep one "hero" motion per scene (the thing that teaches) and make everything else quiet.
- Scene exit: quick crossfade (`duration.fast`); don't slide whole scenes sideways unless the user is swiping.
- The last scene's action button gets the chevron trail or light sweep — the only attention effect in the story.

## Build notes

- Drive progress from one clock per scene so pause/resume affects bars and scene animations together.
- Preload the next scene's assets; never show a spinner inside a story.
- Track: started, each scene reached, skipped (at which scene), completed, action tapped — to tune scene count.
- Mock it first with `animated-mockups` as a single looping board of the whole story.
