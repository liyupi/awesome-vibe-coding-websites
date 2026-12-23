---
name: "Founder Annual Report Editorial Deck"
rounded: "full"
colors:
  cotton_paper: "#F7F4EE"
  boardroom_dark: "#0E1312"
  forest_ink: "#121716"
  institutional_emerald: "#0B6B4F"
  burnished_brass: "#C4882B"
typography:
  display: { family: "Instrument Serif", weights: [400] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Balanced 16:9 presentation grid with 56px desktop / 20px mobile outer margins and crisp 1px editorial rules."
radius: "10px chart cards, 999px floating deck controls."
---

# Founder Annual Report Editorial Deck — Design System

## Overview
Build a museum-grade **12-Slide Editorial Annual Report & Investor Keynote Deck** for '[COMPANY_NAME]' titled '[REPORT_TITLE]' highlighting '[ARR_FIGURE]' ARR ('[GROWTH_RATE]'). Warm archival editorial palette (`#F7F4EE` fine cotton paper, `#121514` deep forest charcoal ink, `#0B6B4F` institutional emerald accent, `#C88A2E` burnished brass secondary highlight) with zero calendar years! Features crisp 16:9 presentation framing, smooth slide choreography, interactive data visualizations on key slides, keyboard (`←/→/Space/G/N`) navigation, 12-slide Thumbnail Overview Drawer, Presenter Notes & Speaking Timer panel, Theme Switch (`Cotton Paper` / `Boardroom Dark`), and clean 16:9 landscape `@media print` CSS so pressing Print yields a board-ready PDF deck: (01) Cover Monograph (`[COMPANY_NAME]` · `[REPORT_TITLE]`); (02) Executive Letter & 3 Defining Milestones; (03) Headline Financial Snapshot (`[ARR_FIGURE]`, `[GROWTH_RATE]`, 134% Net Dollar Retention, 82% Gross Margin); (04) Interactive Quarterly ARR Trajectory Chart (hover tooltips + toggleable Segment breakdown); (05) Product Velocity & Architecture Shipments; (06) Customer Cohort Retention Heatmap; (07) Interactive Unit Economics & Payback Simulator (adjust CAC/Expansion sliders live during Q&A!); (08) Global Footprint & Enterprise Mix; (09) Customer Case Studies (3 editorial proof cards); (10) Strategic Roadmap (Next 4 Quarters — no calendar years); (11) Capital Allocation & Runway Discipline; (12) Closing Thesis & Contact Colophon.

- Audience: Startup founders, CFOs, investor-relations leads, and design studios delivering board and annual decks.
- Tone: Stripe Press meets Swiss financial monograph: calm authority, generous margins, tabular financial typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cotton Paper** `#F7F4EE` — Warm editorial light slide canvas
- **Boardroom Dark** `#0E1312` — Optional dark presentation mode
- **Forest Ink** `#121716` — Primary serif titles and body text
- **Institutional Emerald** `#0B6B4F` — Primary chart series, positive deltas, and rules
- **Burnished Brass** `#C4882B` — Secondary benchmark highlights

## Typography
- **Display** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Balanced 16:9 presentation grid with 56px desktop / 20px mobile outer margins and crisp 1px editorial rules.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp SVG editorial charts, tabular KPI grids, and hairline layout rules; zero stock photography.

## Shapes
- Border radius: 10px chart cards, 999px floating deck controls. (token: `full`)

## Components
- 16:9 Editorial Slide Stage (Centered 16:9 full-viewport presentation canvas)
- Floating Presenter Bar, Overview & Notes (Floating bottom control bar + overlay drawers)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Zero calendar years (no 2024/2025/2026) anywhere in slide titles, axes, or presenter notes — use Q1–Q4, Year 1–Year 4, or Epoch labels.

## Motion
- Refined 260ms slide crossfade with subtle typographic lift
- Smooth SVG hover highlights on ARR bars and cohort cells

## Imagery
Pure crisp SVG editorial charts, tabular KPI grids, and hairline layout rules; zero stock photography.

## Tone
Stripe Press meets Swiss financial monograph: calm authority, generous margins, tabular financial typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/founder-annual-report-editorial-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
