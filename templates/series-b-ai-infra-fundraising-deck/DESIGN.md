---
name: "Series B AI Infra Fundraising Deck"
rounded: "sm"
colors:
  vacuum_obsidian: "#06080D"
  carbon_slate: "#0C1018"
  telemetry_panel: "#131A26"
  hairline_grid: "#1D2736"
  titanium_white: "#F3F6FA"
  telemetry_silver: "#8C9BB0"
  phosphor_cyan: "#22E5C6"
  institutional_amber: "#F5A524"
  signal_coral: "#F05252"
typography:
  display_headings_and_hero_kpi_figures: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_bullet_points_and_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  telemetry_counters_tabular_metrics_and_chart_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop 16:9 slide canvas framed cleanly inside 100vh with 24px outer stage breathing room, 36px–44px internal slide padding, 20px–24px grid gutters, and disciplined whitespace so every slide stays uncluttered and scannable. Mobile (< 768px) switches to full-width vertically scrollable slide cards with 20px padding and 16px vertical stack gaps."
radius: "Precision architectural radii: 12px outer 16:9 slide frame, 8px internal telemetry cards and sandbox panels, 6px interactive buttons and segmented toggles, 4px heatmap cells and micro badges."
---

# Series B AI Infra Fundraising Deck — Design System

## Overview
A 12-slide 16:9 institutional Series B fundraising presentation deck for [BRAND], a fictional high-throughput AI inference cloud platform raising [ROUND_TARGET] at [HEADLINE_ARR]. Engineered as a crisp browser-native keynote with full keyboard navigation, thumbnail overview grid, speaker notes with live timer, fullscreen mode, one-slide-per-page print-to-PDF stylesheet, and live interactive financial, topology, benchmark, cohort, and capital-allocation sandboxes.

- Audience: Institutional Series B venture partners, growth-equity investment committees, and technical diligence leads evaluating enterprise AI infrastructure.
- Tone: Institutional, precise, quantitative, restrained, and technically authoritative — zero hype, zero filler, every slide anchored by concrete numbers and interactive proof.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Vacuum Obsidian** `#06080D` — Outer presentation viewport backdrop and deep chart wells
- **Carbon Slate** `#0C1018` — Primary 16:9 slide canvas surface
- **Telemetry Panel** `#131A26` — Elevated KPI cards, interactive sandbox controls, and data tables
- **Hairline Grid** `#1D2736` — 1px precision borders, chart gridlines, and slide chrome dividers
- **Titanium White** `#F3F6FA` — Primary headings, key figures, and active interactive labels
- **Telemetry Silver** `#8C9BB0` — Secondary labels, axis ticks, subtitles, and footnotes
- **Phosphor Cyan** `#22E5C6` — Primary signal accent: live telemetry arcs, brand bars, active controls, positive NRR heat
- **Institutional Amber** `#F5A524` — Secondary signal accent: Series B benchmarks, failover reroutes, expansion thresholds, capital highlights
- **Signal Coral** `#F05252` — Sparse diagnostic accent for legacy bottlenecks and simulated node fault states

## Typography
- **Display headings and hero KPI figures** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, bullet points, and speaker notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry counters, tabular metrics, and chart axes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop 16:9 slide canvas framed cleanly inside 100vh with 24px outer stage breathing room, 36px–44px internal slide padding, 20px–24px grid gutters, and disciplined whitespace so every slide stays uncluttered and scannable. Mobile (< 768px) switches to full-width vertically scrollable slide cards with 20px padding and 16px vertical stack gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn vector telemetry graphics, custom SVG architectural schematics, dot-matrix global cluster maps, animated packet arcs, interactive SVG data charts, and geometric duotone executive vector portraits — zero raster stock photos, zero third-party image hotlinks, zero emoji icons.

## Shapes
- Border radius: Precision architectural radii: 12px outer 16:9 slide frame, 8px internal telemetry cards and sandbox panels, 6px interactive buttons and segmented toggles, 4px heatmap cells and micro badges. (token: `sm`)

## Components
- Presentation Stage, Navigation Chrome & Print Shell (Desktop (>= 768px): h-screen w-screen overflow-hidden bg-[#06080D] flex flex-col items-center justify-between py-3 px-6; the active 16:9 stage uses responsive viewport-bound sizing (width: min(94vw, calc((100vh - 84px) * 16 / 9)); aspect-ratio: 16 / 9) inside a #0C1018 frame with 1px #1D2736 hairline border and subtle ambient shadow so all 12 slides fit 1440x900 completely with zero clipping or inner scrollbars. Mobile (< 768px): slide canvas unlocks from fixed 16:9 height into a clean full-width single-column card with sticky bottom touch bar (min 44px hit targets) and zero horizontal overflow.)
- Slide 01 — Cover & Live Global Inference Telemetry Anchor (12-column asymmetric split inside the 16:9 canvas: 7 columns left for thesis typography and 3-column KPI rail; 5 columns right for the framed interactive Inference Fabric Telemetry visual anchor with subtle coordinate gridlines and corner registration ticks.)
- Slide 02 — The Inference Bottleneck & Architecture Shift (2-column 5/7 split: left column stacks the headline and 3 crisp hairline metric cards; right column houses the interactive SVG architecture schematic with top segmented toggle and bottom comparison gauges.)
- Slide 03 — Disaggregated Inference Stack Deep-Dive (Left 5-column interactive layer selector stack paired with a right 7-column precision SVG technical diagram and spec telemetry drawer.)
- Slide 04 — Animated Global Edge-Cluster Latency Topology Map (Full-bleed 8/4 split inside the slide body: 8 columns for the custom SVG coordinate map with crisp lat/lon hairlines and clickable pulsing nodes; 4 columns for the live Cluster Telemetry Inspector and aggregate global metrics strip.)
- Slide 05 — Token-per-Dollar Throughput Benchmark Chart (Top segmented workload & metric control bar over an 8/4 split: 8-column crisp SVG bar chart with tabular gridlines and direct value labels; 4-column live cost-savings breakdown panel.)

## Do's and Don'ts
- Don't: Do not include ANY hardcoded four-digit calendar years or calendar dates anywhere on any slide, chart axis, cohort label, milestone, or speaker note — use strictly relative labels (T-7Q to Current Q, Cohort C1 to C8, Y+1 to Y+3, +6M to +24M)
- Don't: Do not mention any real hyperscale cloud provider, semiconductor vendor, GPU model, AI lab, venture capital firm, or competitor brand name anywhere in copy, charts, tables, or code comments
- Don't: Do not use generic blue-purple AI gradients, neon glassmorphism blur blobs, or emoji icons anywhere in the deck
- Don't: Do not load external CDN fonts, CDN scripts, external images, or analytics; every font and asset must be bundled locally in dist/
- Don't: Do not include backend code, network API requests, form submissions, or production source maps (set build.sourcemap: false and base: './' in vite.config.ts)
- Don't: Do not clip or vertically overflow slide content inside the 16:9 frame at 1440x900 desktop, and do not cause horizontal overflow or unreadable micro-text at 390x844 mobile
- Don't: Do not render flat initials-only circles for Slide 11 executives — draw crisp bespoke geometric vector portrait silhouettes in SVG
- Don't: Do not hijack Space or Arrow keyboard shortcuts when focus is inside an interactive slider, button, or input control
- Don't: Do not mention VibeFather anywhere in the rendered deck except the optional subtle [CREDIT] whisper on Slide 01
- Don't: Do not hide elements with clip-path or zero opacity awaiting an IntersectionObserver trigger; all active slide content must be immediately visible and accessible with full prefers-reduced-motion support

## Motion
- Crisp directional slide cross-fade with subtle 16px horizontal translate (220ms cubic-bezier(0.22, 1, 0.36, 1)) honoring prefers-reduced-motion
- Continuous low-frequency SVG optical packet pulses traveling along edge-cluster arcs on Slide 01 and Slide 04, cleanly paused when prefers-reduced-motion is active
- Smooth 260ms width/height/path interpolation on benchmark bars, sensitivity projection bars, and capital allocation ring whenever sliders or scenario toggles change
- Tactile 150ms hover and focus border highlights (#22E5C6) on interactive matrix cells, cluster nodes, overview thumbnails, and bottom dock controls

## Imagery
100% crisp code-drawn vector telemetry graphics, custom SVG architectural schematics, dot-matrix global cluster maps, animated packet arcs, interactive SVG data charts, and geometric duotone executive vector portraits — zero raster stock photos, zero third-party image hotlinks, zero emoji icons.

## Tone
Institutional, precise, quantitative, restrained, and technically authoritative — zero hype, zero filler, every slide anchored by concrete numbers and interactive proof.

---
— Prompt by VibeFather · https://vibefather.ai/t/series-b-ai-infra-fundraising-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
