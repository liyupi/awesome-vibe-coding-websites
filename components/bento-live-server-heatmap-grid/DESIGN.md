---
name: "Bento Live Server Heatmap Grid"
rounded: "full"
colors:
  deep_obsidian_stage: "#070A10"
  bento_telemetry_surface: "#0D121B"
  recessed_matrix_well: "#090D14"
  technical_hairline_border: "#1C2535"
  idle_cell_slate: "#131A26"
  emerald_peak_ramp: "#10B981"
  cyan_peak_ramp: "#06B6D4"
  amber_peak_ramp: "#F59E0B"
  crisp_telemetry_white: "#F1F5F9"
  muted_axis_slate: "#8896AC"
typography:
  card_header_title_palette_labels_kpi_captions_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  cluster_id_floating_cell_metric_tooltip_axis_coordinates_kpi_figures_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE compact dark bento heatmap card (width clamp(540px, 48vw, 660px) on desktop, padding 22px–24px) centered over generous #070A10 obsidian whitespace. The 16×7 grid uses uniform square/near-square cells (26px–30px desktop with 5px gap) and crisp top clearance inside the matrix well so the floating tooltip never crowds the header. Mobile 390x844 spans calc(100vw - 24px) with compact responsive 16-column cells (14px–16px cells, 3px gap), clean wrapping header pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "22px dark bento outer card shell with 1px technical border; 14px recessed matrix well and bottom KPI micro-tiles; 6px desktop (3px mobile) calibrated heatmap cells; 10px floating inspection tooltip; 9999px segmented range tabs, palette switcher pills, status badge, and bottom-right corner chrome capsule."
---

# Bento Live Server Heatmap Grid — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#070A10) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE ultra-clean bento observability card featuring a 16×7 (112-cell) live server throughput heatmap matrix with 5 calibrated intensity levels, a smooth floating inspection tooltip reporting exact hovered or selected cell metrics (e.g. 'Slot 14 · 4,210 req · 12ms p99'), segmented range tabs ('7D', '30D', '90D'), a 3-color palette switcher ('Emerald', 'Cyan', 'Amber'), live tabular KPI micro-tiles, and subtle gesture-gated Web Audio hover micro-ticks. Audio mute, Controls popover (Live Pulse Shimmer toggle, Inspect Peak Cell, Reset View), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Developer infrastructure teams, observability startups, and frontend engineers building dark bento telemetry widgets and contribution/load heatmaps in React and Tailwind CSS.
- Tone: Technical dark bento precision, crisp observability telemetry, calm optical hierarchy, and snappy developer utility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#070A10` — Uniform 100dvh pure solid studio canvas
- **Bento Telemetry Surface** `#0D121B` — Centered observability bento card shell and corner chrome capsule
- **Recessed Matrix Well** `#090D14` — 16x7 heatmap container bay, segmented tab track, and KPI micro-tiles
- **Technical Hairline Border** `#1C2535` — 1px outer card border, inner bento rules, and cell borders
- **Idle Cell Slate** `#131A26` — Heatmap intensity Level 0 base cell fill across all palettes
- **Emerald Peak Ramp** `#10B981` — Default Emerald palette primary intensity accent (#0D3B2E -> #34D399)
- **Cyan Peak Ramp** `#06B6D4` — Cyan palette intensity accent (#0C3347 -> #38BDF8)
- **Amber Peak Ramp** `#F59E0B` — Amber palette intensity accent (#3D280A -> #FBBF24)
- **Crisp Telemetry White** `#F1F5F9` — Cluster headline, floating tooltip readout, and KPI values (>15:1 contrast)
- **Muted Axis Slate** `#8896AC` — Row shard labels (N01–N07), slot indices, legend captions, and inactive tabs (>5.7:1 contrast)

## Typography
- **Card header title, palette labels, KPI captions & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Cluster ID, floating cell metric tooltip, axis coordinates, KPI figures & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE compact dark bento heatmap card (width clamp(540px, 48vw, 660px) on desktop, padding 22px–24px) centered over generous #070A10 obsidian whitespace. The 16×7 grid uses uniform square/near-square cells (26px–30px desktop with 5px gap) and crisp top clearance inside the matrix well so the floating tooltip never crowds the header. Mobile 390x844 spans calc(100vw - 24px) with compact responsive 16-column cells (14px–16px cells, 3px gap), clean wrapping header pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code bento telemetry grid with calibrated CSS luminance tokens, crisp Lucide vector icons, and zero external images or chart CDNs.

## Shapes
- Border radius: 22px dark bento outer card shell with 1px technical border; 14px recessed matrix well and bottom KPI micro-tiles; 6px desktop (3px mobile) calibrated heatmap cells; 10px floating inspection tooltip; 9999px segmented range tabs, palette switcher pills, status badge, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Deep Obsidian Pure Studio Stage (min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Bento Telemetry Header, Range Tabs & Palette Switcher (flex items-start sm:items-center justify-between gap-3 flex-wrap.)
- 16×7 Calibrated Throughput Matrix & Floating Metric Tooltip (mt-4 relative rounded-[14px] bg-[#090D14] border border-[#1C2535] px-3.5 pt-12 pb-4 sm:px-5 sm:pt-12 sm:pb-5.)
- Tabular Summary KPI Strip & 5-Level Intensity Legend (mt-4 pt-3.5 border-t border-[#1C2535] flex items-center justify-between gap-3 flex-wrap.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, observability sidebar, marketing hero copy, or page footer outside the centered bento heatmap card.
- Don't: Do NOT paint viewport-wide radial gradients, dot grids, or vignettes touching the perimeter of the #070A10 deep obsidian canvas; keep the outer viewport strictly uniform solid #070A10.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or specific calendar dates on axes, headers, or tooltips; use relative slots (Slot 01–16) and relative ranges (7D, 30D, 90D).
- Don't: Do NOT allow the floating inspection tooltip to clip outside the card boundaries when hovering leftmost or rightmost columns.
- Don't: Do NOT make external network requests, load CDN chart libraries or fonts, or import external audio files; synthesize hover micro-ticks via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside ServerHeatmapCard.tsx or the exported Copy TSX snippet.

## Motion
- Floating tooltip glide: 150ms cubic-bezier(0.22, 1, 0.36, 1) position tracking smoothly gliding the metric pill above whichever of the 112 cells is hovered or focused.
- Range window cascade: 280ms subtle column-staggered luminance morph across the 16×7 matrix when switching between 7D, 30D, and 90D datasets.
- Palette switch transition: 220ms synchronized color transition updating all 5 intensity levels, legend swatches, and focus ring across Emerald, Cyan, and Amber.
- Cell hover focus & micro-tick: 120ms crisp inner highlight ring + subtle scale(1.08) on the hovered cell paired with throttled gesture-gated Web Audio hover ticks.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, live shimmer pauses and cell/tooltip transitions resolve cleanly.

## Imagery
100% pure code bento telemetry grid with calibrated CSS luminance tokens, crisp Lucide vector icons, and zero external images or chart CDNs.

## Tone
Technical dark bento precision, crisp observability telemetry, calm optical hierarchy, and snappy developer utility.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-server-heatmap-grid · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
