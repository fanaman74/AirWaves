---
version: 1
slug: "apps-web-src-pages-simpleworkspace-tsx"
primary_target: "apps/web/src/pages/SimpleWorkspace.tsx"
related_targets: ["apps/web/src/pages/ProjectsPage.tsx","apps/web/src/pages/SettingsPage.tsx"]
---

# Surface: AirWaves Video Editor app shell (workspace, library, settings, model chips)

Mode: operate. Audience: creators editing dialogue-heavy video with an AI, long desk sessions, often in a dim room judging picture and sound. Task: ask for edits, judge them on the timeline, keep or reject. Owner's complaint: the left-hand side (chat) looks cluttered. Owner delegated the look ("u decide", 2026-11-30); the direction round was delegated, not shown.

Constraints: AGENTS.md (interface mostly black, white and grey; colour only for branding, voice and status; ambient light, motion moments, layouts and labels of the chat, card and timeline are the editor's and are test-checked). Labels, shortcuts, behaviour and data-* attributes stay; no native select.

## Direction contract

THESIS: The workspace reads like a cassette J-card: a ruled track list beside the tape. It refuses the category default of stacked grey filled bands and equal-weight text.

OWN-WORLD: Black ground, one lifted graphite panel, hairline rules instead of filled boxes. Spine voice: condensed, tracked capitals for labels and names (Bahnschrift / Avenir Next Condensed). Durations right-aligned in tabular numerals like track times. Colour stays monochrome; AirWaves violet is the one brand stripe; amber and red keep their status jobs.

STORY: The editor sees their requests as a clean track list: their words first, the result second, times at the right edge. What needs them (For you, amber) stands out because nothing else competes.

FIRST VIEWPORT: Left rail (chat, 380-480px): spine header with back, project name in spine capitals, Media/Export/History/⋯; requests as ruled rows with no fill; reply muted; made sentence bright with its link; message box at the foot. Centre: the player at full stage; edit card; timeline. Top right: model chips as J-card labels (spine label + value).

FORM: Candidate 7 of 7 grounded (cassette J-card / tape inlay), assigned by the roll. seed:943a1486cc1b2770. Raises from declined challengers: rank by weight and case, not many sizes (timetable rack); tabular numerals for every time and count (datamatics); the accent spent rarely and only with meaning (monochrome canon); settings navigation shows where you are (manual tab rail).

SIGNATURE: The spine: a violet tri-band stripe and condensed-caps title on the rail header, splash and chips; the track-list rule rhythm in the chat.
