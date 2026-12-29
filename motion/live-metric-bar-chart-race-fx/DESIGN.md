---
name: "Live Metric Bar Chart Race FX"
rounded: "none"
colors:
  obsidian_grid: "#06080E"
  graphite_hairline: "#1A2232"
  electric_cyan: "#38BDF8"
  neon_violet: "#A855F7"
  signal_emerald: "#10B981"
  solar_amber: "#F59E0B"
  pulse_coral: "#F43F5E"
  stark_pearl: "#F8FAFC"
typography:
  race_headline_contender_labels_and_giant_stage_watermark: { family: "Space Grotesk", weights: [500, 600, 700] }
  benchmark_subtitle_phase_pills_and_studio_drawer_controls: { family: "Inter", weights: [400, 500, 600] }
  rolling_tabular_metric_counters_axis_ticks_clip_timecode_and_code_export: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Broadcast chart area uses crisp 36px–48px desktop margins and 16px mobile margins with clean vertical breathing room across all 6 racing rows, reserving clear space for the bottom-right stage watermark without colliding with bar tips or the floating studio pill. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile)."
radius: "Stark-grid precision geometry: horizontal metric bars feature crisp 0px left anchor against the vertical Y-axis spine and 6px right-end cap radius; rank pills use 4px micro-chamfer corners; floating studio pill uses 9999px radius and collapsible drawer uses 12px stark dark corners."
---

# Live Metric Bar Chart Race FX — Design System

## Overview
A pure full-viewport 60fps animated Bar Chart Race data storytelling motion studio for [BRAND]. Six customizable contenders smoothly overtake each other across twelve abstract benchmark stages (Stage 01 to Stage 12 / Phase I to Phase IV, strictly zero calendar years) with deterministic spring row-swapping physics, dynamically rescaling stark-grid metric ticks, rolling tabular counters, an active #1 leader glow beam with overtake pulse flares, optional Web Audio tick and overtake chimes, Dark/Light stage surface and Solid/Transparent backdrop toggles, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Data storytellers, SaaS marketers, keynote designers, video creators, and frontend developers needing deterministic 60fps bar chart race animations and broadcast-ready exports.
- Tone: Precision dark SaaS telemetry, stark editorial grid, kinetic, crisp, and data-driven.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Grid** `#06080E` — Primary precision-dark stark-grid stage canvas background
- **Graphite Hairline** `#1A2232` — Calibrated vertical metric gridlines, row divider tracks, and structural rules
- **Electric Cyan** `#38BDF8` — Contender 1 bar gradient (Helios Core), leader highlight accent, and active HUD pill
- **Neon Violet** `#A855F7` — Contender 2 bar gradient (Vortex Compute) and secondary stage glow
- **Signal Emerald** `#10B981` — Contender 3 bar gradient (Kestrel Grid) and overtake delta indicator
- **Solar Amber** `#F59E0B` — Contender 4 bar gradient (Solstice AI) and #1 rank crown highlight
- **Pulse Coral** `#F43F5E` — Contender 5 bar gradient (Nyx Fabric) and playhead overtake tick mark
- **Stark Pearl** `#F8FAFC` — Primary race headline, rolling tabular counters, and crisp bar labels on dark mode

## Typography
- **Race headline, contender labels, and giant stage watermark** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Benchmark subtitle, phase pills, and studio drawer controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Rolling tabular metric counters, axis ticks, clip timecode, and code export** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Broadcast chart area uses crisp 36px–48px desktop margins and 16px mobile margins with clean vertical breathing room across all 6 racing rows, reserving clear space for the bottom-right stage watermark without colliding with bar tips or the floating studio pill. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: stark orthogonal coordinate mesh, sliding calibrated metric axis tick lines, custom geometric color badges per contender, beveled gradient-filled metric bars with traveling luminous leader beam and overtake flare sparks, segmented 12-stage progress rail, and razor-sharp tabular typography.

## Shapes
- Border radius: Stark-grid precision geometry: horizontal metric bars feature crisp 0px left anchor against the vertical Y-axis spine and 6px right-end cap radius; rank pills use 4px micro-chamfer corners; floating studio pill uses 9999px radius and collapsible drawer uses 12px stark dark corners. (token: `none`)

## Components
- Full-Viewport Precision Stark-Grid Bar Chart Race Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). On 1440×900 desktop, contender rank and names sit cleanly in a calibrated left gutter beside generous full-width horizontal bars with right-aligned counters. On 390×844 mobile, contender names cleanly stack as compact micro-headers directly above each bar row so all six bars retain wide horizontal racing travel, tabular counters never clip off the right edge, and the stage counter sits tucked neatly in the header without overlapping any bar. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guides.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; switches cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(368px, calc(100vw - 24px)), max-height: 64dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not display any calendar years, calendar dates, month names, or wall-clock timestamps anywhere in the chart, stage counter, presets, or UI — strictly use abstract Stage 01–Stage 12 and Phase I–Phase IV labels plus clip playback seconds (e.g. 07.4s / 12.0s).
- Don't: Do not name any real technology companies, AI labs, social networks, video editing software, or competitor platforms anywhere in the contenders, UI, code, or generated snippets.
- Don't: Do not add any top website navigation bar, persistent sidebar, marketing copy sections, feature cards, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() or stateful frame-to-frame mutable physics inside renderAt(elapsedSec) — keep spline interpolation, row-swapping Y springs, and axis scaling 100% deterministic for repeatable scrubbing and frame-accurate WebM/PNG export.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click and mute ticks while dragging the timeline scrubber.
- Don't: Do not allow colliding bar labels, clipped right-side counters, overlapping stage watermarks, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps 12.0-second high-drama race timeline via renderAt(ctx, width, height, elapsedSec, state): traverses 12 abstract stages (Stage 01 → Stage 12, grouped into Phase I through Phase IV) with 4 exciting lead changes and a photo-finish surge.
- Silky deterministic spring row-swapping: whenever one contender overtakes another in interpolated value, their vertical row slots cross smoothly over ~420ms with a subtle spring ease (computed deterministically via causal lookback filtering so scrubbing anywhere renders smoothly with zero snap jumps) and subtle elevation sheen on the climbing bar.
- Dynamic sliding X-axis grid: the chart's maximum scale smoothly tracks 1.16× the current #1 leader value, causing vertical calibrated tick lines and numeric grid headers to glide smoothly leftward while new higher-order tick columns fade in seamlessly from the right edge.
- Rolling tabular counters & leader glow beam: every bar carries a crisp tabular-nums JetBrains Mono counter updating cleanly every frame beside its right edge; the #1 leading bar exhibits a continuous traveling luminous highlight beam along its surface plus a 450ms radial overtake flash pulse along its leading cap whenever the lead changes hands.
- Giant watermark stage & phase readout: lower-right chart corner displays an editorial oversized tabular stage counter ([STAGE_PREFIX] 01 → 12) paired with a micro phase bar (PHASE I · BASELINE → PHASE II · SURGE → PHASE III · CROSSOVER → PHASE IV · PEAK) — strictly non-date labels.
- Respect prefers-reduced-motion: open paused on a high-tension mid-race overtaking frame (elapsedSec = 7.40s, Stage 08 crossover) displaying crisp staggered bars, rolling counters, leader glow beam, and active axis ticks while keeping timeline scrubbing and manual Play fully responsive.

## Imagery
100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: stark orthogonal coordinate mesh, sliding calibrated metric axis tick lines, custom geometric color badges per contender, beveled gradient-filled metric bars with traveling luminous leader beam and overtake flare sparks, segmented 12-stage progress rail, and razor-sharp tabular typography.

## Tone
Precision dark SaaS telemetry, stark editorial grid, kinetic, crisp, and data-driven.

---
— Prompt by VibeFather · https://vibefather.ai/t/live-metric-bar-chart-race-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
