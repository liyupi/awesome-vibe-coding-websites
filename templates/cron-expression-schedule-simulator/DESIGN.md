---
name: "Cron Expression Schedule Simulator"
rounded: "full"
colors:
  swiss_technical_paper: "#F5F6F8"
  instrument_panel_white: "#FFFFFF"
  midnight_instrument_ink: "#0F172A"
  precision_cobalt: "#1D4ED8"
  signal_vermilion: "#DC2626"
  telemetry_emerald: "#059669"
  hazard_amber: "#D97706"
  blueprint_hairline: "#D8DEE8"
  graphite_slate: "#475569"
typography:
  workbench_headings_metric_callouts: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_explanations_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  cron_tokens_matrix_cells_tabular_timestamps: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Modular 8px Swiss engineering grid: max-width 1400px fluid container with 20px outer padding, 16px module gutters, compact 56px top instrument bar, crisp 1px borders instead of diffuse shadows, and tabular-nums alignment across every numeric column."
radius: "Precision technical corners: 4px on cards, inputs, and matrix cells; 2px on micro badges and timeline bars; 9999px only on live status indicator dots and compact mode pills."
---

# Cron Expression Schedule Simulator — Design System

## Overview
[BRAND] is a daylight Swiss interactive cron expression builder, human-readable explainer, 24-hour radial and linear fire visualizer, multi-timezone execution simulator (UTC, New York, London, Tokyo, plus custom fifth zone), DST collision analyzer, misfire/downtime recovery tester, multi-job overlap conflict detector, and preset library—powered by a real client-side TypeScript cron parser with zero backend.

- Audience: Backend engineers, site reliability engineers, DevOps specialists, data platform teams, and indie developers who debug recurring jobs, audit multi-region batch timing, and prevent silent DST or overlap incidents.
- Tone: Daylight Swiss instrument precision—crisp 1px grid hairlines, high-contrast midnight-ink command ribbon, tabular monospace readouts, and clear cobalt/vermilion/emerald signal coding.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Swiss Technical Paper** `#F5F6F8` — Primary daylight page canvas with crisp structural hierarchy
- **Instrument Panel White** `#FFFFFF` — Card surfaces, visual matrix grid, and timezone comparison table
- **Midnight Instrument Ink** `#0F172A` — High-contrast hero cron command ribbon, primary headings, and active pill fills
- **Precision Cobalt** `#1D4ED8` — Active field highlight, primary 24h radial fire ticks, selected matrix cells, and primary actions
- **Signal Vermilion** `#DC2626` — DST collision warnings, overlap conflict arcs, parser syntax errors, and missed-run bursts
- **Telemetry Emerald** `#059669` — Valid syntax confirmation, non-overlapping healthy slots, and active job pulse indicators
- **Hazard Amber** `#D97706` — Fall-back duplicate-hour warnings, burst-density cautions, and coalesce catch-up markers
- **Blueprint Hairline** `#D8DEE8` — 1px Swiss architectural dividers between modules and table rows
- **Graphite Slate** `#475569` — Secondary labels, field ranges, and helper captions (WCAG AA contrast on white)

## Typography
- **Workbench Headings & Metric Callouts** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Labels, Explanations & Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Cron Tokens, Matrix Cells & Tabular Timestamps** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Modular 8px Swiss engineering grid: max-width 1400px fluid container with 20px outer padding, 16px module gutters, compact 56px top instrument bar, crisp 1px borders instead of diffuse shadows, and tabular-nums alignment across every numeric column.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn SVG data visualization and technical graphics: bespoke 24-hour SVG radial execution clock dial with concentric multi-job rings and daylight/night horizon arcs, linear 24h fire-density strip, interactive outage recovery timeline chart, and geometric crosshair-clock brand mark.

## Shapes
- Border radius: Precision technical corners: 4px on cards, inputs, and matrix cells; 2px on micro badges and timeline bars; 9999px only on live status indicator dots and compact mode pills. (token: `full`)

## Components
- Top Swiss Instrument Header (Sticky 56px white '#FFFFFF' bar with 1px bottom '#D8DEE8' hairline; single crisp row on 1440px desktop, responsive two-tier compact header on 390px mobile with zero overflow.)
- Hero Cron Command Ribbon & Plain-English Explainer (Full-width rounded-4px split hero container: Midnight Ink top command deck + Pure White translation and 5-column KPI ledger strip separated by 1px '#D8DEE8' vertical hairlines (2-column grid on 390px mobile).)
- Visual Field Matrix Builder & 24-Hour Radial Fire Visualizer (12-column desktop grid (7 columns Visual Field Matrix on left, 5 columns 24h Radial Dial & Timeline on right); stacks cleanly vertically on tablet and 390px mobile with responsive SVG viewBox.)
- Next-25 Multi-Timezone Execution Matrix & DST Collision Diagnostics (12-column desktop split (8-col scrollable tabular matrix with sticky headers + 4-col DST audit card); horizontal-scroll-safe table wrapper and vertical stacking on 390px mobile.)
- Fleet Overlap Conflict Detector & Misfire / Outage Policy Lab (Two-column 50/50 precision grid on desktop with aligned 1px bordered panels; clean vertical cards on 390px mobile.)
- Curated Preset Library Drawer & Compact Reference Footer (400px right slide-over drawer with crisp 1px left border and backdrop scrim (full-width sheet on mobile), plus a clean 48px hairline-bordered footer band.)

## Do's and Don'ts
- Don't: Do NOT display any 4-digit calendar years (such as 2024, 2025, 2026, 2027) or fixed numeric calendar dates anywhere in the next-25 run schedule, DST alerts, tooltips, or UI—always use relative weekday/offset labels like 'Today · Mon 14:15', 'Tomorrow · Tue 00:15', 'Day +3 · Thu 08:15', and 'In 4h 15m'.
- Don't: Do NOT fake the cron parser or hardcode static next-run rows—every edit to the cron input, visual field matrix, or job fleet must be parsed and simulated dynamically in real time by src/lib/cronEngine.ts.
- Don't: Do NOT use dark-mode neon dashboards, purple gradients, or blurred glass cards; keep the primary canvas crisp Swiss daylight technical paper (#F5F6F8) and pure white (#FFFFFF) anchored by the Midnight Instrument Ink (#0F172A) hero command strip.
- Don't: Do NOT reference real cloud providers, real orchestration products, or real third-party cron websites by name.
- Don't: Do NOT mention VibeFather anywhere inside the app UI, sample job names, or copy (except the optional [CREDIT] footer link when supplied).
- Don't: Do NOT use href='./' or bare directory links; use buttons for interactive actions and href='#' if any anchor is rendered.
- Don't: Do NOT load external fonts, scripts, icons, or APIs from any CDN; bundle everything locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT hide sections with clip-path or opacity:0 waiting for IntersectionObserver; keep all content immediately visible and honor prefers-reduced-motion.

## Motion
- Crisp 150ms cubic-bezier(0.2, 0.8, 0.2, 1) highlight synchronization when hovering or selecting any of the 5 cron field tokens
- Smooth SVG tick and arc transitions (220ms) on the 24-hour radial dial and linear timeline as the expression or weekday filter changes
- Instant live recalculation (< 10ms) of the next-25 timezone matrix, DST hazard badges, overlap detector, and misfire policy chart as sliders or tiles move
- Honor prefers-reduced-motion: collapse transition durations and suppress decorative pulses when reduced motion is preferred

## Imagery
100% crisp code-drawn SVG data visualization and technical graphics: bespoke 24-hour SVG radial execution clock dial with concentric multi-job rings and daylight/night horizon arcs, linear 24h fire-density strip, interactive outage recovery timeline chart, and geometric crosshair-clock brand mark.

## Tone
Daylight Swiss instrument precision—crisp 1px grid hairlines, high-contrast midnight-ink command ribbon, tabular monospace readouts, and clear cobalt/vermilion/emerald signal coding.

---
— Prompt by VibeFather · https://vibefather.ai/t/cron-expression-schedule-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
