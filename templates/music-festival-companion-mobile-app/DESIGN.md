---
name: "Music Festival Companion Mobile App"
colors:
  midnight_stage: "#0B091A"
  amplifier_plum: "#16132B"
  border_violet: "#2A254B"
  acid_lime: "#C8FF2E"
  hot_coral: "#FF4D6D"
  stage_cyan: "#38BDF8"
  pure_chalk: "#F8FAFC"
  lavender_fog: "#A5A3C2"
typography:
  festival_wordmark_stage_headers_headliner_names: { family: "Syne", weights: [600, 700, 800] }
  body_ui_artist_bios_filters: { family: "Inter", weights: [400, 500, 600, 700] }
  set_timestamps_walking_etas_live_countdown: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "True 3-breakpoint responsive layout: <768px full-viewport mobile shell with sticky top day/stage strip and 64px fixed bottom tab bar (>=44px tap targets); >=768px persistent 240px left navigation rail + spacious two-column schedule-and-inspector desktop workspace."
radius: "12px tactile artist cards, 16px bottom sheets/drawers, and 999px filter pills."
---

# Music Festival Companion Mobile App — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Midnight Stage** `#0B091A` — Primary full-bleed app canvas background
- **Amplifier Plum** `#16132B` — Elevated artist cards, schedule blocks, and bottom sheet surfaces
- **Border Violet** `#2A254B` — 1px dividers, inactive chips, and timetable grid lines
- **Acid Lime** `#C8FF2E` — Primary action accent, active tab highlight, saved My Lineup hearts, and live pulse
- **Hot Coral** `#FF4D6D` — Secondary festival accent, clash warning badges, and headliner highlights
- **Stage Cyan** `#38BDF8` — Water refill stations, secondary stage tag color, and map walking paths
- **Pure Chalk** `#F8FAFC` — High-contrast primary artist titles and set times
- **Lavender Fog** `#A5A3C2` — Genre sub-labels, durations, and secondary metadata

## Typography
- **Festival wordmark, stage headers & headliner names** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Body UI, artist bios & filters** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Set timestamps, walking ETAs & live countdown** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Spacing & shape
- Spacing: True 3-breakpoint responsive layout: <768px full-viewport mobile shell with sticky top day/stage strip and 64px fixed bottom tab bar (>=44px tap targets); >=768px persistent 240px left navigation rail + spacious two-column schedule-and-inspector desktop workspace.
- Radius: 12px tactile artist cards, 16px bottom sheets/drawers, and 999px filter pills.

## Motion
- Crisp 180ms spring-like press feedback on Heart / Add-to-Lineup buttons and active tab switches
- Subtle pulsing Acid Lime live dot on 'Playing Now' sets (static dot under prefers-reduced-motion)
- Smooth bottom-sheet slide-up on mobile (and right-pane detail reveal on desktop) when tapping any artist card

## Imagery
Bespoke geometric SVG generative stage-poster artwork badges per artist (unique color-coded vinyl/waveform emblems) plus an interactive multi-layer SVG Festival Grounds Map — zero external stock URLs.

## Tone
Electric, nocturnal, high-contrast, and ultra-legible — designed for one-thumb outdoor use.

---
— Prompt by VibeFather · https://vibefather.ai/t/music-festival-companion-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
