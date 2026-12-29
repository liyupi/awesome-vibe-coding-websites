# Bento AI Workflow Node Pulse

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep obsidian (#070A10) 60fps deterministic SaaS AI product-launch workflow diagram animation for fictional developer AI runtime [BRAND] ('Vektor Flow'). Right at t = 0.00s, the ultra-clean architectural Bento pipeline is ALREADY complete, glowing, and unmistakably legible—never blank obsidian—displaying a refined top pipeline header ('[PIPELINE_TITLE]', default 'AUTONOMOUS AI PIPELINE') above four crisp rounded modular dark-glass Bento cards arranged in a clean asymmetric 2x2 / staggered horizontal Bento cadence ('[NODE_1]' / 'Webhook Trigger' -> '[NODE_2]' / 'Vector Retrieve' -> '[NODE_3]' / 'Agent Synthesize' -> '[NODE_4]' / 'Edge Publish'), linked by glowing emerald (#10B981) and cyan (#22D3EE) curved Bezier conduits and crowned with crisp live latency badges ('12ms', '48ms', '190ms', '200 OK'). Across a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), luminous data-packet pulses stream sequentially along the Bezier paths with crisp comet tails, lighting up each card's specular glass rim, pulsing status LED, inline telemetry sparkline, and latency badge in unmistakable left-to-right cascade. On initial load, only the live 60fps Bento AI workflow stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: AI startup founders, developer-tool teams, SaaS product marketers, technical video editors, and design engineers crafting crisp workflow launch visuals.
- Goal: Deliver an ultra-crisp, immediately readable 60fps Bento AI workflow node pulse diagram right from t = 0.00s with deterministic window.__vfSeek(t) seeking, 4 modular dark-glass Bento cards, glowing emerald/cyan curved Bezier conduits with streaming data pulses, live latency badge illumination ('12ms', '48ms', '190ms', '200 OK'), gesture-gated crystalline synth-ping Web Audio toggle, live custom node/latency editor, 3 dark aurora palettes, timeline scrubber, real offline 60fps WebM and 2x PNG export, and zero-CDN React/Motion, GSAP, and Plain HTML code tabs.
- Tone: Surgical next-gen developer infrastructure — deep obsidian precision, emerald-to-cyan aurora optical accents, crisp modular Bento glass geometry, tabular monospace latency rigor, and rhythmic tactile clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D typography and immediately repaint once ready so frame 0 renders razor-sharp card headers and monospace latency badges.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/bentoWorkflow.ts, src/engine/bezierMath.ts, src/engine/canvasRenderer.ts, src/engine/layers/auroraBackdropLayer.ts, src/engine/layers/bezierConduitLayer.ts, src/engine/layers/bentoNodeLayer.ts, src/engine/layers/telemetryHeaderLayer.ts, src/audio/synthPingSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/BentoWorkflowStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderBentoWorkflowFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 7.2) (432 frames = 7.2s seamless loop at 60fps, speed-scalable 0.5x–2.0x) using exact cubic Bezier arc-length parameterization and periodic aurora drift harmonics in bezierMath.ts so t = 0.00s and t = 7.20s align seamlessly for window.__vfSeek(t). Expose window.__vfSeek = (t: number) => void, window.__vfDuration = 7.2, and window.__vfPlay = () => void on window.
  - Centralize all default variables ([BRAND], [PIPELINE_TITLE], [NODE_1], [NODE_2], [NODE_3], [NODE_4]), 3 SaaS AI workflow presets ('Autonomous AI Pipeline · 4-Node', 'RAG Knowledge Engine · Edge', 'Code Review Agent · CI Flow'), 3 dark aurora palettes (Emerald Cyan Obsidian default #070A10/#10B981/#22D3EE, Midnight Cobalt Mint #060914/#38BDF8/#34D399, Carbon Amber Teal #08090B/#F59E0B/#14B8A6), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional AI infrastructure platform stamped subtly on the workflow pill header (default: "Vektor Flow"). Short invented developer AI brand name displayed in the top pipeline status header and used as the exported WebM/PNG filename prefix.
- [PIPELINE_TITLE] — Concise architectural pipeline heading centered above the Bento nodes (default: "AUTONOMOUS AI PIPELINE"). 2 to 4 crisp uppercase words describing the automated workflow.
- [NODE_1] — Stage 1 Bento node title (paired with '12ms' latency badge) (default: "Webhook Trigger"). Short 2-word ingestion trigger label for Node 01.
- [NODE_2] — Stage 2 Bento node title (paired with '48ms' latency badge) (default: "Vector Retrieve"). Short 2-word context retrieval label for Node 02.
- [NODE_3] — Stage 3 Bento node title (paired with '190ms' latency badge) (default: "Agent Synthesize"). Short 2-word AI reasoning/synthesis label for Node 03.
- [NODE_4] — Stage 4 Bento node title (paired with '200 OK' live status badge) (default: "Edge Publish"). Short 2-word output delivery label for Node 04.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-ai-workflow-node-pulse in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bento-ai-workflow-node-pulse?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bento-ai-workflow-node-pulse · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
