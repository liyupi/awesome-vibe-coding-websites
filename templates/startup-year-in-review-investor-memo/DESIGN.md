---
name: "Startup Year in Review Investor Memo"
rounded: "full"
colors:
  daylight_mist: "#F4F6FA"
  frosted_daylight: "#FFFFFF"
  alpine_slate_well: "#E9EEF6"
  deep_alpine_ink: "#0B1324"
  international_vermilion: "#E03A1E"
  precision_cobalt: "#1D4ED8"
  pine_ledger_emerald: "#0F766E"
  technical_slate: "#4B5972"
  hairline_grid_rule: "#D8E0EC"
typography:
  editorial_display: { family: "Instrument Serif", weights: [400] }
  swiss_grotesque_ui_body: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  financial_telemetry_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Strict 12-column Swiss editorial grid inside a max-w-[1280px] container with 24px desktop gutters, 16px mobile padding, 64px–88px section rhythm separated by crisp 1px #D8E0EC full-bleed rules and 2px #0B1324 section headers, ensuring zero horizontal overflow at 390px mobile."
radius: "Precision architectural radii: 2px on primary Swiss buttons and index tags, 6px on frosted data panels and input wells, 999px on segmented scenario toggle pills only."
---

# Startup Year in Review Investor Memo — Design System

## Overview
An executive-grade interactive annual shareholder and investor memo website for [BRAND] ([SERIES_STAGE]). Built in a crisp Swiss editorial grid with frosted daylight glass cards, it pairs interactive SVG and Canvas financial visualizations (ARR trajectory with Base vs Stretch scenario toggle, Net Dollar Retention waterfall, cohort retention heatmap, and live runway sensitivity calculator) with a Q1-Q4 product shipping timeline, department gratitude wall, next-cycle strategic roadmap, JSON data export, and a publication-grade @media print PDF board packet stylesheet—all driven by a single src/content.ts file.

- Audience: Venture capital partners, board directors, institutional shareholders, and B2B SaaS founders preparing an annual cycle review.
- Tone: Composed, analytical, Swiss-editorial, candid, and grounded in verifiable operational numbers rather than promotional hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist** `#F4F6FA` — Primary page canvas with subtle 24px architectural grid lines
- **Frosted Daylight** `#FFFFFF` — Translucent frosted glass cards (82% opacity, 16px backdrop blur) and print surface
- **Alpine Slate Well** `#E9EEF6` — Recessed segmented control tracks, table headers, and chart bands
- **Deep Alpine Ink** `#0B1324` — Primary display headlines, Swiss 2px structural rules, body copy, and data values
- **International Vermilion** `#E03A1E` — Swiss editorial index accents, Current Cycle ARR series, active states, and benchmark lines
- **Precision Cobalt** `#1D4ED8` — Stretch Plan scenario series, cohort heatmap intensity peaks, and interactive focus rings
- **Pine Ledger Emerald** `#0F766E` — Positive cycle-over-cycle growth deltas, NRR expansion bars, and efficiency attainment pills
- **Technical Slate** `#4B5972` — Secondary captions, chart axis ticks, and methodology footnotes (WCAG AA compliant)
- **Hairline Grid Rule** `#D8E0EC` — 1px Swiss column dividers, card borders, and chart baseline rules

## Typography
- **Editorial Display** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Swiss Grotesque UI & Body** — IBM Plex Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Financial Telemetry Mono** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 12-column Swiss editorial grid inside a max-w-[1280px] container with 24px desktop gutters, 16px mobile padding, 64px–88px section rhythm separated by crisp 1px #D8E0EC full-bleed rules and 2px #0B1324 section headers, ensuring zero horizontal overflow at 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero photographs or stock images. Every visual anchor is drawn in crisp high-DPI inline SVG and HTML Canvas: architectural Swiss drafting grid backdrop, interactive dual-cycle ARR spline and NRR waterfall charts, graduated cohort retention heatmap, custom vector product-release schematics, handwritten SVG executive signatures, and geometric department emblem seals.

## Shapes
- Border radius: Precision architectural radii: 2px on primary Swiss buttons and index tags, 6px on frosted data panels and input wells, 999px on segmented scenario toggle pills only. (token: `full`)

## Components
- Masthead & Scenario Control Bar (Sticky full-width header (64px height) with backdrop-blur-md, 1px #D8E0EC bottom rule, left brand + code, center horizontal nav on desktop (collapsible drawer on < 1024px), right scenario switch + export actions. Includes a 2px Vermilion scroll progress hairline on the bottom edge.)
- Hero Cover & Executive Telemetry Plate (12-column Swiss grid with subtle 24px coordinate grid backdrop: 7 columns left editorial masthead + 4-column compact KPI bar, 5 columns right elevated Frosted Daylight Telemetry Plate with crisp 1px #D8E0EC border and 2px #0B1324 top accent bar. Stacks cleanly at 390px mobile with full-width telemetry card.)
- Founder Shareholder Letter & Diligence Notes (12-column Swiss editorial spread: 4-column sticky left dossier & notes rail (unpinned on mobile) beside an 8-column reading column capped at 66ch measure with 1px vertical divider rule.)
- Interactive ARR Trajectory & NRR Waterfall (Full-width Frosted Daylight analytical card with top segmented control bar, 360px-tall responsive SVG/Canvas visualization viewport with inline legend, dynamic detail strip, and horizontally scrollable tabular-nums ledger on narrow screens.)
- Cohort Retention Heatmap & Expansion Diagnostics (12-column split: 8-column frosted matrix card (clean horizontal scroll wrapper on 390px mobile) and 4-column diagnostic sidebar with SVG mini-chart and key cohort telemetry.)
- Product Shipping Timeline (Q1 to Q4 Ledger) (Top Swiss filter bar followed by a 2-column desktop (1-column mobile) structured release grid anchored by a crisp left vertical quarter index spine.)

## Do's and Don'ts
- Don't: NEVER include any hardcoded four-digit calendar years or specific calendar month-day dates anywhere in copy, charts, tables, metadata, exports, or footers; always use evergreen cycle labels (Prior Cycle, Current Cycle, Next Cycle, Q1-Q4, Cohort C1-C6, Annual Review).
- Don't: NEVER mention any real public or private company names, VC funds, stock tickers, or trademarks; keep all company, customer, investor, and team names 100% fictional.
- Don't: NEVER use bare initials-only circles for people or team cards; use bespoke Swiss geometric SVG emblem seals and handwritten vector signatures.
- Don't: NEVER leave the hero as bare typography on a flat background; anchor the right hero column with the frosted-daylight Executive Telemetry Plate and live SVG sparkline/gauges.
- Don't: NEVER use generic AI clichés such as dark purple-blue neon gradients, floating glowing blobs, emoji icons, or vague filler copy.
- Don't: NEVER load Google Fonts, CDN scripts, external images, or third-party APIs; bundle every font and icon locally so the static dist/ runs completely offline.
- Don't: NEVER ship source maps in dist/ or hardcode root-relative asset paths (always configure Vite base: './').
- Don't: NEVER hide sections behind opacity: 0 or clip-path traps waiting for IntersectionObserver; keep all content readable by default and respect prefers-reduced-motion.
- Don't: NEVER neglect @media print: ensure the printed PDF board packet hides interactive nav/sliders/buttons, forces high-contrast ink on white, preserves SVG charts cleanly, and avoids awkward mid-card page breaks.

## Motion
- Scenario toggle transition: 280ms cubic-bezier(0.22, 1, 0.36, 1) morph of SVG polyline coordinates, KPI tabular counters, and Stretch Plan highlight overlays.
- Interactive chart crosshair & tooltip: instant pointer-tracked vertical Swiss hairline guide with 140ms fade-in frosted data readout card.
- Section entrance & scroll progress: thin 2px top Vermilion reading progress bar tracks scroll depth; content remains 100% visible by default with subtle 240ms opacity/translateY enhancement respecting prefers-reduced-motion.
- Micro-interactions: crisp 150ms hairline border darkening on card hover, spring-like 180ms detent on endorsement button clicks and drawer toggles.

## Imagery
Zero photographs or stock images. Every visual anchor is drawn in crisp high-DPI inline SVG and HTML Canvas: architectural Swiss drafting grid backdrop, interactive dual-cycle ARR spline and NRR waterfall charts, graduated cohort retention heatmap, custom vector product-release schematics, handwritten SVG executive signatures, and geometric department emblem seals.

## Tone
Composed, analytical, Swiss-editorial, candid, and grounded in verifiable operational numbers rather than promotional hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/startup-year-in-review-investor-memo · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
