# Global Edge Network Flight Arc Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep midnight (#060A12) 60fps deterministic executive keynote motion block showcasing a crisp procedural dot-matrix world map with luminous emerald (#10B981) and electric cyan (#22D3EE) animated quadratic Bezier traffic flight arcs pulsing across five fictional edge PoP hubs (Zurich, Tokyo, Austin, Singapore, Stockholm). Crucially, the entire crisp dot-matrix world map, all five illuminated hub beacons, active mid-flight Bezier arcs with incandescent comet packets, concentric arrival sonar ping ripples, and three sleek tabular regional p99 latency cards ([CARD_1] 'ZURICH · 11ms', [CARD_2] 'TOKYO · 16ms', [CARD_3] 'AUSTIN · 21ms') are ALREADY fully visible, crisp, balanced, and luminous right from t = 0.00s across a seamless 8.0-second loop driven by window.__vfSeek(t). Paired with gesture-gated procedural Web Audio sonar ping chimes (with mute toggle), live network customization, offline 60fps WebM and 2x PNG export, and live multi-engine code export. On initial load, only the live 60fps global infrastructure stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Cloud infrastructure founders, DevRel teams, fintech network architects, and keynote presentation producers creating authoritative low-latency global routing loops and launch visuals.
- Goal: Deliver an unmistakable executive-grade 60fps global edge network dot-matrix map and luminous Bezier flight arc animation immediately legible at t = 0.00s, with deterministic window.__vfSeek(t) seeking, live regional latency and headline customization, curated network presets, gesture-gated Web Audio sonar ping chimes with mute toggle, timeline scrubber and speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code export with zero external network requests.
- Tone: Sleek, executive-keynote, luminous, technical, and authoritative — deep midnight slate illuminated by crisp dot-matrix cartography, emerald and electric cyan packet arcs, and surgical tabular latency metrics.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D labels so Space Grotesk and JetBrains Mono render crisply on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/edgeNetwork.ts, src/engine/worldDotMatrix.ts, src/engine/flightArcs.ts, src/engine/canvasRenderer.ts, src/engine/layers/auroraBackdropLayer.ts, src/engine/layers/dotMapLayer.ts, src/engine/layers/flightArcsLayer.ts, src/engine/layers/telemetryHudLayer.ts, src/audio/sonarPingSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/EdgeNetworkStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Embed a clean, geographically recognizable procedural dot-matrix world map in src/engine/worldDotMatrix.ts using an accurate ~96x46 landmass row bitmask/polygon grid (North America, South America, Europe, Africa, Eurasia, Japan/SE Asia islands, Australia) with zero external GeoJSON/network fetches, mapping longitude/latitude coordinates deterministically to the canvas projection.
  - Implement a pure deterministic time engine renderEdgeNetworkFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window so headless video recorders, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM exports render identical pixel-for-pixel frames.
  - Centralize all default variables ([BRAND], [HEADLINE], [CARD_1], [CARD_2], [CARD_3]), the 5 global edge hub coordinates (Zurich, Tokyo, Austin, Singapore, Stockholm) with route pairs, 3 curated presets ('Global Edge Mesh', 'Zero-Trust Backbone', 'AI Inference Fabric'), 4 dark aurora palettes, aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional infrastructure platform name displayed in the top-left keynote lockup (default: "Vektor Edge"). Short invented cloud or edge network name rendered in Space Grotesk and used as the exported WebM/PNG filename prefix.
- [HEADLINE] — Compact uppercase keynote stage title above the global map (default: "GLOBAL EDGE NETWORK"). Concise 2–4 word title anchored cleanly in the upper-left header rail.
- [CARD_1] — First regional p99 latency card (Region · Latency) (default: "ZURICH · 11ms"). Displayed in tabular JetBrains Mono inside the first glassmorphic bottom telemetry card.
- [CARD_2] — Second regional p99 latency card (Region · Latency) (default: "TOKYO · 16ms"). Displayed in tabular JetBrains Mono inside the second glassmorphic bottom telemetry card.
- [CARD_3] — Third regional p99 latency card (Region · Latency) (default: "AUSTIN · 21ms"). Displayed in tabular JetBrains Mono inside the third glassmorphic bottom telemetry card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/global-edge-network-flight-arc-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/global-edge-network-flight-arc-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/global-edge-network-flight-arc-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
