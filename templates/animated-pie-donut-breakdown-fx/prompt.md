# Animated Pie Donut Breakdown FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps luminous fintech & precision dark SaaS segmented donut/pie breakdown motion studio occupying 85%+ of the viewport, featuring four spring-overshoot radial arcs, calibrated degree ring ticks, a rolling center tabular odometer total, animated radial elbow leader lines with percentage callout cards, synthesized Web Audio fintech odometer ticks and lock chimes, live 4-segment data & color editing, Donut/Ring/Pie geometry modes, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Fintech marketers, business video creators, startup founders, investor-relations teams, and SaaS product explainers crafting studio-grade animated allocation and revenue breakdowns.
- Goal: Deliver an unmistakably crisp, full-viewport 60fps luminous fintech donut/pie breakdown studio whose sweeping arcs, rolling odometer total, and animated leader callouts are already sharp and legible at t=0.8s–1.5s, adapt cleanly to 1440x900 desktop and 390x844 mobile without label collisions, export true 60fps WebM and 2x PNG locally, and provide live synced Web / HyperFrames / Remotion code.
- Tone: High-craft luminous fintech precision: deep obsidian velvet depth, restrained electric cyan/indigo/emerald/amber glow, tabular monospace clarity, crisp spring physics, and zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700, 800), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600, 700) locally in src/main.tsx and await document.fonts.ready before initial canvas render.
  - Centralize default brand, chart title, metric caption, delta badge, currency/unit settings, four editable breakdown segments (Core Platform 2024, Enterprise API 1350, Treasury Yield 868, Settlement Fees 578), geometry presets, and backdrop themes in a single src/content.ts file.
  - Build a deterministic HTML5 Canvas 2D renderer in src/engine/renderDonutBreakdownFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, manual timeline scrubbing, 2x PNG snapshots, and 60fps WebM recordings stay 100% frame-identical with zero Math.random() calls.
  - Synthesize tactile fintech Web Audio cues (soft glass-tick odometer clicks during count-up, muted low harmonic swell on arc lock, and crisp crystalline ping on callout reveal) purely via Web Audio API in src/engine/sound.ts, unlocked strictly on user interaction.
  - Implement live parameter-synced code generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Company or analytics brand (default: "VERIDIAN LEDGER"). Fictional fintech or SaaS company identifier shown subtly in tracked uppercase above the chart title.
- [CHART_TITLE] — Breakdown chart title (default: "REVENUE MIX BREAKDOWN"). Short bold uppercase or title-case heading identifying what the four donut segments measure (no calendar dates or years).
- [METRIC_LABEL] — Center odometer caption (default: "ANNUALIZED TOTAL"). Concise uppercase label positioned directly above the rolling center total inside the donut ring.
- [DELTA_BADGE] — Center growth pill (default: "+24.6% NET EXPANSION"). Short performance indicator rendered beneath the rolling center odometer total (avoid calendar years or dates).
- [CURRENCY_PREFIX] — Value prefix symbol (default: "$"). Currency or unit prefix prepended to the rolling total and segment callout figures (e.g. $, €, or empty for counts).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/animated-pie-donut-breakdown-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/animated-pie-donut-breakdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/animated-pie-donut-breakdown-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
