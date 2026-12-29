---
name: "Principal Robotics Perception Resume"
rounded: "none"
colors:
  archival_drafting_paper: "#F6F4EE"
  technical_slate_band: "#EBE7DC"
  obsidian_graphite_ink: "#111317"
  signal_vermilion: "#D9381E"
  lidar_telemetry_cyan: "#0E7490"
  calibration_hairline: "#D4CFC2"
  blueprint_muted_slate: "#4B5262"
  oscilloscope_viewport: "#0F172A"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Strict 12-column Swiss modular grid centered at max-w-[1220px] with crisp 1px horizontal rules dividing every numbered section (01–06), generous 48px–64px section cadence on desktop, collapsing cleanly to single-column with 16px side gutters on 390px mobile. In A4 Print Preview mode, centers a crisp 210mm-equivalent white sheet (max-w-[794px]) with elevated paper border and compact 10pt–11pt editorial spacing."
radius: "Precision architectural crispness: 0px–2px square Swiss framing on grid blocks, section borders, and tables; 4px max on interactive buttons, mode pills, and code snippets."
---

# Principal Robotics Perception Resume — Design System

## Overview
Build a dual-mode Swiss precision-engineering interactive web CV and strict A4 ATS print-ready resume for [BRAND], a [ROLE_TITLE] currently leading perception at [PRIMARY_LAB] in [LOCATION], featuring an interactive LiDAR/SLAM architecture drawer, sensor-fusion latency budgets, filterable publications and patents, open-source C++ and Rust crates, and a 1-click Print / Save PDF mode toggle.

- Audience: Principal robotics engineers, SLAM and computer vision researchers, autonomous systems leads, and technical recruiters or engineering VPs evaluating senior perception talent.
- Tone: Rigorous, measured, Swiss-editorial, data-grounded, and quietly authoritative.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Drafting Paper** `#F6F4EE` — Primary Web CV canvas reminiscent of Swiss engineering vellum (overrides to pure #FFFFFF in ATS Preview & print)
- **Technical Slate Band** `#EBE7DC` — Secondary surface for KPI metric cells, table headers, skill tracks, and drawer spec sheets
- **Obsidian Graphite Ink** `#111317` — Primary headings, structural Swiss rules, and body ink (16.4:1 contrast on #F6F4EE)
- **Signal Vermilion** `#D9381E` — Strong Swiss Accent #1: section index numerals (01–06), Print / Save PDF CTA, registration crosshairs, and active mode markers
- **LiDAR Telemetry Cyan** `#0E7490` — Strong Engineering Accent #2: interactive LiDAR/SLAM schematic highlights, latency pipeline connectors, patent badges, and C++ crate accents
- **Calibration Hairline** `#D4CFC2` — 1px modular Swiss column dividers, ledger rules, and drafting coordinate ticks
- **Blueprint Muted Slate** `#4B5262` — Secondary captions, tenure durations, venue subtitles, and reference IDs (7.1:1 AAA contrast on #F6F4EE)
- **Oscilloscope Viewport** `#0F172A` — Contained high-contrast dark frame strictly for the interactive LiDAR point-cloud hero visualizer and architecture schematic block (hidden in ATS print)

## Typography
- **display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 12-column Swiss modular grid centered at max-w-[1220px] with crisp 1px horizontal rules dividing every numbered section (01–06), generous 48px–64px section cadence on desktop, collapsing cleanly to single-column with 16px side gutters on 390px mobile. In A4 Print Preview mode, centers a crisp 210mm-equivalent white sheet (max-w-[794px]) with elevated paper border and compact 10pt–11pt editorial spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn precision engineering graphics: interactive SVG/Canvas top-down 3D-projected LiDAR point-cloud & SLAM trajectory viewport in the hero, custom SVG sensor-fusion pipeline block diagrams inside the architecture drawer, Swiss registration reticles, and crisp monospace latency budget histograms. Zero external photographs or CDN graphics.

## Shapes
- Border radius: Precision architectural crispness: 0px–2px square Swiss framing on grid blocks, section borders, and tables; 4px max on interactive buttons, mode pills, and code snippets. (token: `none`)

## Components
- Sticky Dual-Mode Swiss Control Bar (.no-print) (Sticky 58px header on #F6F4EE/95 with 1px bottom #111317 border. On 390px mobile, hides section jump links so the Mode Toggle and 'Print / Save PDF' CTA remain cleanly visible on one uncluttered row with >=44px tap targets.)
- Hero Masthead & Interactive LiDAR/SLAM Telemetry Viewport (12-column Swiss split grid bounded by 2px top Obsidian rule and 1px bottom hairline; stacks cleanly on mobile with the Masthead & KPI strip first followed by the compact interactive LiDAR viewport.)
- 01 · Career Experience Ledger (Tenure-Based Chronology) (Swiss 12-column ledger rows: left 3 columns carry monospace tenure badge ('Current Role · 3 yrs 4 mos'), organization, and city; right 9 columns carry role title, concise quantified impact bullets with bold monospace numbers, and crisp stack tags.)
- 02 · Perception Systems & Interactive Architecture Drawer (2x2 Swiss technical card grid on desktop, 1-column on mobile; clicking opens a crisp right-anchored 640px slide-over Architecture Drawer on desktop (or full-height sheet on mobile) with keyboard Escape and backdrop close.)
- 03 · Publications & Granted Patent Ledger (Full-width Swiss tabular ledger with crisp 1px horizontal rules: Ref/Patent Code column, Title + Venue/Badge column, and right-aligned Action column; stacks into compact structured rows on mobile.)
- 04 · Open-Source C++ / SIMD / Rust Crates (3-column bordered technical cards on desktop, 1-column stack on mobile, each containing a monochrome dark monospace command strip.)

## Do's and Don'ts
- Don't: NEVER mention any real robotics, autonomous driving, or technology company names (no Waymo, Boston Dynamics, Tesla, Cruise, NVIDIA, Zoox, Aurora, Figure, Google, Meta, ETH Zurich, MIT) — use only original invented organizations and academic institutions.
- Don't: NEVER display real calendar years or date ranges anywhere in the CV, experience timeline, education, publications, or patents (no 2018, 2020, 2022, 2024, 2025, 2026) — express all career chronology strictly via tenure durations and relative progression ('Current Role · 3 yrs 4 mos', 'Prior Role · 4 yrs 2 mos') and reference codes ('Ref #TFR-842').
- Don't: NEVER break A4 print output: @media print MUST hide all navigation bars, mode toggles, filter pills, copy buttons, drawers, and dark oscilloscope backgrounds, outputting strict high-contrast monochrome ink on pure white across 1–2 cleanly paginated pages.
- Don't: NEVER scatter candidate data across multiple components — centralize 100% of identity, tenure roles, systems, publications, patents, crates, and skills inside src/content.ts.
- Don't: NEVER mention VibeFather inside the CV content, ATS sheet, or metadata (only an optional subtle web-only [CREDIT] footer link hidden in print).
- Don't: NEVER load external CDN fonts, stylesheets, scripts, or images; self-host all fonts via Fontsource and draw all LiDAR and architecture visuals purely in SVG/Canvas.
- Don't: NEVER use bare directory links like href='./'; use valid section anchors ('#experience', '#systems') or href='#' for interactive controls.
- Don't: NEVER ship source maps or backend/API dependencies; set base: './' and build.sourcemap: false in vite.config.ts, and respect prefers-reduced-motion everywhere.

## Motion
- Switching between Interactive Web CV and A4 ATS Print Preview performs a crisp 180ms opacity cross-fade while keeping scroll orientation steady.
- The hero SVG/Canvas LiDAR point-cloud visualizer smoothly animates a rotating 360-degree scan sweep and subtle keyframe pose-graph pulses; layer toggles immediately highlight or dim scan returns, loop closures, and bounding cuboids.
- Clicking any Perception System card slides in the Architecture Specification Drawer from the right (desktop) or bottom (mobile) in 220ms cubic-bezier(0.22, 1, 0.36, 1) with an animated stage latency bar fill.
- All motion respects prefers-reduced-motion: reduce by halting the rotating LiDAR scan sweep and rendering instant drawer and filter transitions.

## Imagery
100% code-drawn precision engineering graphics: interactive SVG/Canvas top-down 3D-projected LiDAR point-cloud & SLAM trajectory viewport in the hero, custom SVG sensor-fusion pipeline block diagrams inside the architecture drawer, Swiss registration reticles, and crisp monospace latency budget histograms. Zero external photographs or CDN graphics.

## Tone
Rigorous, measured, Swiss-editorial, data-grounded, and quietly authoritative.

---
— Prompt by VibeFather · https://vibefather.ai/t/principal-robotics-perception-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
