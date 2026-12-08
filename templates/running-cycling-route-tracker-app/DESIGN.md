---
name: "Running Cycling Route Tracker App"
colors:
  trail_obsidian: "#0D1117"
  topo_charcoal: "#151B23"
  kinetic_trail_orange: "#FF5A1F"
  cardio_neon_lime: "#A3E635"
  altitude_ice_cyan: "#38BDF8"
  slate_topo_line: "#242E3D"
typography:
  app_headings_route_names_and_oversized_distance_stats: { family: "Space Grotesk", weights: [500, 600, 700] }
  feed_metadata_gear_notes_and_controls: { family: "Inter", weights: [400, 500, 600] }
  live_split_clock_pace_4_28_km_cadence_178_spm_and_elevation_gain: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Zero fake phone bezel — fluid full-viewport PWA: 236px left rail + split map/feed telemetry at 1440x900; clean mobile screen + 64px sticky bottom 4-tab bar (>=44px tap targets) at 390x844."
radius: "Athletic 12px-16px cards with crisp 1px borders and pill sport switches."
---

# Running Cycling Route Tracker App — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Trail Obsidian** `#0D1117` — Primary dark telemetry canvas
- **Topo Charcoal** `#151B23` — Workout cards, topographic map container, and navigation rail
- **Kinetic Trail Orange** `#FF5A1F` — Active GPS route path, Start Record CTA, and active tab
- **Cardio Neon Lime** `#A3E635` — Weekly goal completion, PR badges, and cadence highlights
- **Altitude Ice Cyan** `#38BDF8` — Elevation profile gradient fill and cycling filter accents
- **Slate Topo Line** `#242E3D` — Topographic contour lines and 1px card hairlines

## Typography
- **App headings, route names, and oversized distance stats** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Feed metadata, gear notes, and controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live split clock, pace (4:28 /km), cadence (178 spm), and elevation gain** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Spacing & shape
- Spacing: Zero fake phone bezel — fluid full-viewport PWA: 236px left rail + split map/feed telemetry at 1440x900; clean mobile screen + 64px sticky bottom 4-tab bar (>=44px tap targets) at 390x844.
- Radius: Athletic 12px-16px cards with crisp 1px borders and pill sport switches.

## Motion
- Animated GPS beacon tracking along SVG path during live recording, subtle pulsing live dot, smooth elevation bar hover, honoring prefers-reduced-motion.

## Imagery
Pure code-drawn stylized topographic contour SVG maps, multi-route polylines, elevation area graphs, and shoe mileage wear bars.

## Tone
Energetic, crisp, athletic, data-clear — precision GPS sport watch clarity on the web.

---
— Prompt by VibeFather · https://vibefather.ai/t/running-cycling-route-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
