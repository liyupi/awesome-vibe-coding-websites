---
name: "Interactive Sortable Data Table"
rounded: "full"
colors:
  deep_obsidian_canvas: "#080B10"
  carbon_bento_surface: "#0E131B"
  elevated_slate_well: "#141B26"
  precision_steel_hairline: "#1F2937"
  crisp_titanium_ink: "#F1F5F9"
  cool_slate_secondary: "#8B98AD"
  signal_cyan_accent: "#38BDF8"
  healthy_emerald_dot: "#10B981"
  canary_amber_signal: "#F59E0B"
  degraded_coral_alert: "#F43F5E"
typography:
  table_card_heading_bulk_action_labels_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  status_pills_search_input_filter_tabs_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  service_ids_region_codes_versions_p95_ms_uptime_req_s_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE dark bento telemetry table card dead-center over generous #080B10 obsidian whitespace. Desktop card width clamp(760px, 68vw, 940px) with 22px header padding, 14px toolbar bento gap, 54px comfortable / 44px compact row height, >=44px interactive touch targets on sort headers, filter pills, checkboxes, and bulk bar triggers. Mobile 390x844 spans calc(100vw - 24px) with clean internal responsive layout and 0px viewport horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "18px dark bento outer card enclosure with 1px #1F2937 hairline border and subtle obsidian drop shadow; 10px search well and segmented filter rail; 6px custom checkboxes and micro-bars; 9999px status pills, floating bulk-action dock bar, and bottom-right corner chrome capsule."
---

# Interactive Sortable Data Table — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#080B10) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE ultra-clean dark bento developer deployment and telemetry table card containing 6 realistic fictional cloud service rows with clickable sortable column headers (driving smooth FLIP animated row reordering), segmented status filter pills ('All', 'Healthy', 'Canary', 'Degraded') with live row counters, a live search input, and multi-row checkbox selection (plus tri-state select-all) popping a sleek floating bulk-action bar ('Restart', 'Export CSV', 'Clear'), paired with crisp gesture-gated Web Audio click ticks. Mute toggle, Controls popover (density Comfortable/Compact, pre-select demo rows, reset), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend engineers, developer-tools founders, and product designers shipping high-density dark data tables with fluid sorting and bulk workflows in React and Tailwind CSS.
- Tone: Deep obsidian engineering precision, dark bento structural clarity, tabular monospace discipline, and restrained tactile craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Canvas** `#080B10` — Default uniform 100dvh pure solid studio stage backdrop
- **Carbon Bento Surface** `#0E131B` — Centered dark telemetry table card shell and floating bulk-action dock
- **Elevated Slate Well** `#141B26` — Toolbar search input, segmented pill rail, hovered row tint, and corner chrome pill
- **Precision Steel Hairline** `#1F2937` — 1px outer card border, bento compartment dividers, and table row borders
- **Crisp Titanium Ink** `#F1F5F9` — Table title, service names, active sort headers, and primary metrics (>14:1 contrast)
- **Cool Slate Secondary** `#8B98AD` — Column headers, region tags, version hashes, and inactive filter labels (>6.0:1 contrast)
- **Signal Cyan Accent** `#38BDF8` — Active sort arrow, checked checkbox fill, selected row hairline tint, and restarting state
- **Healthy Emerald Dot** `#10B981` — Healthy status pill dot/text, low-latency micro-bar, and export confirmation
- **Canary Amber Signal** `#F59E0B` — Canary rollout status badge, mid-latency micro-bar, and subtle canary wash
- **Degraded Coral Alert** `#F43F5E` — Degraded status badge, high-latency micro-bar, and elevated error indicator

## Typography
- **Table card heading, bulk action labels & drawer headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Status pills, search input, filter tabs & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Service IDs, region codes, versions, P95 ms, uptime %, req/s & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE dark bento telemetry table card dead-center over generous #080B10 obsidian whitespace. Desktop card width clamp(760px, 68vw, 940px) with 22px header padding, 14px toolbar bento gap, 54px comfortable / 44px compact row height, >=44px interactive touch targets on sort headers, filter pills, checkboxes, and bulk bar triggers. Mobile 390x844 spans calc(100vw - 24px) with clean internal responsive layout and 0px viewport horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code dark bento borders, proportional SVG/CSS latency micro-bars, crisp status dots, custom vector checkboxes, and Lucide icons — zero raster images, external fonts, or remote URLs.

## Shapes
- Border radius: 18px dark bento outer card enclosure with 1px #1F2937 hairline border and subtle obsidian drop shadow; 10px search well and segmented filter rail; 6px custom checkboxes and micro-bars; 9999px status pills, floating bulk-action dock bar, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Deep Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#080B10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Bento Card Header, Status Filter Pills & Live Search (px-5 pt-5 pb-4 sm:px-6 border-b border-[#1F2937]; toolbar mt-4 flex flex-col md:flex-row md:items-center md:justify-between gap-3.)
- Sortable 6-Row Telemetry Grid with FLIP Reorder (w-full overflow-x-auto; table rows divided by 1px #1F2937 hairlines with subtle #141B26 hover tint and #38BDF8/8 selected row tint.)
- Floating Multi-Select Bulk Action Bar (Anchored cleanly inside the card's relative container (bottom-3 left-1/2 -translate-x-1/2 z-20) as a compact rounded-full bar with border-[#2B374B] bg-[#101722]/95 backdrop-blur-md shadow-2xl.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, dashboard sidebar, marketing hero copy, or page footer outside the centered telemetry table card.
- Don't: Do NOT paint viewport-wide radial gradients, glowing nebula halos, or vignette borders touching the perimeter of the #080B10 deep obsidian stage; keep the outer viewport strictly uniform solid #080B10.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in service rows, version tags, or CSV exports.
- Don't: Do NOT use real cloud vendor names, service trademarks, or copied table component code.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize click ticks purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow viewport horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside SortableTelemetryTable.tsx or the exported Copy TSX snippet.

## Motion
- FLIP row reorder animation: 260ms cubic-bezier(0.22, 1, 0.36, 1) GPU-accelerated translateY glide whenever column sort key, sort direction, or status filter changes.
- Floating bulk-action dock entrance: 220ms cubic-bezier(0.22, 1, 0.36, 1) spring slide-up (translateY 16px to 0, scale 0.96 to 1, opacity 0 to 1) whenever >=1 row checkbox is checked.
- Segmented status filter transition: 160ms crisp pill elevation highlight and live filtered row transition.
- Rolling restart feedback: subtle 1100ms cyan pulse shimmer across restarted rows followed by crisp healthy/refreshed metric settle.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, FLIP gliding and bulk dock motion switch cleanly without spring translation.

## Imagery
100% pure code dark bento borders, proportional SVG/CSS latency micro-bars, crisp status dots, custom vector checkboxes, and Lucide icons — zero raster images, external fonts, or remote URLs.

## Tone
Deep obsidian engineering precision, dark bento structural clarity, tabular monospace discipline, and restrained tactile craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-sortable-data-table · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
