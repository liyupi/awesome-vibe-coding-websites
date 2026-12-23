---
name: "Bento Metric Cards UI Kit"
rounded: "full"
colors:
  ceramic_ground: "#F7F8FA"
  obsidian_canvas: "#090D14"
  graphite_ink: "#111827"
  signal_emerald: "#10B981"
  cobalt_metric: "#3B82F6"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "16px Bento grid gutters, 24px card internal padding, 1360px max container width."
radius: "16px Bento cards, 8px inner badges, 999px timeframe pills."
---

# Bento Metric Cards UI Kit — Design System

## Overview
Build a crisp, immediately interactive **12-Card Bento Metric & Telemetry UI Component Library** titled '[KIT_TITLE]' for '[WORKSPACE_NAME]' (headline revenue card showing '[PRIMARY_METRIC]'). Features a clean studio header (Light/Dark mode toggle, Timeframe switcher `7D / 30D / 90D / 1Y` that animates ALL 12 cards simultaneously, Accent Color swatch picker Emerald/Cobalt/Amber/Coral, and `Shuffle Live Data` button) above an asymmetric 12-column Bento grid of **12 distinct interactive metric cards**: (1) Scrubbable Area Sparkline Revenue Card (`[PRIMARY_METRIC]` with hover vertical crosshair); (2) 90-Day Service Uptime Bar Strip (interactive day tooltips); (3) Semi-Circular Radial Quota Gauge; (4) Stacked Channel Attribution Bar with hover breakdown; (5) P50/P95/P99 API Latency Distribution Histogram; (6) 7×12 Activity Contribution Heatmap; (7) Live Active Regions Mini Dot-Matrix Map; (8) Multi-Currency Wallet Balance Switcher; (9) Goal Milestone Progress Track with interactive target slider; (10) Cohort Retention Mini Matrix; (11) Build Pipeline Pass-Rate Donut Ring; (12) Real-Time Event Velocity Ticker. Clicking `Copy Code` on any card opens a clean slide-over inspector showing production React + Tailwind TSX and AI prompt copy.

- Audience: Frontend developers, indie hackers, and product designers building SaaS dashboards and analytics interfaces.
- Tone: Swiss precision data typography: tabular numerals, crisp hairline borders, quiet ceramic light and deep slate dark themes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Ceramic Ground** `#F7F8FA` — Light mode studio canvas
- **Obsidian Canvas** `#090D14` — Dark mode canvas
- **Graphite Ink** `#111827` — Primary metric numerals and titles
- **Signal Emerald** `#10B981` — Positive delta badges and primary sparkline
- **Cobalt Metric** `#3B82F6` — Secondary chart series accent

## Typography
- **Display** — Inter (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 16px Bento grid gutters, 24px card internal padding, 1360px max container width.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp SVG micro-visualizations, tabular typography, and subtle grid lines; zero external images.

## Shapes
- Border radius: 16px Bento cards, 8px inner badges, 999px timeframe pills. (token: `full`)

## Components
- Global Telemetry Control Bar (Compact top studio toolbar)
- 12-Card Interactive Bento Grid (12-column responsive Bento grid)
- Slide-Over TSX & Prompt Inspector (Right slide-over sheet)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: No cluttered chart legends or overlapping axis labels; every card must read cleanly in 1 second.

## Motion
- Smooth 280ms SVG path morph and bar height spring when switching 7D/30D/90D/1Y timeframes
- Instant crosshair tracking tooltip on sparklines and heatmaps

## Imagery
Pure crisp SVG micro-visualizations, tabular typography, and subtle grid lines; zero external images.

## Tone
Swiss precision data typography: tabular numerals, crisp hairline borders, quiet ceramic light and deep slate dark themes.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-metric-cards-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
