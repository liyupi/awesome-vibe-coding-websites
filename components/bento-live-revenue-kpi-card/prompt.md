## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure crisp studio white (#FFFFFF) with generous whitespace around the sculptural Bento KPI card.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# Bento Live Revenue KPI Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A single-page atomic UI component studio dedicated to one flagship interactive Bento revenue KPI card for [BRAND]. The studio centers a generously scaled metric card above the fold featuring spring-interpolated tabular rolling counters, a pointer- and touch-scrubbable curved SVG sparkline, a spring-gliding 7D/30D/1Y pill switcher, live delta badge polarity, three switchable card finishes (Light, Dark, Glass), minimal live prop controls, synthesized Web Audio micro-ticks, and a collapsible bottom React/Tailwind/shadcn TSX copy drawer.

- Audience: Product engineers, SaaS founders, and UI designers who need a tactile, dependency-light revenue metric card with genuine scrubbable chart polish ready to drop into a Tailwind v4 and shadcn React app.
- Goal: Provide an immediately playable single-component showcase above the fold where users scrub live curve points, switch timeframes and card surfaces, test growth scenarios and live pulse streams, and copy clean zero-CDN TSX code in one click.
- Tone: Crisp, analytical, tactile precision — Swiss financial clarity meets modern optical glass craft, zero filler copy.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), clsx (MIT), tailwind-merge (MIT), @fontsource-variable/outfit (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with @vitejs/plugin-react and @tailwindcss/vite, base: './', and build: { sourcemap: false, minify: 'esbuild' } for clean static relative-path hosting.
  - Import '@fontsource-variable/outfit', '@fontsource-variable/inter', and '@fontsource-variable/jetbrains-mono' in src/main.tsx and define --font-display, --font-sans, and --font-mono in src/index.css via Tailwind v4 @theme.
  - Structure the app as a clean modular multi-file project with at least 16 focused source files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/kpi.ts, src/lib/cn.ts, src/lib/datasets.ts, src/lib/sparkline.ts, src/lib/sound.ts, src/lib/code-generator.ts, src/hooks/useAnimatedNumber.ts, src/hooks/useMorphingSeries.ts, src/hooks/useReducedMotion.ts, src/components/RollingCounter.tsx, src/components/InteractiveSparkline.tsx, src/components/BentoRevenueKpiCard.tsx, src/components/StudioHeader.tsx, src/components/ControlDock.tsx, and src/components/CodeDrawer.tsx.
  - Keep all default brand copy, metric titles, scenario definitions, and baseline numeric multipliers in src/content.ts so modifying variables immediately updates both the rendered card and the copyable code snippets.
  - Implement pure-TypeScript Catmull-Rom spline to SVG cubic Bezier curve math and closed area-gradient path generation in src/lib/sparkline.ts with exact 24-point arrays across 7D, 30D, and 1Y so timeframe switches morph smoothly point-for-point via requestAnimationFrame.
  - Synthesize gentle, non-intrusive tactile feedback purely via Web Audio API in src/lib/sound.ts: a delicate frequency-scaled micro-tick as the pointer crosses sparkline buckets during scrubbing, a soft tactile snap on 7D/30D/1Y pill transitions, and an optional faint chime on live revenue ticks. Unlock AudioContext only on first user gesture and provide an always-visible mute toggle.
  - Generate copyable standalone React + Tailwind v4 + shadcn-style TSX, live Usage JSX, and CSS token snippets inside src/lib/code-generator.ts with strictly zero external CDN URLs anywhere in the output strings.

## Variables
- [BRAND] — Studio or product name displayed in the minimal top header (default: "Marrow Ledger"). Use an invented SaaS, analytics, billing, or creator-commerce brand name.
- [METRIC_LABEL] — Primary revenue KPI title displayed at the top-left of the card (default: "Net Recurring Revenue"). 2 to 4 concise financial metric words.
- [CURRENCY_SYMBOL] — Default currency symbol prefix for the rolling counter (default: "$"). One symbol such as $, €, £, or ¥.
- [BASE_AMOUNT] — Baseline 30-day revenue integer value used to scale all timeframes (default: "148920"). Plain numeric digits without commas or currency symbols.
- [ACCENT_HEX] — Primary positive growth accent hex color for the sparkline and delta highlights (default: "#10B981"). Vibrant emerald, cobalt, or indigo hex color with strong visual contrast.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-live-revenue-kpi-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Canvas `#090D16` — Dark studio backdrop and Dark Obsidian card base with deep slate depth
- Porcelain Card `#FFFFFF` — Crisp Light card surface with razor-thin architectural border
- Studio Mist `#EEF2F8` — Light studio canvas background with subtle dot-matrix texture
- Vivid Emerald `#10B981` — Primary positive sparkline stroke, area glow, live pulse dot, and growth delta badge ([ACCENT_HEX])
- Electric Indigo `#4F46E5` — Secondary prism studio gradient halo and active timeframe/studio control accent
- Signal Coral `#F43F5E` — Contraction scenario sparkline stroke and negative delta badge polarity
- Cyan Refraction `#06B6D4` — Secondary aurora gradient glow visible through the Frosted Glass card finish
- Deep Ink `#0F172A` — High-contrast primary figure and heading typography on light surfaces

### Typography
- Hero Metric Counter & Headings: Outfit Variable (OFL), weights 500/600/700
- Card Labels & Studio Controls: Inter Variable (OFL), weights 400/500/600
- Tabular Deltas, Axis Readouts & TSX Code: JetBrains Mono Variable (OFL), weights 400/500/600

### Layout & motion
- Spacing: Balanced single-screen studio layout: 56px slim top header bar, generous flex-1 centered Bento stage (min-height 460px desktop, 360px mobile) showcasing one 480px-wide flagship KPI card with spacious breathing room, compact 2-row floating control dock beneath, and a collapsible bottom code drawer.
- Radius: Flagship Bento KPI card uses 24px outer radius with crisp 1px inner specular highlight ring; segmented timeframe pills and delta badges use 9999px full-pill radii; floating control dock uses 16px outer radius.
- Motion: Spring-damped tabular-nums rolling counter smoothly interpolates currency digits over 420ms whenever timeframe, growth scenario, live pulse tick, or pointer scrub target changes.
- Motion: 24-point SVG sparkline path morphs fluidly point-by-point via requestAnimationFrame easing (cubic out, 380ms) when switching between 7D, 30D, and 1Y or growth scenarios.
- Motion: Segmented 7D / 30D / 1Y pill indicator glides horizontally via measured transform/width spring transition (320ms cubic-bezier(0.22, 1, 0.36, 1)).
- Motion: Pointer and touch scrubbing across the sparkline locks a smooth vertical hairline reticle and glowing double-ring beacon to the closest curve sample with zero layout shift.
- Motion: Respects prefers-reduced-motion: reduce by disabling live pulse rings and smoothing transitions to crisp instant state swaps.
- Imagery: 100% crisp code-drawn graphics: pure mathematical Catmull-Rom cubic Bezier SVG sparkline with layered gradient area fill and SVG glow filter, subtle dot-matrix canvas backdrop, frosted glass specular bevel rings, and Lucide icons. Zero external raster images.

## Pages & Sections
### [BRAND] — Bento Live Revenue KPI Card Studio (`index.html`)
1. **Minimal Studio Top Bar** — Left cluster: minimal inline SVG geometric ledger mark (18x18) linked to href="#", [BRAND] brand name, subtle divider, and "Bento Revenue KPI" label. Right cluster: 3-option Studio Backdrop Switcher (`Light`, `Dark`, `Gradient` — defaults to `Gradient` with a vivid indigo/emerald/cyan ambient mesh so the Bento card and Frosted Glass mode shine immediately), Web Audio sound toggle (`Sound On` / `Muted` via Volume2/VolumeX icons), and a `</> TSX` drawer toggle button.
   Layout: Full-width minimal top header (max-width 1180px centered, height 56px, horizontal padding 20px mobile / 32px desktop). Clean flex alignment with compact pill controls and zero overflow at 390px.
   Motion: Gliding indicator capsule inside the backdrop switcher and crisp press scale feedback on icon pills.
2. **Hero Atomic Bento KPI Stage** — One generously scaled, centered `BentoRevenueKpiCard` (max-width 480px on desktop, full width with 16px side inset on 390px mobile) immediately playable above the fold. Inside the card: (1) Card Header Row — left shows `[METRIC_LABEL]` with a subtle pulsing live-dot indicator when Live Stream is enabled; right holds the spring-gliding `7D` / `30D` / `1Y` segmented pill switcher (`30D` active by default). (2) Primary Metric Readout Row — large tabular-nums animated rolling currency counter (e.g. `$148,920.00` in Outfit Variable 700, 42px desktop / 34px mobile, dimmed `.00` decimal suffix) paired with a crisp directional Delta Badge (`+18.4%` with TrendingUp/TrendingDown icon, switching cleanly between vivid emerald and coral-rose). When scrubbing the chart, a calm inline caption smoothly displays the exact scrubbed bucket (`Day 18 · +$6,410 bucket` — using relative period labels only, never literal calendar years) and resets smoothly on pointer leave. (3) Hover- & Touch-Scrubbable Curved SVG Sparkline (height 148px) — smooth Catmull-Rom Bezier path with vertical gradient area fill, subtle dashed baseline reference rule, interactive vertical crosshair reticle, double-ring glowing beacon dot locked to the exact curve point, and a floating scrubbed tooltip chip positioned safely inside chart bounds. (4) Crisp Compact Footer Strip — 3 aligned micro-stats (`Peak`, `Avg / Period`, `Run Rate`) computed dynamically from the active series and currency. Directly under the card floats a quiet single-line interaction hint: "Hover or drag across the sparkline to scrub · Switch 7D / 30D / 1Y to morph curve".
   Layout: Centered studio arena (max-width 960px, rounded-3xl container with architectural dot-grid overlay and backdrop-synced ambient radial lighting). Sized so the full Bento KPI card and surface switcher pills appear comfortably above the fold on 1440×900 desktop and 390×844 mobile.
   Motion: Point-for-point RAF curve morphing on timeframe/scenario change, spring rolling counter digits, smooth crosshair tracking on mouse and touch drag, and subtle emerald ripple on live revenue ticks.
3. **Card Finish Switcher & Live Prop Inspector Strip** — Two sleek floating control strips directly beneath the centerpiece card. Row 1 — Card Surface Finish Pills: 3 tactile surface selector pills (`Light`, `Dark`, `Glass` — defaults to `Glass` on Gradient backdrop or switches seamlessly so users inspect Light Porcelain, Dark Obsidian, and Frosted Optical Glass card renders on any backdrop). Row 2 — 4 Compact Live Prop Controls: (1) `Scenario` pill toggle (`Surge` / `Steady` / `Dip`) dynamically altering curve trajectory, counter target, and emerald/coral delta polarity; (2) `Currency` mini-pills (`$` / `€` / `£` / `¥` initialized from `[CURRENCY_SYMBOL]`); (3) `Live Stream` toggle switch (`On` / `Off`, default `On` — gently injects realistic small revenue increments every 3.4s with a rolling counter tick and beacon pulse); and (4) `Curve` geometry toggle (`Smooth` Catmull-Rom vs `Crisp` linear polyline).
   Layout: Centered floating frosted dock (max-width 880px). Surface pills sit centered in one row; the 4 live prop controls flow as a balanced 4-column bar on desktop and a clean 2×2 grid on 390px mobile with >= 44px touch targets and zero horizontal overflow.
   Motion: Spring-gliding active indicators on pill groups, tactile Web Audio snap on toggles, and instant card surface transitions over 260ms.
4. **Collapsible Bottom Code & shadcn TSX Drawer** — A sleek bottom-docked code bar that starts collapsed (`</> React · Tailwind v4 · shadcn TSX`, compact live status pills showing current surface theme, timeframe, and scenario, a one-click `Copy TSX` button with instant `Copied!` confirmation, and an `Expand Code` toggle). Expanding reveals a syntax-highlighted code viewer with 3 clean tabs: (1) `BentoRevenueKpiCard.tsx` (complete self-contained shadcn-compatible React + Tailwind v4 component including pure SVG Catmull-Rom path math and rolling counter hook), (2) `Usage.tsx` (live-updated JSX snippet matching active card finish, timeframe, currency, scenario, and curve style), and (3) `tokens.css` (CSS custom properties and tabular-num styling). Underneath sits a minimal single-line colophon (`[BRAND] · Precision telemetry component studio`, using href="#" if linked, zero calendar years).
   Layout: Centered container (max-width 960px, bottom margin 28px) using smooth CSS grid-rows expansion. Monospace code viewport (`JetBrains Mono Variable`, max-height 380px) keeps horizontal scrolling strictly inside the `<pre>` panel so mobile 390px remains rock-solid.
   Motion: Smooth 300ms drawer expand/collapse transition, tab underline glide, and emerald checkmark morph on Copy TSX.

## Assets
- font: Self-hosted via npm packages @fontsource-variable/outfit (OFL-1.1), @fontsource-variable/inter (OFL-1.1), and @fontsource-variable/jetbrains-mono (OFL-1.1), imported in src/main.tsx. Never load remote webfont CDNs.
- icon: Lucide icons via lucide-react (ISC) for UI chrome and telemetry badges (TrendingUp, TrendingDown, Sun, Moon, Sparkles, Volume2, VolumeX, Code2, Copy, Check, ChevronDown, Activity, SlidersHorizontal). Custom inline SVG for the brand geometric mark and full interactive Catmull-Rom sparkline chart.
- image: Zero external bitmap images required. All sparklines, glowing data beacons, dot-matrix studio grids, frosted glass bevel layers, and ambient aurora gradients are rendered purely in SVG and CSS. Document npm packages and fonts in ASSETS.md.

## Don'ts
- Never write external CDN URLs (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in HTML, CSS, TypeScript, comments, or inside the copyable TSX/CSS snippet strings.
- Never use href="./" on anchor elements; always use href="#" for in-page brand/footer links and native buttons for controls.
- Never bloat the page into a multi-card admin dashboard, sidebar shell, or marketing landing page — keep exactly ONE flagship interactive Bento KPI card centered above the fold.
- Never install heavy external charting libraries (such as Chart.js, Recharts, ECharts, or ApexCharts) or ship external audio files; build the scrubbable Catmull-Rom SVG sparkline and Web Audio micro-ticks purely in clean TypeScript.
- Never include literal calendar years or calendar dates (use relative period labels such as Day 1–7, Period 1–30, Month 1–12), real fintech brand names, or hardcoded VibeFather text inside the demo UI.
- Never ship source maps, backend endpoints, external API calls, or console warnings/errors in dist/; guarantee crisp zero-overflow responsiveness at both 1440×900 desktop and 390×844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-revenue-kpi-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
