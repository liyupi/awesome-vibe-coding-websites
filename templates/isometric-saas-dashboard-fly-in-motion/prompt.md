# Isometric SaaS Dashboard Fly-In Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep obsidian-aurora (#060911) 60fps deterministic product trailer motion block where four layered translucent frosted-glass analytics bento cards fly smoothly in staggered spring choreography into a sculpted 3D isometric perspective cluster. Features an animated glowing revenue sparkline stroke draw-in with radiant leading comet bead, live counting tabular metrics ([METRIC_REVENUE] '+$184k', [METRIC_UPTIME] '99.98%', [METRIC_LATENCY] '14.2ms'), extruded 3D glass card edges catching a sweeping diagonal specular light beam, gesture-gated procedural Web Audio harmonic synth swooshes with mute toggle, and deterministic window.__vfSeek(t) time control. On initial load, only the live looping 60fps isometric dashboard stage occupying >= 75% dead-center and ONE collapsed bottom-right translucent dark-glass capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, AI product teams, launch directors, and motion designers creating cinema-grade product trailers, hero dashboard reels, and KPI launch loops.
- Goal: Deliver an immediate cinema-grade 3D isometric SaaS dashboard fly-in animation on load with deterministic window.__vfSeek(t) seeking, live theme and metric presets, custom KPI text editing, gesture-gated procedural Web Audio harmonic synth swooshes with mute toggle, timeline scrubber and speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code export with zero external network requests.
- Tone: Sleek, cinematic, atmospheric, precision-engineered, and luminescent — obsidian-aurora depth paired with crisp frosted bento glass, glowing data telemetry, and optical specular craft.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D tabular metrics so Space Grotesk and JetBrains Mono render crisply on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/isometric.ts, src/engine/prng.ts, src/engine/isoMath.ts, src/engine/choreography.ts, src/engine/canvasRenderer.ts, src/engine/layers/auroraGridLayer.ts, src/engine/layers/isoCardLayer.ts, src/engine/layers/sparklineLayer.ts, src/engine/layers/specularSweepLayer.ts, src/audio/synthSwooshSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/IsometricStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic 3D-to-2D isometric projection engine renderIsometricDashboardFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window so external video exporters, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM recordings match pixel-for-pixel.
  - Centralize all default variables ([BRAND], [HEADLINE], [METRIC_REVENUE], [METRIC_UPTIME], [METRIC_LATENCY]), 3 curated telemetry presets (SaaS Growth, AI Inference, Cloud Scale), 4 obsidian-aurora dark themes (Obsidian Aurora, Cyber Emerald, Nebula Violet, Arctic Cobalt), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional SaaS platform name shown inside the hero isometric dashboard card (default: "Orbis Metrics"). Short invented SaaS or analytics product name stamped cleanly in the primary glass card header and used as the exported WebM/PNG filename prefix.
- [HEADLINE] — Primary hero analytics card heading (default: "Realtime Revenue Pulse"). Concise 2–4 word chart heading displayed inside the main revenue sparkline bento card.
- [METRIC_REVENUE] — Hero revenue growth KPI readout (default: "+$184k"). Headline monetary or volume metric counted smoothly upward alongside the glowing sparkline draw-in.
- [METRIC_UPTIME] — Elevated uptime SLA KPI readout (default: "99.98%"). High-reliability percentage metric displayed inside the upper-right elevated isometric glass card.
- [METRIC_LATENCY] — Foreground edge latency KPI readout (default: "14.2ms"). Low-latency millisecond telemetry metric displayed inside the lower-right foreground isometric card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/isometric-saas-dashboard-fly-in-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/isometric-saas-dashboard-fly-in-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/isometric-saas-dashboard-fly-in-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
