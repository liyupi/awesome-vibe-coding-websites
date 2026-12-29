# Stock Portfolio Green Breakout FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic fintech & SaaS growth chart breakout motion studio for [BRAND] ('[TICKER]', '[CHART_LABEL]', target ROI '[GAIN_TARGET]', target readout '[PRICE_TARGET]', volt accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A glowing emerald equity curve is already crisp, illuminated, and surging visibly by t=0.45s inside a sleek precision-dark telemetry card, piercing a dashed horizontal resistance line with a concentric breakout shockwave, floating milestone tooltips, glowing comet trail head, and rolling tabular ROI odometer. Includes live editing, Obsidian Dark / Transparent Alpha / Carbon Slate stage toggle, 16:9 / 1:1 / 9:16 aspect switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside one bottom-right data-vf-stage-chrome pill.

- Audience: Fintech founders, SaaS marketers, motion designers, and financial video creators needing transparent 60fps breakout chart overlays, milestone rally graphics, and investor reel assets.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D fintech breakout chart studio that is already luminous, detailed, and visibly surging at t=0.4s-0.85s (zero blank intro frames or dark loop gaps), adapts cleanly to 1440x900 desktop and 390x844 mobile with zero cropped badges or overlapping pills, exports true-alpha 60fps WebM and 2x PNG locally, and makes zero external network requests.
- Tone: High-voltage precision dark fintech: obsidian glass surfaces, razor-thin telemetry gridlines, luminous emerald-volt energy, crisp tabular numerals, and institutional kinetic confidence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [TICKER], [CHART_LABEL], [GAIN_TARGET], [PRICE_TARGET], [ACCENT_COLOR]), 4 electric fintech color presets (Volt Emerald #10F5A0, Hyper Lime #A3E635, Cyber Cyan #38BDF8, Solar Amber #FBBF24), backdrop modes ('dark', 'transparent', 'carbon'), aspect ratios ('16:9', '1:1', '9:16'), and deterministic normalized equity curve control points in src/content.ts.
  - Build the pure deterministic HTML5 Canvas 2D motion engine in src/engine/renderBreakoutFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependencies (ensuring reliable headless Chromium rendering and genuine alpha transparency in WebM/PNG exports), and mount window.__VF_RENDER_AT__ = (t: number) => void on startup.
  - Use Catmull-Rom or cubic spline interpolation along 28 deterministic equity curve waypoints with responsive coordinate projection so the chart card, top header row, dashed resistance threshold, breakout pulse ring, two floating glass milestone tooltips, glowing comet trail head with radial micro-sparks, and rolling tabular ROI odometer stay strictly within safe bounds at both 1440x900 desktop and 390x844 mobile without clipping or overlapping.
  - Synthesize subtle crystalline breakout tick and upward harmonic chime audio purely via Web Audio API in src/engine/sound.ts, strictly muted by default and unlocked only after an explicit user click.
  - Build live parameter-synced code generators for Web (standalone Canvas/HTML using local/system fonts, zero CDN URLs), HyperFrames (deterministic 6.0s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional fund or SaaS company (default: "Veltrix Capital"). Invented fintech fund or software brand displayed subtly on the telemetry card footer caption.
- [TICKER] — Fictional ticker or metric code (default: "VTRX"). Short 3-5 letter invented uppercase ticker badge shown in the chart header.
- [CHART_LABEL] — Primary equity series label (default: "CORE GROWTH INDEX"). Concise uppercase metric or portfolio index title beside the ticker.
- [GAIN_TARGET] — Peak breakout ROI readout (default: "+148.6%"). Formatted percentage surge value reached by the rolling tabular ROI odometer.
- [PRICE_TARGET] — Peak valuation or share readout (default: "$428.90"). Formatted currency or milestone price reached at the top of the breakout rally.
- [ACCENT_COLOR] — Primary volt breakout glow hex (default: "#10F5A0"). Electric emerald or volt accent driving the luminous equity stroke, under-curve gradient, shockwave ring, and comet head.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/stock-portfolio-green-breakout-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/stock-portfolio-green-breakout-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/stock-portfolio-green-breakout-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
