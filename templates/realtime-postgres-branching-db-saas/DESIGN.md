---
name: "Realtime Postgres Branching DB SaaS"
rounded: "full"
colors:
  obsidian_void: "#06080B"
  graphite_panel: "#0D1117"
  blueprint_slate: "#131A24"
  electric_volt: "#C8FF2E"
  precision_cyan: "#38E8FF"
  signal_amber: "#FFB020"
  crisp_ink: "#F1F5F9"
  muted_telemetry: "#94A3B8"
  hairline_grid: "#1E293B"
typography:
  display_headings_and_hero_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_navigation_and_control_labels: { family: "Inter", weights: [400, 500, 600] }
  sql_editor_cli_commands_lsn_offsets_and_tabular_telemetry_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1280px with 24px horizontal padding on mobile and 32px on desktop; generous 88px to 112px vertical rhythm between flagship sections, tight 12px to 16px internal padding inside technical instrument panels, and 1px hairline borders dividing sub-panes rather than heavy drop shadows."
radius: "Crisp precision radii: 12px on major instrument frames, 8px on cards and interactive buttons, 6px on code blocks and SQL inputs, and 9999px on status telemetry pills."
---

# Realtime Postgres Branching DB SaaS — Design System

## Overview
Flagship developer SaaS website for [BRAND], a serverless [ENGINE_NAME] platform with instant copy-on-write database branching, sub-second scale-to-zero compute, a live interactive branch tree visualizer, an executable SQL query latency sandbox, a separated storage-and-compute autoscaling visualizer, and a transparent monthly usage pricing calculator.

- Audience: Backend engineers, full-stack product teams, platform architects, and technical founders evaluating serverless SQL infrastructure with Git-like preview environments.
- Tone: Crisp, technical, restrained, telemetry-driven engineering prose with concrete millisecond, gigabyte, and compute-unit figures and zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#06080B` — Primary page canvas and deep technical backdrop
- **Graphite Panel** `#0D1117` — Elevated instrument cards, console frames, and calculator surfaces
- **Blueprint Slate** `#131A24` — Secondary interactive tabs, code blocks, and hovered control wells
- **Electric Volt** `#C8FF2E` — Primary high-energy accent for active branch edges, compute surge indicators, primary CTAs, and active telemetry highlights
- **Precision Cyan** `#38E8FF` — Secondary technical accent for read replicas, storage page servers, cache hits, and hero dual-tone balance
- **Signal Amber** `#FFB020` — Schema migration badges, cold-wake comparison bars, and suspended state accents
- **Crisp Ink** `#F1F5F9` — Primary headings, active data values, and high-contrast body copy
- **Muted Telemetry** `#94A3B8` — Secondary labels, SQL comments, and supporting prose (WCAG AA on #06080B and #0D1117)
- **Hairline Grid** `#1E293B` — 1px architectural borders, table dividers, and blueprint grid lines

## Typography
- **Display headings and hero numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, navigation, and control labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **SQL editor, CLI commands, LSN offsets, and tabular telemetry metrics** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1280px with 24px horizontal padding on mobile and 32px on desktop; generous 88px to 112px vertical rhythm between flagship sections, tight 12px to 16px internal padding inside technical instrument panels, and 1px hairline borders dividing sub-panes rather than heavy drop shadows.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn interactive SVG and HTML5 Canvas technical instrumentation paired with Lucide icons on a subtle 24px architectural dot-grid dark canvas. Dual-tone Electric Volt (#C8FF2E) and Precision Cyan (#38E8FF) lighting glows softly behind the hero branch DAG and separated compute-storage topology with zero external raster photos.

## Shapes
- Border radius: Crisp precision radii: 12px on major instrument frames, 8px on cards and interactive buttons, 6px on code blocks and SQL inputs, and 9999px on status telemetry pills. (token: `full`)

## Components
- Sticky Precision Header (Fixed/sticky 64px top bar on rgba(6,8,11,0.86) with backdrop-blur-md and 1px bottom border #1E293B. Single row on desktop; collapses links into a clean accessible slide-down mobile drawer below 768px with >= 44px tap targets.)
- Flagship Hero & Live Git-Like Branch Tree Visualizer (Full-bleed dark blueprint grid hero (min-height 680px on desktop) with a 12-column asymmetric split: 5 columns for headline, CTAs, CLI pill, and KPI strip; 7 columns for the interactive Branch Tree Visualizer instrument card. Soft radial dual-tone glow (#C8FF2E at 10% top-right, #38E8FF at 10% bottom-left) behind the visualizer. Stacks cleanly into a single vertical column at 390px mobile with touch-friendly horizontally scrollable or responsive SVG topology and full-width inspector cards.)
- Engineering Telemetry Metric Strip (4-column equal-width grid on desktop (2x2 on tablet, 1-column on mobile) separated by 1px #1E293B borders inside an architectural frame.)
- Live SQL Query Latency Sandbox (12-column interactive console card on #0D1117 with 1px #1E293B outer frame: 5 columns for SQL editor and workload controls, 7 columns for waterfall telemetry, comparison chart, and result table. Stacks cleanly on mobile with horizontally scrollable SQL and result tables.)
- Autoscaling Compute Slider & Separated Architecture Visualizer (Full-width obsidian telemetry studio container with top horizontal control deck, full-width responsive architectural canvas (height ~360px desktop, cleanly scaled vertical flow on mobile), and 4-column bottom readout bar.)
- CI/CD Preview Workflow & SDK Snippets (12-column split (5 columns interactive step selector, 7 columns syntax-tinted code window) with 1px hairline borders; stacks cleanly on mobile.)

## Do's and Don'ts
- Don't: Never display any calendar year (2024, 2025, 2026, 2027, or any four-digit year), calendar date, copyright year, or dated changelog entry anywhere in the UI, SQL sample results, LSN checkpoints, or footer; use relative offsets (-15m, -2h) and Postgres LSN hex offsets (0/4A8F12C0) instead.
- Don't: Never mention any real serverless Postgres vendor, real cloud provider brand, real database trademark, or VibeFather anywhere in copy, code, comments, or sample connection strings (other than the optional [CREDIT] footer slot).
- Don't: No backend, API calls, external CDN scripts, external Google Fonts links, analytics, or unverified third-party assets; everything must run 100% locally as static files in dist/ with Vite base: './' and sourcemap: false.
- Don't: Never hide sections with opacity: 0 or clip-path waiting on IntersectionObserver triggers; every section must render visible immediately on load and at scroll.
- Don't: Never leave the SQL Query Sandbox or Branch Inspector empty on initial load; pre-populate rich realistic defaults and keep shared branch state live between the Hero Branch Tree, SQL Sandbox, and Pricing Calculator.
- Don't: Never use external audio files for Web Audio clicks, never auto-play sound before an explicit user toggle click, and always respect prefers-reduced-motion.
- Don't: Ensure zero horizontal overflow and zero console errors at both 1440x900 desktop and 390x844 mobile viewports, with every internal link pointing to a valid hash anchor or interactive modal (no broken hrefs).

## Motion
- Animated SVG Bézier branch paths draw smoothly from parent to newly forked child branch using stroke-dashoffset transitions (320ms cubic-bezier(0.22, 1, 0.36, 1)) accompanied by a subtle volt-lime node ring pulse.
- Continuous subtle data-packet dots travel along active compute-to-storage architecture paths using requestAnimationFrame or SVG animateMotion, pausing automatically when scale-to-zero hits 0 CU or when prefers-reduced-motion is enabled.
- SQL latency waterfall bars animate left-to-right sequentially per query phase (Auth, Wake, Page Fetch, Execute) when the visitor clicks Run Query, with tabular-nums counter transitions.
- All sections remain visible by default (opacity: 1, no clip-path hiding); subtle transform/border highlight transitions enhance hover and selection states and degrade cleanly under prefers-reduced-motion: reduce.

## Imagery
100% crisp code-drawn interactive SVG and HTML5 Canvas technical instrumentation paired with Lucide icons on a subtle 24px architectural dot-grid dark canvas. Dual-tone Electric Volt (#C8FF2E) and Precision Cyan (#38E8FF) lighting glows softly behind the hero branch DAG and separated compute-storage topology with zero external raster photos.

## Tone
Crisp, technical, restrained, telemetry-driven engineering prose with concrete millisecond, gigabyte, and compute-unit figures and zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/realtime-postgres-branching-db-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
