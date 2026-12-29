# Breakout Metric Sparkline Surge Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep obsidian (#070B12) 60fps deterministic pitch-deck traction chart motion block showcasing a luminous breakout sparkline surge inside a precision-engineered dark technical bento card. Right from t = 0.00s, the crisp tabular KPI header ([HEADLINE_METRIC] '+312% ARR', [RUN_RATE] '$4.82M Run Rate', growth delta badge '↑ 4.1× QoQ'), coordinate gridlines, bottom KPI telemetry tiles, and the initial surging 35% arc of the luminous emerald gradient curve are ALREADY sharp, illuminated, and unmistakable; across a deterministic 7.5-second seamless loop exposed via window.__vfSeek(t), the curve surges smoothly upward with a pulsing electric-mint beacon dot, popping three non-overlapping milestone annotation badges ([MILESTONE_1] 'Self-Serve Launch', [MILESTONE_2] 'API v2', [MILESTONE_3] 'Enterprise') and erupting into celebratory emerald/gold micro-sparks at peak breakout, accompanied by gesture-gated subtle rising harmonic pitch ticks Web Audio SFX (mute toggle). On initial load, only the live looping 60fps traction bento stage occupying >= 80% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Startup founders, fundraising leaders, product marketers, and growth analysts building high-conversion pitch-deck traction clips, release trailers, and investor update visuals.
- Goal: Deliver an unmistakably authoritative, luminous 60fps breakout sparkline chart reveal immediately rich and legible from frame 0 with deterministic window.__vfSeek(t) seeking, live KPI and milestone customization, theme switching, gesture-gated rising harmonic pitch tick Web Audio SFX with mute toggle, timeline scrubber and speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code export with zero external network requests.
- Tone: Executive, technical, luminous, quantitative, and kinetic — deep obsidian bento precision illuminated by emerald growth plasma and crisp tabular typography.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css) and define display, mono, and sans font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D metrics and immediately re-render on resolve so tabular KPIs render razor-sharp on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/sparkline.ts, src/engine/splineCurve.ts, src/engine/peakParticles.ts, src/engine/canvasRenderer.ts, src/engine/layers/bentoCardLayer.ts, src/engine/layers/gridAxisLayer.ts, src/engine/layers/emeraldCurveLayer.ts, src/engine/layers/milestoneBadgesLayer.ts, src/audio/risingPitchTicksSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/SparklineStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderSparklineFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 7.5) (450 frames = 7.5s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 7.5, and window.__vfPlay = () => void on window so headless video recorders, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM exports render identical pixel-for-pixel frames.
  - Centralize all default variables ([BRAND], [HEADLINE_METRIC], [RUN_RATE], [MILESTONE_1], [MILESTONE_2], [MILESTONE_3]), bottom telemetry strip stats ('NET RETENTION 138%', 'PAYBACK 4.2 MO', 'GROSS MARGIN 86%'), 3 one-click traction presets (SaaS ARR Breakout, API Volume Surge, Active Teams Growth), 3 luminous color themes (Emerald Obsidian default, Electric Cyan, Warm Gold), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional startup or platform name displayed in the bento header badge (default: "Vektor Cloud"). Short invented SaaS or infrastructure brand shown subtly in the upper-left card badge and used as the exported WebM/PNG filename prefix.
- [HEADLINE_METRIC] — Primary headline breakout growth KPI (default: "+312% ARR"). Hero tabular growth figure prominently displayed in Space Grotesk 700 across the top KPI header.
- [RUN_RATE] — Secondary headline financial or volume run-rate readout (default: "$4.82M Run Rate"). Paired crisp monetary or scale readout shown beside the primary percentage KPI.
- [MILESTONE_1] — First inflection milestone annotation badge (default: "Self-Serve Launch"). First milestone marker along the early rising slope of the sparkline curve.
- [MILESTONE_2] — Second inflection milestone annotation badge (default: "API v2"). Mid-curve acceleration inflection marker popping cleanly above the spline.
- [MILESTONE_3] — Peak breakout milestone annotation badge (default: "Enterprise"). Apex breakout milestone triggering the celebratory peak spark burst.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/breakout-metric-sparkline-surge-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/breakout-metric-sparkline-surge-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/breakout-metric-sparkline-surge-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
