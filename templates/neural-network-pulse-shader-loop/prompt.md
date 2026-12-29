# Neural Network Pulse Shader Loop

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep midnight (#050811) 60fps deterministic AI keynote neural-network motion block featuring a procedural multi-layer curved Bezier synaptic graph, layered volumetric radial aurora glow haloes, luminous multi-ring neural nodes, and bright comet-tailed signal packets coursing rhythmically across inference layers. At t = 0.00s, the entire 5-tier neural topology, luminous volumetric emerald aurora depth field (#10B981 / #34D399), crisp curved synapses, active signal packets mid-flight, and refined floating minimal telemetry legend ('[TELEMETRY_PRIMARY]', default '96 LAYERS · 1.4ms' paired with '[BRAND]', default 'Helix Core') are ALREADY illuminated, balanced, and captivating—never opening on an empty dark canvas. Over a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), staggered forward inference waves travel smoothly along cubic Bezier filaments, triggering concentric activation rings and luminous core flares on target nodes across switchable keynote palettes (Emerald default, Cobalt, Amber). On initial load, only the live 60fps neural stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: AI startups, developer-tool founders, keynote presentation designers, research teams, and creative engineers needing a crisp procedural neural pulse hero visual.
- Goal: Deliver an unmistakably crisp, hypnotic 60fps procedural neural network motion right from t = 0.00s with deterministic window.__vfSeek(t) seeking, luminous multi-layer Bezier synapses, volumetric aurora glow haloes, bright signal packets, floating minimal telemetry legend ('96 LAYERS · 1.4ms'), switchable Emerald/Cobalt/Amber palettes, gesture-gated harmonic glass-synth pulse Web Audio with mute toggle, live telemetry editing, timeline scrubber, real offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Precision futuristic keynote clarity — deep obsidian midnight void, sculpted volumetric emerald/cobalt/amber luminescence, razor-thin curved Bezier geometry, and calm scientific poise.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D telemetry labels and immediately re-render once ready so frame 0 typography is razor-sharp.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/neural.ts, src/engine/topology.ts, src/engine/bezierMath.ts, src/engine/canvasRenderer.ts, src/engine/layers/volumetricBackdropLayer.ts, src/engine/layers/synapseNetworkLayer.ts, src/engine/layers/telemetryHudLayer.ts, src/audio/synapseSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/NeuralStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderNeuralFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless periodic loop at 60fps, speed-scalable 0.5x–2.0x; pre-compute deterministic topology coordinates, curved cubic Bezier control points, and periodic signal packet schedules in topology.ts so every wave wraps seamlessly at t mod 8.0 with zero frame-0 pop and 100% reproducibility for window.__vfSeek(t)) and expose window.__vfSeek, window.__vfDuration = 8.0, and window.__vfPlay on window.
  - Centralize all default variables ([BRAND], [TELEMETRY_PRIMARY], [TELEMETRY_SUB], [NODE_LABEL]), 3 keynote presets ('Helix Core · 96 LAYERS · 1.4ms', 'Stratos Engine · 128 LAYERS · 0.9ms', 'Vortex Vision · 64 LAYERS · 2.1ms'), 3 curated shader palettes (Emerald default #10B981/#34D399, Cobalt #3B82F6/#38BDF8, Amber #F59E0B/#FCD34D all on deep midnight #050811), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional AI architecture or engine title shown in the minimal telemetry legend (default: "Helix Core"). Short invented AI platform or kernel name displayed in the floating legend and used as the exported WebM/PNG filename prefix.
- [TELEMETRY_PRIMARY] — Primary monospace architecture telemetry metric (default: "96 LAYERS · 1.4ms"). Crisp technical keynote metric displayed prominently in the floating telemetry pill.
- [TELEMETRY_SUB] — Secondary inference status subtitle beside the metric (default: "SYNAPTIC GRAPH · ACTIVE"). Concise uppercase technical status caption (never include calendar dates or years).
- [NODE_LABEL] — Minimal tier label etched quietly below the central attention cluster (default: "ATTN CLUSTER 03"). Short architectural label anchored subtly beneath the central hidden layer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/neural-network-pulse-shader-loop in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/neural-network-pulse-shader-loop?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/neural-network-pulse-shader-loop · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
