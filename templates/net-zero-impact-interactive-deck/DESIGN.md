---
name: "Net-Zero Impact Interactive Deck"
rounded: "full"
colors:
  editorial_paper: "#F6F3EC"
  frosted_parchment: "#FFFFFF"
  warm_alabaster: "#ECE6DA"
  deep_spruce: "#0F2E24"
  moss_viridian: "#1B6B4F"
  terracotta_copper: "#C85A32"
  mineral_slate: "#4E5D57"
  linen_hairline: "#D8D0C0"
typography:
  editorial_display_slide_headlines: { family: "Newsreader", weights: [400, 500, 600] }
  body_copy_controls_annotations: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  kpi_figures_slide_counters_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "8px architectural grid. On desktop (1440x900), center a crisp 16:9 slide stage (max-w-1280px, generous 48px interior slide padding, thin 44px running header and 52px frosted floating bottom dock) so the entire slide and chrome fit comfortably inside one viewport with zero clipping. On mobile (<=640px, verified at 390x844), present a clean edge-to-edge editorial slide reader with 16px side gutters, stacked scannable cards, touch swipe, and a fixed 60px bottom control bar with >=44px tap targets and zero horizontal overflow."
radius: "Refined editorial geometry: 16px outer slide frame on desktop, 12px for frosted metric cards and interactive explorer panels, 8px for filter buttons and thumbnail tiles, and 9999px for scope pills and progress bar."
---

# Net-Zero Impact Interactive Deck — Design System

## Overview
A 12-slide 16:9 interactive corporate climate and circular manufacturing impact presentation deck for [BRAND] titled [REPORT_SUBTITLE]. Designed like a calm warm-paper editorial monograph paired with frosted daylight presentation controls, featuring keyboard and thumbnail-grid navigation, timed speaker notes, live Scope 1/2/3 emissions comparison, renewable energy mix telemetry, an interactive SVG material circularity flow diagram, a regional plant-by-plant filter, and a dedicated one-slide-per-page landscape @media print stylesheet. Zero calendar years or dates anywhere (strictly Baseline Cycle, Prior Cycle, Current Cycle, and Q1-Q4 Cycle labels).

- Audience: Sustainability leaders, climate-conscious board directors, industrial partners, institutional investors, and ESG analysts reviewing operational decarbonization progress in live presentations or print PDF exports.
- Tone: Measured, editorial, transparent, and architecturally precise—like an independently audited industrial monograph with calm authority, concrete numbers, and zero greenwashing buzzwords.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Editorial Paper** `#F6F3EC` — Primary warm archival cotton slide canvas and page backdrop
- **Frosted Parchment** `#FFFFFF` — Translucent frosted daylight metric cards, control bar, thumbnail grid, and notes drawer
- **Warm Alabaster** `#ECE6DA` — Subtle recessed chart trays, inactive filter tracks, and secondary editorial bands
- **Deep Spruce** `#0F2E24` — Primary display typography, architectural headers, Scope 1 anchor, and high-contrast ink
- **Moss Viridian** `#1B6B4F` — Primary accent for verified reductions, renewable mix fills, circularity recovery flows, and active progress bar
- **Terracotta Copper** `#C85A32` — Contrast accent for Baseline Cycle benchmarks, Scope 3 residual load, and key transition alerts
- **Mineral Slate** `#4E5D57` — Secondary editorial captions, axis legends, plant metadata, and speaker note copy
- **Linen Hairline** `#D8D0C0` — Crisp 1px architectural grid lines, table borders, and frosted card edges

## Typography
- **Editorial Display & Slide Headlines** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Body Copy, Controls & Annotations** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **KPI Figures, Slide Counters & Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 8px architectural grid. On desktop (1440x900), center a crisp 16:9 slide stage (max-w-1280px, generous 48px interior slide padding, thin 44px running header and 52px frosted floating bottom dock) so the entire slide and chrome fit comfortably inside one viewport with zero clipping. On mobile (<=640px, verified at 390x844), present a clean edge-to-edge editorial slide reader with 16px side gutters, stacked scannable cards, touch swipe, and a fixed 60px bottom control bar with >=44px tap targets and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn editorial data visualizations and architectural SVG diagrams with zero external images: a multi-ring closed-loop circularity emblem on Slide 01, interactive SVG grouped & waterfall Scope 1/2/3 charts, a quarterly renewable energy ring and stacked bar visualizer, a full SVG closed-loop material Sankey flow diagram, a stylized regional facility network map, closed-water circuit schematic, product carbon bars, and Lucide vector iconography.

## Shapes
- Border radius: Refined editorial geometry: 16px outer slide frame on desktop, 12px for frosted metric cards and interactive explorer panels, 8px for filter buttons and thumbnail tiles, and 9999px for scope pills and progress bar. (token: `full`)

## Components
- Presentation Shell, Keyboard Controls, Grid (G), Notes (N) & Print Mode (Desktop (1440x900): centered 16:9 stage container (aspect-video max-h-[calc(100vh-128px)] max-w-[1260px]) framed by subtle #D8D0C0 1px border and soft paper elevation on #EDE8DD outer studio mat, with frosted top strip and bottom dock cleanly visible without scrolling. Mobile (390x844): responsive full-width scrollable slide canvas above a sticky 60px frosted navigation dock with >=44px Prev/Next/Grid/Notes buttons and zero horizontal overflow.)
- Slide 01 — Cover: Net-Zero & Circular Impact (12-column asymmetric split inside the 16:9 stage: 7 columns editorial typography + KPI strip on left, 5 columns large architectural SVG closed-loop graphic anchored on right; stacks cleanly on mobile with diagram scaled proportionally.)
- Slide 02 — Executive Impact Scorecard (Top header row with Newsreader slide title and interactive unit segmented switch; 2x2 grid of crisp frosted #FFFFFF cards separated by 1px #D8D0C0 hairlines with tabular mono delta badges.)
- Slide 03 — Interactive Scope 1, 2 & 3 Emissions Explorer (Left 8 columns hold interactive scope filter pills above a high-contrast SVG bar/waterfall chart with tabular axis labels; right 4 columns hold the live Abatement Levers frosted breakdown panel.)
- Slide 04 — Renewable Energy Mix & Quarterly Telemetry (Split two-column editorial data grid: left holds interactive SVG donut ring with centered tabular mono total ('142.6 GWh'); right holds Q1–Q4 stacked bar comparison and clickable source legend cards.)
- Slide 05 — Interactive Material Circularity Flow Diagram (Full-width crisp SVG flow diagram occupying 68% of slide height inside a subtle #ECE6DA blueprint frame, paired with an interactive bottom telemetry strip showing exact metrics for the selected flow node.)

## Do's and Don'ts
- Don't: Zero real brand or trademark names anywhere — NEVER use TerraCycle, Patagonia, Schneider Electric, or any real recycling/industrial brand; use only [BRAND] (default VerdantLoop Works).
- Don't: Zero calendar years, dates, or month names anywhere in slides, charts, headers, speaker notes, roadmaps, or footers (never write 2024, 2025, 2026, 2027, 2030, 2050, Jan, March, etc. — use strictly Baseline Cycle, Prior Cycle, Current Cycle, and Q1–Q4 Cycle labels).
- Don't: No backend, API calls, external chart CDNs, remote images, stock photos, or Google Fonts CDN links; everything must be 100% bundled and local.
- Don't: No source maps in production build (build.sourcemap: false), keep base: './', and keep dist/ well under 20 MB.
- Don't: Never render walls of text on any slide; keep every slide scannable, well-padded, and cleanly legible within 1440x900 desktop and 390x844 mobile with zero horizontal overflow or clipped bottom chrome.
- Don't: Never hide visible slide content permanently with opacity: 0 waiting for IntersectionObserver; active slide renders immediately and prefers-reduced-motion disables animations cleanly.
- Don't: Do not omit @media print support: printing must cleanly output all 12 slides one per landscape 16:9 page with navigation chrome hidden.
- Don't: No mention of VibeFather anywhere inside the slide deck UI except the discreet optional [CREDIT] link.

## Motion
- 220ms cubic-bezier(0.22, 1, 0.36, 1) subtle directional slide fade and 10px horizontal settle when stepping between slides
- 260ms smooth SVG bar height, donut arc stroke-dashoffset, and Sankey flow highlight transitions when switching Scope, Quarter, or Plant filters
- 200ms frosted fade-scale reveal for the Thumbnail Grid (G) overlay and slide-up drawer for Speaker Notes + Live Timer (N)
- Instant non-animated state swaps whenever prefers-reduced-motion: reduce is active

## Imagery
100% crisp code-drawn editorial data visualizations and architectural SVG diagrams with zero external images: a multi-ring closed-loop circularity emblem on Slide 01, interactive SVG grouped & waterfall Scope 1/2/3 charts, a quarterly renewable energy ring and stacked bar visualizer, a full SVG closed-loop material Sankey flow diagram, a stylized regional facility network map, closed-water circuit schematic, product carbon bars, and Lucide vector iconography.

## Tone
Measured, editorial, transparent, and architecturally precise—like an independently audited industrial monograph with calm authority, concrete numbers, and zero greenwashing buzzwords.

---
— Prompt by VibeFather · https://vibefather.ai/t/net-zero-impact-interactive-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
