# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

(A Tauri desktop app on Windows, macOS and Linux whose interface is a web UI in `apps/web`. The UI refuses to run outside the desktop window.)

## Users

Creators who edit dialogue-heavy footage: interviews, talking-head videos, podcasts and screen demos. The owner uses it, and so do other editors. They work at a desk in long sessions, judging cuts by ear and eye on the timeline.

## Product Purpose

AirWaves Video Editor lets an editor tell an AI what to change, by voice or in writing, and then hear and see each edit in context before keeping it. Agents edit the cut list, AirWaves renders only the affected seconds, and the editor makes the creative calls. Success is a finished cut reached by judging proposals rather than by hand-trimming a timeline.

## Positioning

Edit by conversation with your own AI (Claude Code, Codex, Gemini CLI, or a bring-your-own-key Gemini AI Studio / OpenRouter model), with every edit versioned, non-destructive and reviewable as a before/after.

## Operating Context

- Workspace: conversation and request composer on the left, player in the centre, timeline below, optional transcript rail on the right.
- Review loop: a "For you" queue of judgment calls, keyboard-driven (Space, K, A, S, R, \, arrows, V to talk, M to mark up a frame).
- Library of projects, media import and transcription, skills and learnings, export and shorts.
- Settings include AI providers, models, editable instructions with Improve/Save prompt tools, and model chips on every page (editing model and music model).

## Capabilities and Constraints

- Every existing feature and keyboard shortcut must keep working.
- Native `<select>` is banned by a test; `data-*` attributes used by tests must stay.
- Internal package names (`@scarlet/*`), `SCARLET_*` env vars and the bundle identifier stay as inherited from Scarlet (MIT).
- Stack: React 19, Tailwind 4, Vite, Tauri 2.

## Brand Commitments

- Product name: "AirWaves Video Editor" (short form "AirWaves" in running text).
- Existing app icon in `apps/desktop/src-tauri/icons/`.
- Visual direction delegated to design ("u decide", owner, 2026-11-30).

## Evidence on Hand

README screenshots under `assets/` show the inherited Scarlet workspace. No testimonials, customers or metrics exist; none may be invented.

## Product Principles

1. The footage is the subject; the interface serves judging it.
2. The editor decides; the AI proposes, and every change can be compared and undone.
3. Calm density: show what the current decision needs, keep the rest one step away (the owner finds the left-hand side cluttered).
4. Keyboard first, pointer friendly.
