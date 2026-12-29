---
name: "Cap Table SAFE Dilution Modeler"
rounded: "none"
colors:
  archival_daylight_paper: "#F4F5F2"
  ledger_pure_white: "#FFFFFF"
  swiss_slate_ink: "#101720"
  steel_metadata_ink: "#4B5563"
  swiss_cobalt: "#1D4ED8"
  treasury_emerald: "#047857"
  signal_vermilion: "#D94826"
  ledger_violet: "#6D28D9"
  hairline_rule: "#D7DBD4"
typography:
  swiss_geometric_display_headings_kpi_values_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  navigation_labels_form_controls_tooltips_analytical_body_text: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  tabular_currency_figures_share_counts_valuation_caps_percentages_markdown_preview: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-width max-w-[1440px] Swiss modular grid with 20px–24px desktop gutters and 1px hairline cell partitions; collapses cleanly into a single-column stacked layout with 16px horizontal padding and horizontally scrollable tabular data tables at 390x844 mobile."
radius: "Architectural Swiss crispness: 4px panel corners, 2px data bar segments, 6px primary action buttons, and sharp 1px #D7DBD4 borders with zero heavy drop shadows."
---

# Cap Table SAFE Dilution Modeler — Design System

## Overview
A Daylight Swiss interactive cap table and SAFE dilution modeling workbench ([BRAND]) pre-loaded for [COMPANY_NAME] (co-founded by [FOUNDER_PAIR], primary priced round [PRIMARY_ROUND], denominated in [CURRENCY]). Combines a live Pre-Money and Post-Money SAFE conversion calculator, round-by-round dilution workbench, option pool shuffle simulator, code-drawn SVG ownership and exit proceeds waterfalls, and working CSV plus Markdown term-sheet exporters.

- Audience: Early-stage startup founders, seed and Series A investors, startup finance operators, and indie SaaS builders modeling fundraising dilution.
- Tone: Daylight Swiss financial precision — archival paper surfaces, 1px architectural hairlines, strict tabular numerals, decisive Cobalt/Emerald/Vermilion data semantics, and calm editorial clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Daylight Paper** `#F4F5F2` — Primary matte Swiss daylight page canvas
- **Ledger Pure White** `#FFFFFF` — Cap table ledger sheets, parameter panels, and SVG chart frames
- **Swiss Slate Ink** `#101720` — Primary headings, active tabular numerals, and strong Swiss labels
- **Steel Metadata Ink** `#4B5563` — Column captions, SVG axis ticks, formula annotations, and muted labels
- **Swiss Cobalt** `#1D4ED8` — Founder Common equity band, active view tabs, range slider fills, and primary Export CTA
- **Treasury Emerald** `#047857` — SAFE conversion & Series A Preferred equity band, positive savings badges, and MOIC highlights
- **Signal Vermilion** `#D94826` — Option pool shuffle dilution delta, liquidation overhang callouts, and high-dilution warnings
- **Ledger Violet** `#6D28D9` — Series B Preferred share class in stacked SVG ownership and exit proceeds charts
- **Hairline Rule** `#D7DBD4` — Crisp 1px structural borders defining every Swiss grid cell and table divider

## Typography
- **Swiss geometric display headings, KPI values & brand wordmark** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Navigation labels, form controls, tooltips & analytical body text** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Tabular currency figures, share counts, valuation caps, percentages & Markdown preview** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-width max-w-[1440px] Swiss modular grid with 20px–24px desktop gutters and 1px hairline cell partitions; collapses cleanly into a single-column stacked layout with 16px horizontal padding and horizontally scrollable tabular data tables at 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn interactive SVG financial graphics: a 4-stage stacked Ownership Waterfall chart with connector guide lines, a continuous Exit Proceeds Payout Curve with interactive valuation crosshair, a compact Swiss geometric ledger logo mark, and crisp color-keyed share class swatches.

## Shapes
- Border radius: Architectural Swiss crispness: 4px panel corners, 2px data bar segments, 6px primary action buttons, and sharp 1px #D7DBD4 borders with zero heavy drop shadows. (token: `none`)

## Components
- Swiss Top Ledger Bar & Scenario Switcher (Horizontal 3-zone flex bar on desktop; compact 2-row header with horizontally scrollable view pills and icon+label export button on 390px mobile with zero overflow.)
- Hero KPI Ledger Strip & Live Ownership Waterfall SVG (12-column asymmetric Swiss split grid (`lg:grid-cols-12`) on 1440x900 desktop; clean vertical stack with responsive full-width SVG viewBox on 390x844 mobile.)
- Interactive Modeling Controls: SAFE Stack, Priced Rounds & Option Pool Shuffle (Structured vertical stack of 1px hairline control modules with aligned label + monospace readout headers above each custom range slider.)
- Live Cap Table Ledger Table by Shareholder Class (Architectural Swiss ledger table with sticky header, 1px horizontal hairlines, right-aligned tabular numerals, and responsive horizontal scroll wrapper on mobile.)
- Exit Proceeds Waterfall SVG & Shareholder Payout Matrix (12-column split card on desktop; vertically stacked SVG curve and payout table on mobile.)
- Live Markdown Term-Sheet Preview, Export Suite & Minimal Footer (Clean split preview card with monospace document pane and fixed action toolbar; minimalist single-row footer.)

## Do's and Don'ts
- Don't: Always set base: './' and build: { sourcemap: false } in vite.config.ts so dist/index.html uses relative ./assets/... paths with no source maps.
- Don't: Never load external CDN scripts, stylesheets, or Google Fonts URLs — bundle all fonts locally with @fontsource packages.
- Don't: Never build a backend, auth wall, or external API calls; all equity math, localStorage persistence, CSV export, and Markdown export must run 100% client-side.
- Don't: Never output bare href="./" links; use semantic <button> elements or href="#" with preventDefault for tabs, modals, and actions.
- Don't: Never mention real cap table platforms, accelerators, venture funds, law firms, or real startup brands anywhere in UI copy, placeholders, or sample tranches.
- Don't: Never display calendar years, months, or dated timestamps anywhere in the UI — label stages cleanly as Formation, Pre-Seed SAFE, Series A, Series B, and relative vesting terms like Month 18 of 48.
- Don't: Never include VibeFather branding, pricing, or platform copy inside the demo interface (only the optional [CREDIT] footer slot).
- Don't: Never hide sections with clip-path or opacity:0 scroll observers that risk blank panels; render all primary KPIs and charts visible immediately on load at both 1440x900 desktop and 390x844 mobile.

## Motion
- 180ms ease-out SVG bar height, stacked segment position, and exit curve transitions whenever sliders or SAFE inputs update
- Crisp 120ms active-tab underline glide and subtle hairline highlight tint when cap table rows recalculate
- Respect prefers-reduced-motion by disabling bar and drawer transitions for instant numeric feedback

## Imagery
100% code-drawn interactive SVG financial graphics: a 4-stage stacked Ownership Waterfall chart with connector guide lines, a continuous Exit Proceeds Payout Curve with interactive valuation crosshair, a compact Swiss geometric ledger logo mark, and crisp color-keyed share class swatches.

## Tone
Daylight Swiss financial precision — archival paper surfaces, 1px architectural hairlines, strict tabular numerals, decisive Cobalt/Emerald/Vermilion data semantics, and calm editorial clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/cap-table-safe-dilution-modeler · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
