# Net-Zero Impact Interactive Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive corporate climate and circular manufacturing impact presentation deck for [BRAND] titled [REPORT_SUBTITLE]. Designed like a calm warm-paper editorial monograph paired with frosted daylight presentation controls, featuring keyboard and thumbnail-grid navigation, timed speaker notes, live Scope 1/2/3 emissions comparison, renewable energy mix telemetry, an interactive SVG material circularity flow diagram, a regional plant-by-plant filter, and a dedicated one-slide-per-page landscape @media print stylesheet. Zero calendar years or dates anywhere (strictly Baseline Cycle, Prior Cycle, Current Cycle, and Q1-Q4 Cycle labels).

- Audience: Sustainability leaders, climate-conscious board directors, industrial partners, institutional investors, and ESG analysts reviewing operational decarbonization progress in live presentations or print PDF exports.
- Goal: Transform dense corporate climate and circularity disclosures into a tactile, interactive 16:9 presentation where stakeholders can inspect Scope 1/2/3 abatement math, energy mix, material loops, and plant metrics without leaving the slide stage.
- Tone: Measured, editorial, transparent, and architecturally precise—like an independently audited industrial monograph with calm authority, concrete numbers, and zero greenwashing buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all static assets resolve cleanly via relative paths with zero source maps.
  - Import @fontsource/newsreader (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all 12 slides, speaker notes, Scope 1/2/3 datasets, renewable energy quarterly figures, circularity flow nodes, regional plants, supply-chain rows, and product lifecycle metrics inside src/content.ts so variable swaps rewrite the entire deck cleanly.
  - Store active slide index, presentation timer state, and selected interactive filter states safely in memory/hash (#slide-1 .. #slide-12) so deep-linking slides works cleanly without backend routes.
  - Include a dedicated @media print stylesheet in src/index.css using @page { size: landscape; margin: 0; } that hides all chrome/modals/notes and renders all 12 slides stacked at crisp 16:9 aspect ratio with break-after: page.
  - Provide full prefers-reduced-motion support that replaces slide cross-fades and chart bar sweeps with crisp instant transitions.

## Variables
- [BRAND] — Organization name (default: "VerdantLoop Works"). Fictional circular manufacturing or climate-tech organization name (never a real trademark).
- [REPORT_SUBTITLE] — Deck subtitle (default: "Circular Manufacturing & Net-Zero Impact Report"). Short report theme shown on Slide 01 and in running slide headers.
- [HEADLINE_REDUCTION] — Headline emissions reduction (default: "-42.6%"). Primary net emissions intensity reduction achieved from Baseline Cycle to Current Cycle.
- [RENEWABLE_SHARE] — Renewable electricity share (default: "88.4%"). Percentage of manufacturing electricity sourced from verified renewables.
- [CIRCULARITY_RATE] — Material circularity rate (default: "91.2%"). Share of total production feedstock recovered or looped back into output.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/net-zero-impact-interactive-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Editorial Paper `#F6F3EC` — Primary warm archival cotton slide canvas and page backdrop
- Frosted Parchment `#FFFFFF` — Translucent frosted daylight metric cards, control bar, thumbnail grid, and notes drawer
- Warm Alabaster `#ECE6DA` — Subtle recessed chart trays, inactive filter tracks, and secondary editorial bands
- Deep Spruce `#0F2E24` — Primary display typography, architectural headers, Scope 1 anchor, and high-contrast ink
- Moss Viridian `#1B6B4F` — Primary accent for verified reductions, renewable mix fills, circularity recovery flows, and active progress bar
- Terracotta Copper `#C85A32` — Contrast accent for Baseline Cycle benchmarks, Scope 3 residual load, and key transition alerts
- Mineral Slate `#4E5D57` — Secondary editorial captions, axis legends, plant metadata, and speaker note copy
- Linen Hairline `#D8D0C0` — Crisp 1px architectural grid lines, table borders, and frosted card edges

### Typography
- Editorial Display & Slide Headlines: Newsreader (OFL), weights 400/500/600
- Body Copy, Controls & Annotations: Plus Jakarta Sans (OFL), weights 400/500/600/700
- KPI Figures, Slide Counters & Telemetry: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: 8px architectural grid. On desktop (1440x900), center a crisp 16:9 slide stage (max-w-1280px, generous 48px interior slide padding, thin 44px running header and 52px frosted floating bottom dock) so the entire slide and chrome fit comfortably inside one viewport with zero clipping. On mobile (<=640px, verified at 390x844), present a clean edge-to-edge editorial slide reader with 16px side gutters, stacked scannable cards, touch swipe, and a fixed 60px bottom control bar with >=44px tap targets and zero horizontal overflow.
- Radius: Refined editorial geometry: 16px outer slide frame on desktop, 12px for frosted metric cards and interactive explorer panels, 8px for filter buttons and thumbnail tiles, and 9999px for scope pills and progress bar.
- Motion: 220ms cubic-bezier(0.22, 1, 0.36, 1) subtle directional slide fade and 10px horizontal settle when stepping between slides
- Motion: 260ms smooth SVG bar height, donut arc stroke-dashoffset, and Sankey flow highlight transitions when switching Scope, Quarter, or Plant filters
- Motion: 200ms frosted fade-scale reveal for the Thumbnail Grid (G) overlay and slide-up drawer for Speaker Notes + Live Timer (N)
- Motion: Instant non-animated state swaps whenever prefers-reduced-motion: reduce is active
- Imagery: 100% crisp code-drawn editorial data visualizations and architectural SVG diagrams with zero external images: a multi-ring closed-loop circularity emblem on Slide 01, interactive SVG grouped & waterfall Scope 1/2/3 charts, a quarterly renewable energy ring and stacked bar visualizer, a full SVG closed-loop material Sankey flow diagram, a stylized regional facility network map, closed-water circuit schematic, product carbon bars, and Lucide vector iconography.

## Pages & Sections
### [BRAND] — [REPORT_SUBTITLE] (`index.html`)
1. **Presentation Shell, Keyboard Controls, Grid (G), Notes (N) & Print Mode** — Full-viewport warm editorial presentation host wrapping all 12 slides. Top minimal running strip displays an original geometric double-loop SVG emblem + '[BRAND]', current section kicker, and compact frosted utility pills: 'Grid (G)', 'Notes (N)', 'Print PDF', and 'Fullscreen (F)'. Bottom frosted floating dock displays Previous/Next arrow buttons, clickable 12-segment progress bar, mono slide counter ('01 / 12'), quick chapter jump pills ('Overview', 'Emissions', 'Circularity', 'Plants', 'Roadmap'), and discreet '[CREDIT]' link. Keyboard handler binds ArrowRight/Space (next), ArrowLeft (prev), Home (Slide 01), End (Slide 12), G (toggle 12-slide thumbnail overview modal with instant jump), N (toggle slide-specific speaker notes drawer with live Play/Pause/Reset elapsed presentation timer), F (fullscreen), and Escape (close overlays). Touch swipe left/right navigates slides on mobile.
   Layout: Desktop (1440x900): centered 16:9 stage container (aspect-video max-h-[calc(100vh-128px)] max-w-[1260px]) framed by subtle #D8D0C0 1px border and soft paper elevation on #EDE8DD outer studio mat, with frosted top strip and bottom dock cleanly visible without scrolling. Mobile (390x844): responsive full-width scrollable slide canvas above a sticky 60px frosted navigation dock with >=44px Prev/Next/Grid/Notes buttons and zero horizontal overflow.
   Motion: Smooth 220ms directional slide crossfade; active progress bar smoothly interpolates width; Grid modal opens with crisp 200ms frosted scale-in.
2. **Slide 01 — Cover: Net-Zero & Circular Impact** — Architectural opening slide for [BRAND]. Left column shows mono eyebrow 'CURRENT CYCLE IMPACT MONOGRAPH · INDEPENDENTLY ASSURED', Newsreader H1 '[REPORT_SUBTITLE]', one-sentence thesis ('Closed-loop industrial manufacturing built to cut process carbon, reclaim raw feedstock, and run on verified clean power.'), and a 3-column headline KPI band in JetBrains Mono: '[HEADLINE_REDUCTION] Net Intensity vs Baseline', '[RENEWABLE_SHARE] Renewable Electricity', and '[CIRCULARITY_RATE] Closed-Loop Material Recovery'. Right column features a bold, museum-grade procedural SVG Concentric Circularity & Carbon-Delta Dial illustrating the 3 operational loops (Energy, Polymer & Alloy Recovery, Closed Water) with crisp architectural ticks and live legend callouts. Bottom action row offers 'Begin Deck →' and 'Open 12-Slide Grid (G)'.
   Layout: 12-column asymmetric split inside the 16:9 stage: 7 columns editorial typography + KPI strip on left, 5 columns large architectural SVG closed-loop graphic anchored on right; stacks cleanly on mobile with diagram scaled proportionally.
   Motion: Subtle SVG arc reveal on mount; gentle highlight pulse on loop nodes when hovered.
3. **Slide 02 — Executive Impact Scorecard** — Board-level summary comparing 'Baseline Cycle' against 'Current Cycle' across 4 frosted architectural cards: 'Combined Scope 1+2' (48.2 -> 19.4 kt CO2e, -59.8%), 'Scope 3 Value Chain' (164.0 -> 102.4 kt CO2e, -37.6%), 'Circular Feedstock Share' (44.0% -> [CIRCULARITY_RATE]), and 'Process Water Reclaimed' (38.5% -> 74.8%). Includes an interactive unit toggle pill ('Absolute Volume' vs 'Intensity per Metric Ton') that dynamically updates all 4 cards and comparative sparkbars, plus a concise 'Key Takeaway' editorial callout strip along the bottom.
   Layout: Top header row with Newsreader slide title and interactive unit segmented switch; 2x2 grid of crisp frosted #FFFFFF cards separated by 1px #D8D0C0 hairlines with tabular mono delta badges.
   Motion: 180ms smooth pill switch and animated horizontal comparison bars.
4. **Slide 03 — Interactive Scope 1, 2 & 3 Emissions Explorer** — Signature interactive analytical slide. Visitors can filter by scope ('All Scopes', 'Scope 1 · Direct', 'Scope 2 · Electricity', 'Scope 3 · Supply Chain') and compare 'Baseline Cycle', 'Prior Cycle', and 'Current Cycle' in a large crisp SVG grouped waterfall & abatement chart. Clicking any scope pill updates the SVG chart bars, recalculates the live net abatement badge (e.g. '-90.4 kt CO2e total avoided'), and updates the right-hand 'Primary Reduction Levers' breakdown card (Electrified Thermal Kilns -16.8 kt, Wind & Solar PPAs -12.0 kt, Post-Industrial Feedstock Loop -38.4 kt, Low-Carbon Rail Logistics -23.2 kt) with exact percentage contribution bars.
   Layout: Left 8 columns hold interactive scope filter pills above a high-contrast SVG bar/waterfall chart with tabular axis labels; right 4 columns hold the live Abatement Levers frosted breakdown panel.
   Motion: 260ms smooth SVG bar height and lever fill transitions on filter click.
5. **Slide 04 — Renewable Energy Mix & Quarterly Telemetry** — Interactive clean-power transition slide showing [RENEWABLE_SHARE] renewable share across all manufacturing sites. Features a Q1–Q4 Cycle selector ('Full Cycle', 'Q1 Cycle', 'Q2 Cycle', 'Q3 Cycle', 'Q4 Cycle' — zero calendar years!) driving both a crisp architectural SVG multi-segment donut chart (Wind PPA 38.0%, Onsite Rooftop Solar 31.0%, Regional Hydro Micro-Grid 19.4%, Residual Grid 11.6%) and a paired 4-quarter stacked bar chart. Hovering or clicking any generation source highlights its exact MWh output, contracted PPA duration in cycles, and carbon factor.
   Layout: Split two-column editorial data grid: left holds interactive SVG donut ring with centered tabular mono total ('142.6 GWh'); right holds Q1–Q4 stacked bar comparison and clickable source legend cards.
   Motion: Smooth SVG stroke-dashoffset arc sweep when changing quarterly cycles.
6. **Slide 05 — Interactive Material Circularity Flow Diagram** — Signature interactive SVG Sankey / closed-loop mass-balance diagram tracing 148,000 metric tons of manufacturing throughput. Three input nodes ('Post-Industrial Scrap 54%', 'Post-Consumer Recovery 37.2%', 'Bio-Verified Virgin 8.8%') flow through 'Optical & Thermal Sorting' and 'Closed-Loop Extrusion' into 'Remanufactured Output 91.2%' and 'Energy Recovery 8.8%' with '0.0% Direct Landfill'. Clicking any stage or flow ribbon highlights its upstream and downstream streams in Moss Viridian (#1B6B4F) and populates a live frosted Material Telemetry strip below (purity grade, water saved, virgin resin displaced).
   Layout: Full-width crisp SVG flow diagram occupying 68% of slide height inside a subtle #ECE6DA blueprint frame, paired with an interactive bottom telemetry strip showing exact metrics for the selected flow node.
   Motion: Smooth 220ms opacity dimming on non-selected paths and crisp accent stroke highlight on active stream.
7. **Slide 06 — Interactive Plant-by-Plant Network Explorer** — Facility-level accountability dashboard covering 5 fictional regional plants: 'Cascadia Mill (Portland)' (98% Renewable · 94% Circular · Zero Landfill), 'Northshore Foundry (Duluth)' (86% Renewable · 91% Circular · Closed Water), 'Solstice Polymer Lab (Austin)' (92% Renewable · 89% Circular · Solar Canopy), 'AlpenLoop Works (Graz)' (100% Renewable · 95% Circular · Hydro Powered), and 'FjordCraft Plant (Odense)' (96% Renewable · 92% Circular · District Heat). Visitors filter plants by tier ('All Facilities', '100% Clean Power', '93%+ Circularity', 'Closed-Water Loop') or click any plant card/node on a stylized architectural SVG network diagram to inspect its intensity score, primary feedstock, and Q1–Q4 improvement delta.
   Layout: Top filter chip bar; left 5 columns show selectable frosted plant cards; right 7 columns display an architectural SVG regional node diagram + selected plant telemetry readout card.
   Motion: 180ms active node ring pulse and crisp detail card update when switching facilities.
8. **Slide 07 — Process Heat Electrification & Yard Fleet** — Editorial engineering slide explaining how direct Scope 1 combustion fell 54% across industrial curing and site logistics. Interactive scenario toggle compares 'Baseline Combustion' vs 'Current Electrified' across three visual schematic cards: 'High-Temp Industrial Heat Pumps' (COP 3.6, -11.4 kt), 'Induction Extrusion Lines' (-5.4 kt), and 'Electric Heavy Yard Tractors' (100% electric internal shuttles, zero diesel idling).
   Layout: Header with Baseline/Current comparison toggle; 3 crisp vertical engineering columns with inline technical SVG icons and tabular mono energy-efficiency badges.
   Motion: Smooth state cross-highlight between Baseline and Current efficiency metrics.
9. **Slide 08 — Closed-Water Stewardship & Zero Discharge** — Visual architectural SVG circuit diagram illustrating the 4-stage industrial water loop ('Rainwater Cistern Intake' -> 'Ultrafiltration Membrane' -> 'Closed Cooling Circuit' -> 'Watershed Recharge Return'). Displays 3 prominent tabular metrics: '74.8% Internal Recirculation', '-412M Liters Municipal Draw Reduction', and '5 of 5 Plants Below Discharge Threshold', plus a compact Q1–Q4 Cycle municipal withdrawal trend chart.
   Layout: Top 3-column KPI strip above an asymmetric split pairing the SVG water-circuit schematic (left 7 cols) with the quarterly municipal draw SVG chart (right 5 cols).
   Motion: Clean hover highlights on each filtration stage showing stage recovery yield.
10. **Slide 09 — Supply-Chain Partner Transparency** — Interactive Scope 3 supplier accountability table with category filter tabs ('All Categories', 'Recovered Polymers', 'Recycled Alloys', 'Modular Packaging', 'Inbound Rail & Sea'). Displays 84% audited primary supplier data vs 16% modeled spend-based estimates, with crisp tabular rows showing Category, Primary Data Share, Active Partner Count, Cycle Abatement Delta, and Verification Status badge.
   Layout: Top category filter chips + 84%/16% audited-data progress bar; clean semantic data table inside a frosted card with right-aligned JetBrains Mono figures.
   Motion: Crisp filtered row updates with zero layout shift.
11. **Slide 10 — Product Lifecycle Carbon Ledger** — Cradle-to-gate embodied carbon comparison for 3 flagship circular product lines: 'LoopCore Structural Panel' (1.42 vs 3.85 kg CO2e/kg virgin, -63%), 'AeroCast Molded Housing' (2.18 vs 4.90 kg CO2e/kg, -56%), and 'VervePack Returnable Crate' (0.88 vs 2.40 kg CO2e/kg, -63%). Includes an interactive product selector updating a detailed SVG stacked breakdown (Raw Feedstock, Processing Energy, Packaging, Distribution).
   Layout: Left 4 columns hold selectable product specification cards; right 8 columns hold comparative SVG horizontal stacked bars contrasting [BRAND] Circular vs Virgin Industry Benchmark.
   Motion: 240ms SVG stacked bar width transitions when toggling between the 3 product lines.
12. **Slide 11 — Workforce Safety & Regional Community Dividends** — Human and operational resilience scorecard formatted in a balanced 4-tile editorial bento: '0.38 TRIR Workplace Safety' (62% below sector average), '42 Hours / Technician' (annual green-manufacturing & circular tooling upskilling), '140 Paid Apprenticeships' (regional technical college partnerships), and '1.8% Operating Surplus' (directed to local river-basin restoration funds).
   Layout: Asymmetric 2x2 frosted bento grid with Deep Spruce display numerals, hairline rules, and brief factual context paragraphs.
   Motion: Subtle border elevation on card hover.
13. **Slide 12 — Governance, Assurance & Next-Cycle Roadmap** — Closing executive roadmap organized into 4 crisp sequential milestone columns ('Q1 Cycle · Battery Storage Commissioning', 'Q2 Cycle · 100% Primary Supplier Telemetry', 'Q3 Cycle · Second Closed-Water Foundry', 'Q4 Cycle · 95% Material Circularity Milestone' — strictly cycle labels, zero calendar years!). Bottom governance strip summarizes independent third-party limited assurance scope, offers direct buttons 'Open Slide Grid (G)', 'Print 16:9 PDF Deck', and 'Restart Slide 01', and closes with a discreet '[CREDIT]' line.
   Layout: 4-column horizontal milestone timeline with Moss Viridian progress track above a frosted assurance & export footer band.
   Motion: Clean hover accent on milestone cards; instant trigger for window.print() or slide grid.

## Assets
- icon: Install lucide-react (ISC) for crisp editorial deck controls (chevron-left, chevron-right, layout-grid, file-text, printer, maximize-2, minimize-2, play, pause, rotate-ccw, leaf, factory, droplets, zap, check-circle-2, layers, arrow-right).
- image: Zero external bitmaps. Build all editorial visuals purely in clean SVG and CSS: geometric double-loop SVG emblem, Slide 01 concentric circularity dial, Scope 1/2/3 interactive waterfall/bar charts, renewable energy SVG donut & quarterly stacked bars, Slide 05 interactive SVG closed-loop material Sankey flow diagram, Slide 06 stylized SVG regional plant network map, Slide 08 closed-water circuit schematic, and Slide 10 product lifecycle carbon bars.
- font: Self-host Newsreader, Plus Jakarta Sans, and JetBrains Mono via @fontsource/newsreader, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono imported in src/main.tsx.

## Don'ts
- Zero real brand or trademark names anywhere — NEVER use TerraCycle, Patagonia, Schneider Electric, or any real recycling/industrial brand; use only [BRAND] (default VerdantLoop Works).
- Zero calendar years, dates, or month names anywhere in slides, charts, headers, speaker notes, roadmaps, or footers (never write 2024, 2025, 2026, 2027, 2030, 2050, Jan, March, etc. — use strictly Baseline Cycle, Prior Cycle, Current Cycle, and Q1–Q4 Cycle labels).
- No backend, API calls, external chart CDNs, remote images, stock photos, or Google Fonts CDN links; everything must be 100% bundled and local.
- No source maps in production build (build.sourcemap: false), keep base: './', and keep dist/ well under 20 MB.
- Never render walls of text on any slide; keep every slide scannable, well-padded, and cleanly legible within 1440x900 desktop and 390x844 mobile with zero horizontal overflow or clipped bottom chrome.
- Never hide visible slide content permanently with opacity: 0 waiting for IntersectionObserver; active slide renders immediately and prefers-reduced-motion disables animations cleanly.
- Do not omit @media print support: printing must cleanly output all 12 slides one per landscape 16:9 page with navigation chrome hidden.
- No mention of VibeFather anywhere inside the slide deck UI except the discreet optional [CREDIT] link.

---
— Prompt by VibeFather · https://vibefather.ai/t/net-zero-impact-interactive-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
