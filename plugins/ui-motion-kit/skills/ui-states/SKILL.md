---
name: ui-states
description: Design every screen's non-happy states — loading (skeletons), empty, error, offline, partial, success and "coming soon" — with consistent motion and copy, on any platform. Use when building or reviewing a screen, list or data-driven view, when the user mentions loading spinners, blank screens, error handling in the UI, empty lists, or unfinished features to show as disabled.
---

# UI states

Most of an app's time is spent in states the mockups forgot. Every data-driven screen must design all of these, using
the shared motion tokens (`motion-system`) and components (`micro-interactions`).

## The states

| State | Show | Motion |
|---|---|---|
| **Loading (first load)** | skeleton that matches the final layout | shimmer ~1.2 s loop; content replaces it with a `fade`, then the normal `rise` cascade only on first load |
| **Refreshing** | keep current content; pull-to-refresh or small inline indicator | changed values roll/highlight; never blank the screen |
| **Empty** | friendly illustration/icon, one line saying what goes here, one primary action | illustration `pop`, text `rise`; optional gentle idle float |
| **Error (load failed)** | what happened in plain words, a Retry button, keep any cached content visible | calm `fade`; no shake for load errors |
| **Error (user input)** | message next to the field, field in error colour | small shake + error haptic once |
| **Offline** | banner stating it, cached content still usable, queued actions marked | banner `rise` from top; disappears with `fade` when back |
| **Partial** | show what loaded; mark sections that failed with inline retry | per-section skeleton → content |
| **Success** | confirmation of the result, next step | success check + `pop` + haptic; auto-continue only if obvious |
| **Coming soon** | disabled row/button with a small "SOON" tag, reduced opacity | none; not pressable; screen reader says "coming soon" |
| **Permission needed** | why it's needed, button to ask or to open settings; re-check when returning to the app | banner `rise` |

## Rules

- Never a full-screen spinner for data that has a known layout — use a skeleton.
- Spinners only inside buttons for short actions; the button keeps its size and is disabled while busy.
- Errors say what to do next. Avoid codes and blame; offer Retry or a support link.
- Keep the last good content on refresh failures; show a small inline error instead of replacing the screen.
- Optimistic updates for quick actions (toggles, likes): change immediately, roll back with a short message on failure.
- Every state works in light and dark and with reduce-motion.

## Review checklist for a screen

For each data source on the screen, answer: what shows while loading, when empty, on failure, when offline, after
success? If any answer is "nothing" or "a spinner", design it.
