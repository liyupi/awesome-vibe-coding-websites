---
name: "Mobile Flash Receipt OCR Scanner App"
rounded: "full"
colors:
  swiss_alabaster: "#F4F5F2"
  thermal_paper_white: "#FFFFFF"
  grid_hairline: "#E4E6E0"
  carbon_graphite: "#111315"
  optical_vermilion: "#E63B2E"
  ledger_cobalt: "#1D5BFF"
  verified_emerald: "#0F9D6E"
  slate_caption: "#646B73"
typography:
  swiss_display_headers_and_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_workspace_ui_body_and_forms: { family: "Inter", weights: [400, 500, 600, 700] }
  receipt_thermal_lines_tax_figures_totals_ocr_json: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px Swiss baseline grid inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px horizontal padding, 12px vertical card spacing, >=44px touch targets on bottom navigation and interactive controls."
radius: "28px outer desktop showcase frame, 18px camera viewfinder module, 12px expense ledger cards and action buttons, 6px OCR bounding boxes and category chips, 999px status pills."
---

# Mobile Flash Receipt OCR Scanner App — Design System

## Overview
A mobile-first flash receipt OCR capture simulator, auto-categorized business expense ledger, interactive cycle budget donut, and one-tap reimbursement batch app for [BRAND] ([WORKSPACE]). Renders as an edge-to-edge native mobile shell at 640px and below, and inside an unbranded Swiss architectural mobile showcase frame with synced live OCR telemetry on desktop.

- Audience: Consultants, startup founders, remote field staff, freelancers, and product designers building clean mobile fintech and expense tools.
- Tone: Swiss calm-workspace clarity — crisp paper-and-ink hierarchy, tabular numeric rigor, optical scanner precision, and zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Swiss Alabaster** `#F4F5F2` — Desktop studio canvas and subtle recessed panel fill
- **Thermal Paper White** `#FFFFFF` — Primary mobile app shell surface and expense cards
- **Grid Hairline** `#E4E6E0` — 1px architectural dividers, card borders, and chart tracks
- **Carbon Graphite** `#111315` — Primary typography, dark optical viewfinder chassis, high-contrast pills
- **Optical Vermilion** `#E63B2E` — OCR laser sweep, corner viewfinder reticles, primary flash-scan button, policy flags
- **Ledger Cobalt** `#1D5BFF` — Active category badges, primary donut segment, selection highlights
- **Verified Emerald** `#0F9D6E` — OCR confidence lock pills, compliant badges, submitted batch stamp
- **Slate Caption** `#646B73` — Secondary labels, relative timestamps, tax metadata

## Typography
- **Swiss display headers and section titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Clean workspace UI body and forms** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Receipt thermal lines, tax figures, totals, OCR JSON** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px Swiss baseline grid inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px horizontal padding, 12px vertical card spacing, >=44px touch targets on bottom navigation and interactive controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn SVG visuals with zero external requests: four crisp serrated-edge vector thermal paper receipts with tabular line items and subtle paper crease shading, viewfinder optical corner reticles and OCR field bounding overlays, an interactive multi-segment SVG cycle budget donut chart with animated arcs, and a seven-day spend velocity bar chart.

## Shapes
- Border radius: 28px outer desktop showcase frame, 18px camera viewfinder module, 12px expense ledger cards and action buttons, 6px OCR bounding boxes and category chips, 999px status pills. (token: `full`)

## Components
- Responsive Shell & Desktop Swiss Showcase (Mobile: fixed flex-col h-[100dvh] w-full overflow-x-hidden bg-white. Desktop (>=1024px): balanced 3-column studio grid (1fr minmax(390px,402px) 1fr) centered inside min-h-screen px-10 py-6 with zero clipped elements at 1440x900.)
- Top Workspace Header (Sticky 54px bar with Thermal Paper White (#FFFFFF) fill and 1px Grid Hairline (#E4E6E0) bottom divider.)
- Flash OCR Viewfinder & Live Field Extractor (Stacked mobile workspace: compact 230px optical viewfinder module on top, horizontal sample selector strip, and crisp bordered Swiss form card below with 2-column monospace currency grid.)
- Auto-Categorized Expense Ledger & Slip Inspector (Sticky filter header above a crisp 1px-divided vertical Swiss ledger list with left category color dot, bold merchant title, mono relative timestamp, right-aligned tabular amount, and status pill.)
- Interactive Cycle Budget Donut & Tax Summary (Centered 196px SVG donut ring with tabular center readout, interactive 4-row category legend table, 2-column KPI strip, and compact velocity bar card.)
- One-Tap Reimbursement Batch & Offline Export (Clean structured manifest card with double hairline Swiss header rule, tabular totals footer, prominent submit button, and collapsible past-submissions history list.)

## Do's and Don'ts
- Don't: No real expense platforms, accounting software vendors, card networks, coffee chains, airlines, or smartphone brand names anywhere in code, copy, or labels.
- Don't: No calendar dates or years anywhere on the frontend UI — use relative labels like Today, Yesterday, 2 days ago, Cycle Budget, and D1–D7.
- Don't: No recognizable commercial smartphone hardware silhouettes on desktop (no camera notches, no dynamic islands, no hardware side buttons, no OS carrier/battery bars); keep desktop presentation a clean unbranded Swiss viewport frame, and make <=640px pure edge-to-edge full-bleed with 0px horizontal overflow.
- Don't: No external network requests, CDN fonts, external images, external audio files, or backend API calls; bundle everything locally into dist/.
- Don't: No source maps in production build (build.sourcemap: false) and use relative Vite asset paths (base: './').
- Don't: No empty initial states: open directly on the active OCR viewfinder with a pre-loaded thermal receipt and pre-populated 6-item expense ledger.
- Don't: No unmuted auto-playing audio: unlock Web Audio API only after a user gesture and keep a visible mute toggle in the header.
- Don't: No mention of VibeFather or any competitors anywhere in the app copy except the optional discreet [CREDIT] link.

## Motion
- Smooth 1.8s Optical Vermilion laser scanline sweep across the receipt preview inside the dark viewfinder (paused under prefers-reduced-motion)
- 180ms brief white shutter flash pulse plus staggered 90ms highlight reveal of extracted Merchant, Tax, and Total bounding boxes when Flash Scan is tapped
- 240ms cubic-bezier(0.22, 1, 0.36, 1) tab panel transitions and interactive SVG donut segment stroke-dashoffset morphing
- Crisp spring stamp animation (scale 1.18 -> 1, -4deg rotation) when submitting a reimbursement batch

## Imagery
100% bespoke code-drawn SVG visuals with zero external requests: four crisp serrated-edge vector thermal paper receipts with tabular line items and subtle paper crease shading, viewfinder optical corner reticles and OCR field bounding overlays, an interactive multi-segment SVG cycle budget donut chart with animated arcs, and a seven-day spend velocity bar chart.

## Tone
Swiss calm-workspace clarity — crisp paper-and-ink hierarchy, tabular numeric rigor, optical scanner precision, and zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-flash-receipt-ocr-scanner-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
