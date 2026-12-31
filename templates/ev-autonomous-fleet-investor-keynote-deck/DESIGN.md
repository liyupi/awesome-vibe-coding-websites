---
name: "Autonomous Fleet Investor Keynote Deck"
rounded: "none"
colors:
  void_matte: "#05070B"
  stage_obsidian: "#0A0E16"
  cockpit_carbon: "#111826"
  grid_hairline: "#1E2A3D"
  lidar_cyan: "#00E5FF"
  roadlight_amber: "#FFB020"
  margin_emerald: "#22D3A0"
  baseline_coral: "#FF5370"
  signal_white: "#F3F6FC"
  telemetry_silver: "#94A6BE"
typography:
  display_slide_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_executive_copy: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_tabular_financial_data: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop 1280x720 logical slide canvas uses 52px outer horizontal padding, 40px top/bottom safe padding, 24px primary grid gutters, and restrained card density so every slide maintains >= 28% breathing room. Mobile stacks vertically with 16px outer margins and 16px section gaps."
radius: "Precision aerospace-hardware geometry: 12px for primary slide cards and chart panels, 8px for control tabs and metric chips, 4px for keyboard shortcut badges, and sharp 1px glowing hairlines."
---

# Autonomous Fleet Investor Keynote Deck — Design System

## Overview
Build a flagship 12-slide 16:9 interactive investor keynote presentation deck for [BRAND], an autonomous electric mobility fleet operator raising [TARGET_RAISE] in its [ROUND_NAME] to scale commercial driverless deployments across [CITY_CORRIDOR]. The web application behaves like a precision cinema-grade keynote deck: each slide fits cleanly inside the viewport on desktop without page scrolling, adapts smoothly into a touch-friendly vertical card flow on mobile, supports full keyboard and presenter controls (arrow keys, Space, Home, End, G overview grid, N speaker notes drawer with live timer, F fullscreen, and clean one-slide-per-page print-to-PDF), and embeds live interactive financial and telemetry sandboxes directly inside the slides.

- Audience: Institutional venture capital partners, infrastructure debt lenders, sovereign mobility funds, and municipal transit stakeholders reviewing autonomous fleet commercialization readiness.
- Tone: Authoritative, surgical, hardware-engineered, institutional, and visually cinematic with restrained slide copy and high-signal quantitative proof.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Matte** `#05070B` — Outer presenter viewport backdrop framing the 16:9 stage
- **Stage Obsidian** `#0A0E16` — Primary 16:9 slide surface background with subtle micro-grid texture
- **Cockpit Carbon** `#111826` — Elevated telemetry cards, chart frames, and interactive control panels
- **Grid Hairline** `#1E2A3D` — 1px precision structural borders, axis ticks, and divider rules
- **LiDAR Cyan** `#00E5FF` — Primary accent for hero point-cloud beams, active ODD polygons, slider tracks, and primary data series
- **Roadlight Amber** `#FFB020` — Secondary strong hero & telemetry accent for inflection highlights, surge zones, SPV debt markers, and warning callouts
- **Margin Emerald** `#22D3A0` — Positive contribution margin, payback confirmation, and verified safety advantage badges
- **Baseline Coral** `#FF5370` — Legacy cost comparison and human baseline reference curves
- **Signal White** `#F3F6FC` — Primary slide headlines, monumental KPI numerals, and active controls
- **Telemetry Silver** `#94A6BE` — Secondary body labels, axis captions, and presenter notes maintaining WCAG AA contrast

## Typography
- **Display & Slide Headlines** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Executive Copy** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry & Tabular Financial Data** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop 1280x720 logical slide canvas uses 52px outer horizontal padding, 40px top/bottom safe padding, 24px primary grid gutters, and restrained card density so every slide maintains >= 28% breathing room. Mobile stacks vertically with 16px outer margins and 16px section gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn high-craft vector SVG schematics, real-time HTML5 Canvas LiDAR and city ODD telemetry visuals, precision tabular financial charts, and crisp Lucide icons. No stock photography, no real vehicle hardware silhouettes, no third-party raster dependencies.

## Shapes
- Border radius: Precision aerospace-hardware geometry: 12px for primary slide cards and chart panels, 8px for control tabs and metric chips, 4px for keyboard shortcut badges, and sharp 1px glowing hairlines. (token: `none`)

## Components
- Keynote Stage Shell, Presenter HUD, Overview Grid, Speaker Notes & Print Mode (Full-viewport #05070B matte container (h-dvh overflow-hidden on desktop >= 768px) centering a proportional 1280x720 16:9 slide stage above a compact 52px bottom HUD bar and a 2px glowing cyan-to-amber bottom progress rail. On mobile (< 768px), the active slide fills the viewport vertically with comfortable touch scroll and a fixed 56px bottom navigation bar with >= 44px tap targets. Print mode (@media print) hides the interactive stage shell and renders a dedicated 12-slide print stack at exact 16:9 dimensions, one slide per page.)
- Slide 01 — Cover Hero: Autonomous Electric Mobility at Grid Scale (Full-bleed 16:9 hero stage layered over a live HTML5 Canvas background on the right 62% of the canvas displaying a dark isometric metropolitan grid, rotating radial cyan (#00E5FF) LiDAR scan beams, depth-shaded point clouds, and warm amber (#FFB020) autonomous vehicle path ribbons converging on central transit nodes. Left 52% carries crisp editorial hierarchy with subtle dark radial vignette ensuring >= 12:1 text contrast.)
- Slide 02 — Executive Thesis: The Urban Autonomy Inflection Point (Two-column 5:7 split inside the 16:9 slide frame. Top-right holds the 3-way segmented corridor toggle. Left stacks 3 sleek #111826 thesis cards; right displays the framed SVG cost-stack breakdown with giant tabular callout badge.)
- Slide 03 — Market Opportunity: $410B Urban Mobility & Micro-Logistics TAM (Balanced 6:6 split with concentric glowing cyan/amber SVG orbit chart on the left and a 2x2 grid of interactive metric cards on the right.)
- Slide 04 — Purpose-Built Platform Architecture: Autonomous Pod & Sensor Suite (Left 7 columns host the framed dark CAD blueprint grid with interactive glowing hotspots and FOV arcs; right 5 columns display the selected subsystem spec sheet and a 5-pill subsystem selector strip.)
- Slide 05 — Hardware BOM Cost-Down Trajectory: 78% Compression Across 4 Generations (Left 8 columns display the crisp multi-series SVG stacked bar + dashed trajectory line chart with value callouts; right 4 columns present the interactive generation detail card and 3 bottom summary badges ('-78% Total Kit BOM', '-24% Cost per Volume Doubling', '6.4x Compute Efficiency').)

## Do's and Don'ts
- Don't: Do not include any hardcoded four-digit calendar years, calendar dates, or fiscal year timestamps anywhere in slides, charts, footnotes, or speaker notes — use relative horizons only (Gen-1 to Gen-4, Phase I to IV, Q1 to Q8, Months 0 to 36).
- Don't: Do not mention any real autonomous vehicle, automaker, ride-hailing, LiDAR, semiconductor, or competitor company names, logos, or recognizable commercial vehicle hardware silhouettes.
- Don't: Do not load any external fonts, scripts, stylesheets, or images from CDNs (no fonts.googleapis.com, no unpkg, no stock photography hotlinks).
- Don't: Do not include any backend code, API calls, authentication walls, or source maps in production output (build.sourcemap must be false, base must be './').
- Don't: Do not allow desktop slides to clip, overflow, or collide with the bottom presenter bar at 1440x900, and do not allow horizontal overflow or cramped controls at 390x844 mobile.
- Don't: Do not bury slides under dense paragraphs or walls of text — every slide must stay crisp, scannable, visually anchored, and executive-ready.
- Don't: Do not hide slide content behind clip-path or opacity:0 intersection traps; active slide content must be immediately visible on render.
- Don't: Do not forget ASSETS.md listing every installed font and icon library with exact permissive licenses.

## Motion
- Slide transition: crisp 260ms horizontal directional shift (18px) with opacity crossfade on slide change; instant cut under prefers-reduced-motion.
- Cover Slide 01 live HTML5 Canvas renders sweeping radial LiDAR scan rings in #00E5FF and moving autonomous vehicle trajectory vectors in #FFB020 over an isometric city street mesh at 60fps.
- Slide 07 City ODD Expansion Heatmap animates moving fleet beacons along corridor vectors and smoothly interpolates geofenced ODD polygons and heat glows when toggling deployment phases.
- Slide 08 Unit-Economics Sandbox updates SVG bar heights, cumulative cashflow polyline, and tabular JetBrains Mono KPI figures instantaneously on slider drag with tactile glow detents.
- All interactive charts and blueprint hotspots use 180ms cubic-bezier(0.22, 1, 0.36, 1) transitions and remain completely visible by default without scroll-clipping.

## Imagery
100% custom code-drawn high-craft vector SVG schematics, real-time HTML5 Canvas LiDAR and city ODD telemetry visuals, precision tabular financial charts, and crisp Lucide icons. No stock photography, no real vehicle hardware silhouettes, no third-party raster dependencies.

## Tone
Authoritative, surgical, hardware-engineered, institutional, and visually cinematic with restrained slide copy and high-signal quantitative proof.

---
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-fleet-investor-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
