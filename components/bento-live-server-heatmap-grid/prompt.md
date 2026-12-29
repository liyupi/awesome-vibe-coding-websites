# Bento Live Server Heatmap Grid

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#070A10) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE ultra-clean bento observability card featuring a 16×7 (112-cell) live server throughput heatmap matrix with 5 calibrated intensity levels, a smooth floating inspection tooltip reporting exact hovered or selected cell metrics (e.g. 'Slot 14 · 4,210 req · 12ms p99'), segmented range tabs ('7D', '30D', '90D'), a 3-color palette switcher ('Emerald', 'Cyan', 'Amber'), live tabular KPI micro-tiles, and subtle gesture-gated Web Audio hover micro-ticks. Audio mute, Controls popover (Live Pulse Shimmer toggle, Inspect Peak Cell, Reset View), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Developer infrastructure teams, observability startups, and frontend engineers building dark bento telemetry widgets and contribution/load heatmaps in React and Tailwind CSS.
- Goal: Present one crisp, gallery-clean 16×7 dark bento server heatmap card centered on a pure #070A10 obsidian stage where visitors can sweep across 112 calibrated cells with a smooth floating metric tooltip, switch 7D/30D/90D range windows, and toggle Emerald, Cyan, and Amber intensity ramps with tactile micro-tick audio.
- Tone: Technical dark bento precision, crisp observability telemetry, calm optical hierarchy, and snappy developer utility.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/heatmap.ts, src/lib/heatmapData.ts, src/lib/tickAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/ServerHeatmapCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #070A10 with zero viewport-wide radial gradients, grid lines touching edges, or vignette borders.
  - Build src/lib/heatmapData.ts with deterministic, realistic 16×7 (112-cell) server throughput matrices for each of the 3 segmented time windows ('7D', '30D', '90D', defaulting to '30D'). Ensure ZERO calendar years or calendar dates anywhere — label rows cleanly as 7 edge shards ('N01'..'N07') and columns as 16 time slots ('01'..'16'). Ensure Slot 14 on row N03 (default pre-inspected hotspot cell on load!) carries exact realistic metrics matching 'Slot 14 · 4,210 req · 12ms p99' (using [METRIC_UNIT] for 'req') so the floating tooltip looks immediately alive and authentic on first paint.
  - Calibrate 5 distinct perceptual intensity levels (L0 idle through L4 peak saturation) for all 3 color palettes in src/content.ts: (1) 'Emerald' (default active: #131A26, #0D3B2E, #0F6B4E, #10B981, #34D399), (2) 'Cyan' (#131A26, #0C3347, #0E6085, #06B6D4, #38BDF8), and (3) 'Amber' (#131A26, #3D280A, #78480E, #D97706, #FBBF24). Clicking 'Emerald', 'Cyan', or 'Amber' switches all 112 cells, the active focus glow, status LED, and 5-step legend instantaneously with crisp 240ms color transitions.
  - Engineer the smooth floating inspection tooltip inside the heatmap matrix bay: hovering or clicking/focusing any of the 112 cells smoothly glides the dark translucent glass tooltip (#090E16/95 border #273449 shadow-xl) directly above that cell (automatically clamping horizontal offset left/right within the card container so edge cells never clip, and flipping below for top-row cells!). Display exact structured monospace telemetry: 'Slot {col} · {requests} [METRIC_UNIT] · {p99}ms p99' plus shard badge (e.g. 'N03') and colored intensity dot.
  - Include crisp interactive header controls right inside the bento card: top-left cluster identity ('[BRAND]' eyebrow, '[CLUSTER_NAME]' monospace badge, '[UPTIME_BADGE]' live pill), paired with top-right segmented range tabs ('7D', '30D', '90D') and compact clickable palette switcher pills ('Emerald', 'Cyan', 'Amber') with colored dot swatches.
  - Include a restrained bento footer strip beneath the 16×7 grid containing 3 crisp tabular summary metrics dynamically computed from the active window dataset (Peak Slot Throughput, Median p99 Latency, Total Window Requests) alongside the 5-square calibrated intensity scale ('Idle' [L0..L4] 'Peak').
  - Build src/lib/tickAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): emit ultra-quiet, intensity-mapped micro-ticks (620Hz–1180Hz short 18ms filtered sine ticks throttled to >=45ms intervals) when gliding across cells, plus a crisp tactile detent click on range tab and palette switches.
  - Keep ServerHeatmapCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript component snippet.

## Variables
- [BRAND] — Fictional Edge Infrastructure Brand (default: "Kestrel Edge"). Invented cloud observability or edge routing brand displayed in the card header.
- [CLUSTER_NAME] — Monospace Server Cluster ID (default: "us-east-mesh-01"). Technical cluster identifier shown beside the live status dot.
- [METRIC_UNIT] — Throughput Unit Suffix (default: "req"). Short throughput unit suffix shown inside the floating inspection tooltip (e.g. req, ops, jobs).
- [UPTIME_BADGE] — Live Availability Pill Text (default: "99.98% LIVE"). Compact availability readout in the card header (zero dates or years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-live-server-heatmap-grid in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Obsidian Stage `#070A10` — Uniform 100dvh pure solid studio canvas
- Bento Telemetry Surface `#0D121B` — Centered observability bento card shell and corner chrome capsule
- Recessed Matrix Well `#090D14` — 16x7 heatmap container bay, segmented tab track, and KPI micro-tiles
- Technical Hairline Border `#1C2535` — 1px outer card border, inner bento rules, and cell borders
- Idle Cell Slate `#131A26` — Heatmap intensity Level 0 base cell fill across all palettes
- Emerald Peak Ramp `#10B981` — Default Emerald palette primary intensity accent (#0D3B2E -> #34D399)
- Cyan Peak Ramp `#06B6D4` — Cyan palette intensity accent (#0C3347 -> #38BDF8)
- Amber Peak Ramp `#F59E0B` — Amber palette intensity accent (#3D280A -> #FBBF24)
- Crisp Telemetry White `#F1F5F9` — Cluster headline, floating tooltip readout, and KPI values (>15:1 contrast)
- Muted Axis Slate `#8896AC` — Row shard labels (N01–N07), slot indices, legend captions, and inactive tabs (>5.7:1 contrast)

### Typography
- Card header title, palette labels, KPI captions & Controls UI: Inter (OFL), weights 400/500/600
- Cluster ID, floating cell metric tooltip, axis coordinates, KPI figures & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage displaying ONE compact dark bento heatmap card (width clamp(540px, 48vw, 660px) on desktop, padding 22px–24px) centered over generous #070A10 obsidian whitespace. The 16×7 grid uses uniform square/near-square cells (26px–30px desktop with 5px gap) and crisp top clearance inside the matrix well so the floating tooltip never crowds the header. Mobile 390x844 spans calc(100vw - 24px) with compact responsive 16-column cells (14px–16px cells, 3px gap), clean wrapping header pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 22px dark bento outer card shell with 1px technical border; 14px recessed matrix well and bottom KPI micro-tiles; 6px desktop (3px mobile) calibrated heatmap cells; 10px floating inspection tooltip; 9999px segmented range tabs, palette switcher pills, status badge, and bottom-right corner chrome capsule.
- Motion: Floating tooltip glide: 150ms cubic-bezier(0.22, 1, 0.36, 1) position tracking smoothly gliding the metric pill above whichever of the 112 cells is hovered or focused.
- Motion: Range window cascade: 280ms subtle column-staggered luminance morph across the 16×7 matrix when switching between 7D, 30D, and 90D datasets.
- Motion: Palette switch transition: 220ms synchronized color transition updating all 5 intensity levels, legend swatches, and focus ring across Emerald, Cyan, and Amber.
- Motion: Cell hover focus & micro-tick: 120ms crisp inner highlight ring + subtle scale(1.08) on the hovered cell paired with throttled gesture-gated Web Audio hover ticks.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, live shimmer pauses and cell/tooltip transitions resolve cleanly.
- Imagery: 100% pure code bento telemetry grid with calibrated CSS luminance tokens, crisp Lucide vector icons, and zero external images or chart CDNs.

## Pages & Sections
### [BRAND] — Bento Live Server Heatmap Grid (`index.html`)
1. **Deep Obsidian Pure Studio Stage** — Full-viewport uniform solid deep obsidian canvas (#070A10) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Bento Live Server Heatmap Grid card cleanly.
   Layout: min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #070A10 studio backdrop with zero viewport-wide gradients or edge vignettes.
2. **Bento Telemetry Header, Range Tabs & Palette Switcher** — Top row of the centered #0D121B bento card displaying '[BRAND]' eyebrow, '[CLUSTER_NAME]' title with live pulsing '[UPTIME_BADGE]' pill on the left, paired on the right with interactive segmented range tabs ('7D', '30D', '90D') and compact clickable palette switcher buttons ('Emerald', 'Cyan', 'Amber') featuring miniature colored indicator dots.
   Layout: flex items-start sm:items-center justify-between gap-3 flex-wrap.
   Motion: 180ms smooth active segment transition and synchronized palette color morph.
3. **16×7 Calibrated Throughput Matrix & Floating Metric Tooltip** — Recessed #090D14 heatmap bay displaying the 16-column × 7-row (112 cells) server throughput matrix across 5 calibrated intensity levels with crisp monospace row labels ('N01'–'N07') and slot column ticks ('01'–'16'). Opens already focused on hotspot cell Slot 14 showing the smooth floating glass tooltip ('Slot 14 · 4,210 [METRIC_UNIT] · 12ms p99'), gliding smoothly across every hovered or keyboard-focused cell with subtle throttled Web Audio micro-ticks.
   Layout: mt-4 relative rounded-[14px] bg-[#090D14] border border-[#1C2535] px-3.5 pt-12 pb-4 sm:px-5 sm:pt-12 sm:pb-5.
   Motion: 150ms smooth floating tooltip glide, 120ms cell focus lift, and 280ms range-switch intensity morph.
4. **Tabular Summary KPI Strip & 5-Level Intensity Legend** — Compact bottom row inside the bento card pairing three crisp tabular telemetry readouts computed from the active dataset (Peak Slot, Median p99, Window Volume) with the calibrated 5-level intensity swatch legend ('Idle' to 'Peak').
   Layout: mt-4 pt-3.5 border-t border-[#1C2535] flex items-center justify-between gap-3 flex-wrap.
   Motion: 220ms smooth tabular value transition on 7D/30D/90D switches.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal obsidian bento capsule pill (height 38px, border #1C2535, bg-[#0D121B]/95 backdrop-blur-md) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a compact popover allowing toggling 'Live Load Pulse' (gentle subtle real-time jitter on 2–3 cells), toggling 'Axis Labels', jumping to 'Inspect Peak Slot', and 'Reset View'. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (ServerHeatmapCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for telemetry badges, palette controls, and corner chrome (Activity, Server, Sparkles, SlidersHorizontal, Volume2, VolumeX, Code2, Copy, Check, RotateCcw, X).
- font: Self-hosted via @fontsource/inter (OFL-1.1) and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, observability sidebar, marketing hero copy, or page footer outside the centered bento heatmap card.
- Do NOT paint viewport-wide radial gradients, dot grids, or vignettes touching the perimeter of the #070A10 deep obsidian canvas; keep the outer viewport strictly uniform solid #070A10.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or specific calendar dates on axes, headers, or tooltips; use relative slots (Slot 01–16) and relative ranges (7D, 30D, 90D).
- Do NOT allow the floating inspection tooltip to clip outside the card boundaries when hovering leftmost or rightmost columns.
- Do NOT make external network requests, load CDN chart libraries or fonts, or import external audio files; synthesize hover micro-ticks via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside ServerHeatmapCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-server-heatmap-grid · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
