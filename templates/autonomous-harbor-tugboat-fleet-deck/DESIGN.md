---
name: "Autonomous Harbor Tugboat Fleet Deck"
rounded: "full"
colors:
  baltic_hull_slate: "#0B141D"
  bridge_deck_panel: "#12202E"
  bulkhead_gridline: "#24384C"
  signal_orange: "#FF5A1F"
  sonar_cyan: "#22D3EE"
  frost_chalk: "#F1F5F9"
  sea_mist: "#94A3B8"
  safety_emerald: "#10B981"
typography:
  display_headings_oversized_slide_kpis: { family: "Barlow Condensed", weights: [600, 700] }
  body_copy_slide_takeaways_speaker_notes: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_readouts_coordinates_financial_tables: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Strict 16:9 presentation stage (aspect-video, max-width 1320px centered on 1440x900 desktop with 40px-56px internal slide padding and 24px grid gutters); on mobile (<768px) each slide stacks cleanly in a vertically readable card layout with 16px-20px padding and zero horizontal overflow."
radius: "Crisp industrial chamfers: 2px on data panels and callout tags, 4px on buttons and sliders, 9999px only for status indicator LEDs and radar rings."
---

# Autonomous Harbor Tugboat Fleet Deck — Design System

## Overview
A 12-slide 16:9 interactive Series A investor presentation deck for [BRAND], an electric autonomous harbor tugboat fleet operator deploying the [FLEET_CLASS] vessel class at [HOME_PORT], featuring Nordic maritime blueprint visuals, live azimuth vector-thruster telemetry, an interactive harbor collision-avoidance radar, a shore-charging shift simulator, a live port ROI calculator, speaker notes with timer, slide grid overview, and crisp 16:9 print-to-PDF export.

- Audience: Climate-tech venture partners, maritime infrastructure funds, port authority executives, and deep-tech industrial investors reviewing [ROUND_LABEL] materials.
- Tone: Nordic industrial-editorial, disciplined, quantitative, and naval-engineering precise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Baltic Hull Slate** `#0B141D` — Primary 16:9 slide canvas background and dark viewport surround
- **Bridge Deck Panel** `#12202E` — Elevated telemetry cards, interactive simulation frames, and ROI calculator panels
- **Bulkhead Gridline** `#24384C` — 1px architectural blueprint hairlines, nautical degree ticks, and card borders
- **Signal Orange** `#FF5A1F` — Primary high-visibility accent for thrust vectors, active progress bar, badges, and key KPI callouts
- **Sonar Cyan** `#22D3EE` — Secondary telemetry accent for radar sweep arcs, battery charge curves, and safe autonomous corridors
- **Frost Chalk** `#F1F5F9` — Primary display headlines, tabular numerals, and high-contrast body copy
- **Sea Mist** `#94A3B8` — Secondary labels, engineering footnotes, axis scales, and muted HUD controls
- **Safety Emerald** `#10B981` — Nominal autonomy status indicators, payback savings highlights, and zero-emission badges

## Typography
- **Display headings & oversized slide KPIs** — Barlow Condensed (OFL), weights 600/700. Self-host the font files.
- **Body copy, slide takeaways & speaker notes** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry readouts, coordinates & financial tables** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 16:9 presentation stage (aspect-video, max-width 1320px centered on 1440x900 desktop with 40px-56px internal slide padding and 24px grid gutters); on mobile (<768px) each slide stacks cleanly in a vertically readable card layout with 16px-20px padding and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn naval engineering graphics rendered via crisp SVG hull blueprints, Canvas2D radar and thruster physics plots, tabular charts, and Lucide technical icons over subtle 24px nautical blueprint gridlines. No external photographs or raster bitmaps.

## Shapes
- Border radius: Crisp industrial chamfers: 2px on data panels and callout tags, 4px on buttons and sliders, 9999px only for status indicator LEDs and radar rings. (token: `full`)

## Components
- Deck Shell, Keyboard Runtime & Print Engine (Full-viewport dark surround (#060B11) centering the 16:9 slide stage (#0B141D with 1px #24384C hairline frame) on desktop, shifting cleanly to a scrollable responsive slide canvas with sticky bottom mobile nav bar on screens below 768px.)
- Slide 01 — Cover: Autonomous Maritime Shift (12-column asymmetrical 16:9 hero split: 7 columns left-aligned editorial typography and bottom metric strip, 5 columns right-hand full-height technical hull schematic framed by coordinate crosshairs.)
- Slide 02 — The Harbor Bottleneck (Top header row over a 3-column KPI strip above a full-width recessed #12202E shift-utilization chart card with concise legend and callout note.)
- Slide 03 — Vessel Architecture ([FLEET_CLASS]) (Left 8 columns housing the dark blueprint viewport with nautical scale ruler and interactive numbered pins; right 4 columns showing the selected subsystem specification card and pin selector list.)
- Slide 04 — Interactive Vector-Thruster & Bollard-Pull Lab (Left 7 columns containing the bordered Canvas2D hydrodynamic vector plot with compass rose; right 5 columns stacking the four maneuver preset pills, three precision range controls, and a 2x2 tabular telemetry readout grid.)
- Slide 05 — Interactive Collision-Avoidance Harbor Radar (Left 7 columns square/wide radar viewport with nautical range rings (0.25 nm, 0.50 nm, 1.00 nm); right 5 columns with perception layer toggles on top and selected vessel CPA telemetry inspector below.)

## Do's and Don'ts
- Don't: No backend, no API calls, no analytics, and no form submissions to external URLs.
- Don't: Never load external CDN scripts, stylesheets, or remote Google Fonts; bundle every font via @fontsource packages.
- Don't: Do not emit source maps in production builds (build.sourcemap: false) and do not copy src/ into dist/.
- Don't: Never use bare directory links or href='./'; use href='#' for placeholder or credit anchors and button elements for in-deck actions.
- Don't: Never include real shipbuilders, propulsion OEMs, real ports, real executives, or third-party presentation watermarks.
- Don't: Never include calendar years or specific dates (such as 2024, 2025, 2026, or calendar months) anywhere in slides, charts, or speaker notes; use relative phases and month counters.
- Don't: Never mention VibeFather inside the deck UI, slides, or speaker notes (only allow the optional [CREDIT] footer link if enabled).
- Don't: Never hide slide content with clip-path inset or zero-opacity scroll observers; every active slide must render visible immediately.
- Don't: Never crowd slides with dense paragraphs; enforce crisp presentation hierarchy with scannable KPIs, diagrams, and interactive simulations.
- Don't: Never break @media print: printing must output exactly 12 clean 16:9 landscape pages with top bar, bottom rail, grid modal, and speaker notes hidden.

## Motion
- Subtle horizontal slide transitions (220ms cubic-bezier(0.22, 1, 0.36, 1) translateX + opacity fade) that never obscure default visibility.
- Continuous 60fps Canvas2D radar rotation sweep and thruster water-wash vector animation when active slide is in view, smoothly pausing or stepping statically under prefers-reduced-motion.
- Snappy 150ms hover/focus border highlights in Signal Orange (#FF5A1F) on interactive blueprint pins, contact targets, and overview grid cards.

## Imagery
100% code-drawn naval engineering graphics rendered via crisp SVG hull blueprints, Canvas2D radar and thruster physics plots, tabular charts, and Lucide technical icons over subtle 24px nautical blueprint gridlines. No external photographs or raster bitmaps.

## Tone
Nordic industrial-editorial, disciplined, quantitative, and naval-engineering precise.

---
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-harbor-tugboat-fleet-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
