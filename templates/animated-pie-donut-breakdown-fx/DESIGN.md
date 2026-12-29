---
name: "Animated Pie Donut Breakdown FX"
rounded: "full"
colors:
  luminous_obsidian: "#060913"
  machined_ring_track: "#111827"
  electric_cyan_arc: "#38BDF8"
  luminous_indigo_arc: "#818CF8"
  emerald_signal_arc: "#34D399"
  amber_gold_arc: "#FBBF24"
  crisp_titanium_white: "#F8FAFC"
  precision_slate_hairline: "#334155"
typography:
  chart_heading_segment_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  studio_controls_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  rolling_odometer_total_percentages_timecode_mono: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The luminous donut breakdown artwork occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe margin and >= 12px mobile safe margin; on narrow/vertical frames, callouts automatically transition from lateral elbow leaders to a clean 2x2 bottom callout grid so zero badges clip or overlap at 1440x900 or 390x844."
radius: "9999px circular calibrated dial and center growth pill; 10px frosted dark-glass callout cards; 9999px bottom-right floating control pill; 14px collapsible Studio drawer; 8px inputs and color swatches."
---

# Animated Pie Donut Breakdown FX — Design System

## Overview
A pure studio-stage 60fps luminous fintech & precision dark SaaS segmented donut/pie breakdown motion studio occupying 85%+ of the viewport, featuring four spring-overshoot radial arcs, calibrated degree ring ticks, a rolling center tabular odometer total, animated radial elbow leader lines with percentage callout cards, synthesized Web Audio fintech odometer ticks and lock chimes, live 4-segment data & color editing, Donut/Ring/Pie geometry modes, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Fintech marketers, business video creators, startup founders, investor-relations teams, and SaaS product explainers crafting studio-grade animated allocation and revenue breakdowns.
- Tone: High-craft luminous fintech precision: deep obsidian velvet depth, restrained electric cyan/indigo/emerald/amber glow, tabular monospace clarity, crisp spring physics, and zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Luminous Obsidian** `#060913` — Default deep fintech studio canvas base accented by soft dual-lobe cyan and indigo ambient mesh glow
- **Machined Ring Track** `#111827` — Recessed circular track cavity, callout glass backing fill, and floating control surface
- **Electric Cyan Arc** `#38BDF8` — Primary dominant segment (Core Platform, 42%), specular arc highlight, and active timeline scrubber
- **Luminous Indigo Arc** `#818CF8` — Second radial segment (Enterprise API, 28%) and complementary ambient background mesh lobe
- **Emerald Signal Arc** `#34D399` — Third radial segment (Treasury Yield, 18%) and positive center delta indicator badge
- **Amber Gold Arc** `#FBBF24` — Fourth radial segment (Settlement Fees, 12%) providing warm high-contrast balance
- **Crisp Titanium White** `#F8FAFC` — Rolling tabular center odometer numerals, chart heading, percentage callouts, and Crisp Daylight backdrop preset
- **Precision Slate Hairline** `#334155` — Outer 5-degree calibration dial ticks, elbow leader stems, and subtle glass card borders

## Typography
- **Chart Heading & Segment Labels** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Studio Controls & Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Rolling Odometer Total, Percentages & Timecode Mono** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The luminous donut breakdown artwork occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe margin and >= 12px mobile safe margin; on narrow/vertical frames, callouts automatically transition from lateral elbow leaders to a clean 2x2 bottom callout grid so zero badges clip or overlap at 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic procedural high-DPI HTML5 Canvas 2D fintech graphics: dual-lobe atmospheric mesh backdrop, concentric 5-degree precision calibration ticks, four layered gradient radial arcs with subtle outer glow and crisp specular rim highlights, vertical slot-rolling odometer numerals, elbow leader callout lines, and frosted callout cards. Zero external images.

## Shapes
- Border radius: 9999px circular calibrated dial and center growth pill; 10px frosted dark-glass callout cards; 9999px bottom-right floating control pill; 14px collapsible Studio drawer; 8px inputs and color swatches. (token: `full`)

## Components
- Full-Viewport Luminous Donut Breakdown Canvas Stage (Fixed full-viewport centered studio stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-5`). Canvas scales sharply to fill 85%+ of viewport across 16:9 (default), 1:1, and 9:16 ratios with zero clipped callouts or horizontal overflow on 1440x900 desktop or 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 left-3 right-3 sm:left-auto z-30` on 390x844 mobile with crisp hairline glass framing and >= 40px touch targets.)

## Do's and Don'ts
- Don't: Do not include any backend, external API requests, CDN fonts, CDN scripts, or external image/audio files.
- Don't: Do not reference or imitate any real financial institutions, payment networks, crypto exchanges, or charting software trademarks.
- Don't: Do not display any calendar dates, fiscal years, or dated quarter labels anywhere on the chart or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); every arc angle, odometer digit, and leader stem must be computed deterministically from t so scrubbing, 2x PNG export, and 60fps WebM recording match frame for frame.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating control pill and drawer wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not let leader callouts collide, clip off-screen, or sit illegible at t = 0.8s–1.5s; ensure arcs, center total, and callouts are vivid and cleanly laid out across 1440x900 desktop and 390x844 mobile.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not auto-play Web Audio before a user click gesture; keep audio muted by default with an obvious unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 7.2 seconds; initial load starts at t = 1.10s advancing live at 60fps so the four luminous arcs, rolling center odometer ($4,820K), and animated radial elbow leader callouts are already vivid and crisp across t = 0.8s–1.5s (holds statically at t = 2.80s when prefers-reduced-motion is active).
- Calibrated track & staggered spring arc sweep (0.00s to 0.96s): subtle outer 5-degree telemetry ring illuminates cleanly, then all four luminous arcs sweep sequentially clockwise from 12 o'clock with underdamped spring overshoot (~4% angular bounce) and crisp 3.5-degree radial gap separators.
- Center rolling tabular odometer (0.12s to 1.05s): vertical slot-wheel digit roll smoothly counts the computed total from $0K up to $4,820K in JetBrains Mono while [METRIC_LABEL] and [DELTA_BADGE] fade cleanly into the ring hub.
- Radial elbow leader line & callout pop (0.62s to 1.48s): glowing pin dots blossom at each segment's outer rim, razor-thin elbow stems draw cleanly outward to left/right aligned positions, and dark-glass callout cards reveal each segment's percentage, title, and dollar value.
- Luminous showcase sweep & seamless reset (1.48s to 7.20s): during 1.48s–6.10s a gentle specular light sheen orbits across the arcs and subtly pulses the lead segment's glow for continuous studio vitality; from 6.10s–7.20s callouts retract cleanly and arcs unwind smoothly back to 0.00s.

## Imagery
100% deterministic procedural high-DPI HTML5 Canvas 2D fintech graphics: dual-lobe atmospheric mesh backdrop, concentric 5-degree precision calibration ticks, four layered gradient radial arcs with subtle outer glow and crisp specular rim highlights, vertical slot-rolling odometer numerals, elbow leader callout lines, and frosted callout cards. Zero external images.

## Tone
High-craft luminous fintech precision: deep obsidian velvet depth, restrained electric cyan/indigo/emerald/amber glow, tabular monospace clarity, crisp spring physics, and zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-pie-donut-breakdown-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
