---
name: "Humanoid Robotics Launch Keynote Deck"
rounded: "none"
colors:
  obsidian_stage: "#05070B"
  carbon_chassis: "#0C1118"
  titanium_slate: "#131C28"
  machined_hairline: "#213044"
  optic_alabaster: "#F2F6FA"
  telemetry_silver: "#94A7BE"
  electric_telemetry_cyan: "#00E5FF"
  actuator_safety_amber: "#FF8A00"
  fleet_signal_emerald: "#1FE08F"
typography:
  display_slide_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_executive_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  telemetry_tabular_numbers_slide_index: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop presents a centered 16:9 presentation canvas (1280x720 design coordinate system scaled cleanly to fit 100vw x 100vh with 20px safe outer gutter and a slim 52px docked bottom HUD bar outside the canvas). Internal slide padding is 48px horizontal and 40px vertical on a crisp 12-column technical grid with 20px gutters. Mobile (<768px) stacks slide columns cleanly inside a full-bleed dark viewport with 16px horizontal padding, zero horizontal overflow, and a 56px sticky bottom touch control bar."
radius: "Sharp machined engineering geometry: 2px for HUD badges and technical tags, 6px for telemetry cards and interactive controls, 10px for the outer 16:9 stage bezel, and 9999px only for slider thumbs and status telemetry dots."
---

# Humanoid Robotics Launch Keynote Deck — Design System

## Overview
A 12-slide 16:9 interactive flagship keynote presentation deck for [BRAND] unveiling [PRODUCT_CODE], a fictional general-purpose embodied-AI humanoid robot engineered for industrial multi-shift operations. Combines dark aerospace visual craft, full presenter controls (keyboard navigation, overview thumbnail grid, speaker notes with live timer, fullscreen, and 16:9 print-to-PDF), and four genuinely interactive engineering and financial sandbox slides powered by procedural Three.js / Canvas graphics and reactive SVG charts.

- Audience: Series B/C deep-tech investors, industrial automation executives, factory operations VPs, and robotics hardware partners attending a keynote launch or reviewing an interactive web deck.
- Tone: Authoritative, precise, aerospace-grade engineering rigor; concise keynote headlines paired with verifiable-feeling fictional telemetry and restrained executive cadence.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#05070B` — Primary outer viewport backdrop and deep keynote slide canvas
- **Carbon Chassis** `#0C1118` — Slide card surface, control trays, and speaker notes drawer
- **Titanium Slate** `#131C28` — Elevated telemetry panels, KPI chips, and interactive sliders container
- **Machined Hairline** `#213044` — 1px architectural grid lines, technical callout borders, and divider rules
- **Optic Alabaster** `#F2F6FA` — Primary slide headlines and high-contrast numeric figures (WCAG AAA on dark)
- **Telemetry Silver** `#94A7BE` — Secondary labels, chart axes, technical captions, and speaker notes text
- **Electric Telemetry Cyan** `#00E5FF` — Primary hero accent: kinematic wireframe, active tabs, live sensor glow, and breakeven highlights
- **Actuator Safety Amber** `#FF8A00` — Secondary hero accent: torque-density hotspots, harmonic drive rings, pressure peaks, and ROI milestones
- **Fleet Signal Emerald** `#1FE08F` — Positive operational uptime, payback achieved badges, and healthy node telemetry

## Typography
- **Display / Slide Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body / Executive Copy** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry / Tabular Numbers / Slide Index** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop presents a centered 16:9 presentation canvas (1280x720 design coordinate system scaled cleanly to fit 100vw x 100vh with 20px safe outer gutter and a slim 52px docked bottom HUD bar outside the canvas). Internal slide padding is 48px horizontal and 40px vertical on a crisp 12-column technical grid with 20px gutters. Mobile (<768px) stacks slide columns cleanly inside a full-bleed dark viewport with 16px horizontal padding, zero horizontal overflow, and a 56px sticky bottom touch control bar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural dark engineering graphics: Three.js WebGL + 2D Canvas fallback wireframe articulated humanoid skeleton with glowing harmonic-drive rings, custom schematic SVG diagrams for the 22-DOF tactile hand, neural control stack, training flywheel, warehouse fleet map, BOM cost curves, and ROI breakeven charts. Zero stock photos, zero commercial hardware silhouettes, zero external image URLs.

## Shapes
- Border radius: Sharp machined engineering geometry: 2px for HUD badges and technical tags, 6px for telemetry cards and interactive controls, 10px for the outer 16:9 stage bezel, and 9999px only for slider thumbs and status telemetry dots. (token: `none`)

## Components
- Presentation Deck Shell, Controls, Overview Grid, Speaker Notes & Print Mode (Desktop (>= 768px): fixed 100vw x 100vh obsidian #05070B viewport with flex-col centering; the 16:9 stage fills min(calc(100vw - 32px), calc((100vh - 84px) * 16 / 9)) with crisp 1px #213044 machined border, subtle cyan/amber corner fiducial crosshairs, and internal 1280x720 scaled canvas so text and interactive diagrams never clip or overflow. Bottom HUD bar sits cleanly in the dedicated 52px footer lane below the slide stage. Mobile (< 768px): vertical responsive slide viewport with swipe gesture support, comfortable vertical scroll inside complex interactive slides, and a fixed 56px bottom navigation bar with >= 44px touch targets.)
- Slide 01 — Keynote Cover & Live Wireframe Humanoid Stage (Asymmetric 12-column 16:9 split inside the obsidian stage with subtle radial cyan backlight behind the 3D humanoid figure on the right and an amber precision vertical hairline rule framing the left headline column. Subtle diagonal micro-grid coordinate pattern at 6% opacity across background.)
- Slide 02 — The Industrial Labor Inflection (Two-band 16:9 composition: top 3 equal titanium-slate stat cards with amber/cyan top accent rules; bottom 12-column split with vertical platform switcher tabs on the left (4 cols) and animated SVG bar comparison matrix on the right (8 cols).)
- Slide 03 — Interactive 3D Articulated Actuator Showcase (Sandbox #1) (7/5 asymmetric studio workbench split inside the 16:9 frame; left 3D viewport framed with corner precision crosshair ticks, axis compass, and drag-orbit hint; right inspector card cleanly organized into selectable actuator matrix + tabular mono telemetry readout grid.)
- Slide 04 — DOF & Torque-Density Benchmark Lab (Sandbox #2) (4/8 split workbench layout inside the 16:9 canvas with zero overflow; right side splits vertically into an upper SVG performance curve chart (55% height) and lower 2x3 joint load gauge matrix (45% height).)
- Slide 05 — Dexterous 22-DOF Hand & Tactile Force-Sensor Array (Sandbox #3) (Balanced 6/6 split inside 16:9 frame; left hand visualization framed by a dark optical grid and force-intensity legend bar (0 N to 20 N); right column stacks 2x2 grasp mode cards above the force slider and real-time sensor telemetry readouts.)

## Do's and Don'ts
- Don't: Do NOT hardcode any calendar years, release quarters, or date strings anywhere in the UI, slides, charts, roadmaps, or speaker notes (never write 2024, 2025, 2026, 2027, Q1-Q4, or calendar months; use Phase 01-04 or Month 0-36).
- Don't: Do NOT reference any real humanoid robotics companies, real robot product names, real chip vendors, or recognizable commercial hardware silhouettes.
- Don't: Do NOT include any backend, API calls, analytics, form submissions to external URLs, or CDN script/font/stylesheet links.
- Don't: Do NOT leave source maps in dist/ (set build.sourcemap: false) or use root-absolute asset paths (set base: './').
- Don't: Do NOT allow text walls or overflow inside the 16:9 desktop slide stage; every slide must fit cleanly inside 1440x900 desktop without internal scrollbars and adapt cleanly to 390x844 mobile without horizontal overflow.
- Don't: Do NOT let the 3D humanoid viewport render blank when WebGL is unavailable; always provide the deterministic high-DPI 2D Canvas 3D-wireframe fallback and enable preserveDrawingBuffer: true on Three.js WebGLRenderer.
- Don't: Do NOT hide slide content behind opacity: 0 or clip-path IntersectionObserver triggers; active slide content must be immediately visible at first paint.
- Don't: Do NOT mention VibeFather anywhere inside the presentation UI, slides, or speaker notes except the optional [CREDIT] slot.

## Motion
- Slide transition: crisp 260ms cubic-bezier(0.22, 1, 0.36, 1) cross-fade with subtle 14px directional horizontal glide matching forward/backward navigation; content remains visible immediately without scroll-trap opacity hides.
- Procedural 3D humanoid rig on Slides 01 and 03: smooth 60fps kinematic joint interpolation (lerp 0.12) between pose presets, gentle vertical breathing oscillation, and drag-to-orbit camera inertia.
- Interactive sandboxes (DOF sliders, grasp mode buttons, BOM volume switches, ROI inputs): instantaneous reactive SVG path morphing and animated tabular numeric readouts with crisp 150ms CSS transitions.
- Telemetry pulses: subtle 2.4s radial ring pulse on active fleet floorplan beacons and neural stack data-flow dashes along SVG signal connectors.

## Imagery
100% procedural dark engineering graphics: Three.js WebGL + 2D Canvas fallback wireframe articulated humanoid skeleton with glowing harmonic-drive rings, custom schematic SVG diagrams for the 22-DOF tactile hand, neural control stack, training flywheel, warehouse fleet map, BOM cost curves, and ROI breakeven charts. Zero stock photos, zero commercial hardware silhouettes, zero external image URLs.

## Tone
Authoritative, precise, aerospace-grade engineering rigor; concise keynote headlines paired with verifiable-feeling fictional telemetry and restrained executive cadence.

---
— Prompt by VibeFather · https://vibefather.ai/t/humanoid-robotics-launch-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
