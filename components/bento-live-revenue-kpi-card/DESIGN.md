---
name: "Bento Live Revenue KPI Card"
rounded: "full"
colors:
  obsidian_canvas: "#090D16"
  porcelain_card: "#FFFFFF"
  studio_mist: "#EEF2F8"
  vivid_emerald: "#10B981"
  electric_indigo: "#4F46E5"
  signal_coral: "#F43F5E"
  cyan_refraction: "#06B6D4"
  deep_ink: "#0F172A"
typography:
  hero_metric_counter_headings: { family: "Outfit Variable", weights: [500, 600, 700] }
  card_labels_studio_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  tabular_deltas_axis_readouts_tsx_code: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Balanced single-screen studio layout: 56px slim top header bar, generous flex-1 centered Bento stage (min-height 460px desktop, 360px mobile) showcasing one 480px-wide flagship KPI card with spacious breathing room, compact 2-row floating control dock beneath, and a collapsible bottom code drawer."
radius: "Flagship Bento KPI card uses 24px outer radius with crisp 1px inner specular highlight ring; segmented timeframe pills and delta badges use 9999px full-pill radii; floating control dock uses 16px outer radius."
---

# Bento Live Revenue KPI Card — Design System

## Overview
A single-page atomic UI component studio dedicated to one flagship interactive Bento revenue KPI card for [BRAND]. The studio centers a generously scaled metric card above the fold featuring spring-interpolated tabular rolling counters, a pointer- and touch-scrubbable curved SVG sparkline, a spring-gliding 7D/30D/1Y pill switcher, live delta badge polarity, three switchable card finishes (Light, Dark, Glass), minimal live prop controls, synthesized Web Audio micro-ticks, and a collapsible bottom React/Tailwind/shadcn TSX copy drawer.

- Audience: Product engineers, SaaS founders, and UI designers who need a tactile, dependency-light revenue metric card with genuine scrubbable chart polish ready to drop into a Tailwind v4 and shadcn React app.
- Tone: Crisp, analytical, tactile precision — Swiss financial clarity meets modern optical glass craft, zero filler copy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Canvas** `#090D16` — Dark studio backdrop and Dark Obsidian card base with deep slate depth
- **Porcelain Card** `#FFFFFF` — Crisp Light card surface with razor-thin architectural border
- **Studio Mist** `#EEF2F8` — Light studio canvas background with subtle dot-matrix texture
- **Vivid Emerald** `#10B981` — Primary positive sparkline stroke, area glow, live pulse dot, and growth delta badge ([ACCENT_HEX])
- **Electric Indigo** `#4F46E5` — Secondary prism studio gradient halo and active timeframe/studio control accent
- **Signal Coral** `#F43F5E` — Contraction scenario sparkline stroke and negative delta badge polarity
- **Cyan Refraction** `#06B6D4` — Secondary aurora gradient glow visible through the Frosted Glass card finish
- **Deep Ink** `#0F172A` — High-contrast primary figure and heading typography on light surfaces

## Typography
- **Hero Metric Counter & Headings** — Outfit Variable (OFL), weights 500/600/700. Self-host the font files.
- **Card Labels & Studio Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Tabular Deltas, Axis Readouts & TSX Code** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced single-screen studio layout: 56px slim top header bar, generous flex-1 centered Bento stage (min-height 460px desktop, 360px mobile) showcasing one 480px-wide flagship KPI card with spacious breathing room, compact 2-row floating control dock beneath, and a collapsible bottom code drawer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics: pure mathematical Catmull-Rom cubic Bezier SVG sparkline with layered gradient area fill and SVG glow filter, subtle dot-matrix canvas backdrop, frosted glass specular bevel rings, and Lucide icons. Zero external raster images.

## Shapes
- Border radius: Flagship Bento KPI card uses 24px outer radius with crisp 1px inner specular highlight ring; segmented timeframe pills and delta badges use 9999px full-pill radii; floating control dock uses 16px outer radius. (token: `full`)

## Components
- Minimal Studio Top Bar (Full-width minimal top header (max-width 1180px centered, height 56px, horizontal padding 20px mobile / 32px desktop). Clean flex alignment with compact pill controls and zero overflow at 390px.)
- Hero Atomic Bento KPI Stage (Centered studio arena (max-width 960px, rounded-3xl container with architectural dot-grid overlay and backdrop-synced ambient radial lighting). Sized so the full Bento KPI card and surface switcher pills appear comfortably above the fold on 1440×900 desktop and 390×844 mobile.)
- Card Finish Switcher & Live Prop Inspector Strip (Centered floating frosted dock (max-width 880px). Surface pills sit centered in one row; the 4 live prop controls flow as a balanced 4-column bar on desktop and a clean 2×2 grid on 390px mobile with >= 44px touch targets and zero horizontal overflow.)
- Collapsible Bottom Code & shadcn TSX Drawer (Centered container (max-width 960px, bottom margin 28px) using smooth CSS grid-rows expansion. Monospace code viewport (`JetBrains Mono Variable`, max-height 380px) keeps horizontal scrolling strictly inside the `<pre>` panel so mobile 390px remains rock-solid.)

## Do's and Don'ts
- Don't: Never write external CDN URLs (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in HTML, CSS, TypeScript, comments, or inside the copyable TSX/CSS snippet strings.
- Don't: Never use href="./" on anchor elements; always use href="#" for in-page brand/footer links and native buttons for controls.
- Don't: Never bloat the page into a multi-card admin dashboard, sidebar shell, or marketing landing page — keep exactly ONE flagship interactive Bento KPI card centered above the fold.
- Don't: Never install heavy external charting libraries (such as Chart.js, Recharts, ECharts, or ApexCharts) or ship external audio files; build the scrubbable Catmull-Rom SVG sparkline and Web Audio micro-ticks purely in clean TypeScript.
- Don't: Never include literal calendar years or calendar dates (use relative period labels such as Day 1–7, Period 1–30, Month 1–12), real fintech brand names, or hardcoded VibeFather text inside the demo UI.
- Don't: Never ship source maps, backend endpoints, external API calls, or console warnings/errors in dist/; guarantee crisp zero-overflow responsiveness at both 1440×900 desktop and 390×844 mobile.

## Motion
- Spring-damped tabular-nums rolling counter smoothly interpolates currency digits over 420ms whenever timeframe, growth scenario, live pulse tick, or pointer scrub target changes.
- 24-point SVG sparkline path morphs fluidly point-by-point via requestAnimationFrame easing (cubic out, 380ms) when switching between 7D, 30D, and 1Y or growth scenarios.
- Segmented 7D / 30D / 1Y pill indicator glides horizontally via measured transform/width spring transition (320ms cubic-bezier(0.22, 1, 0.36, 1)).
- Pointer and touch scrubbing across the sparkline locks a smooth vertical hairline reticle and glowing double-ring beacon to the closest curve sample with zero layout shift.
- Respects prefers-reduced-motion: reduce by disabling live pulse rings and smoothing transitions to crisp instant state swaps.

## Imagery
100% crisp code-drawn graphics: pure mathematical Catmull-Rom cubic Bezier SVG sparkline with layered gradient area fill and SVG glow filter, subtle dot-matrix canvas backdrop, frosted glass specular bevel rings, and Lucide icons. Zero external raster images.

## Tone
Crisp, analytical, tactile precision — Swiss financial clarity meets modern optical glass craft, zero filler copy.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-revenue-kpi-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
