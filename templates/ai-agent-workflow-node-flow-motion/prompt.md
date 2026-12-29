## PURE MINIMALIST 60FPS MOTION STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Cinema Stage**: On initial load (both 1440×900 desktop and 390×844 mobile), fill the 100dvh viewport with pure deep pitch obsidian black (#040507) full-bleed stage so the photonic 4-node AI agent data-beam waveguides shine at 75%+ visual dominance and showcase the live looping 60fps motion canvas dead-center at generous full-bleed scale (taking 75%+ of the viewport with crisp framing).
- **Zero Permanent Editor Chrome on Initial Paint**: Do NOT render a permanent top toolbar, do NOT render a permanent right inspector sidebar, do NOT render a heavy bottom timeline deck, and do NOT render any footer or "Template by VibeFather" text on initial load. Let the pure 60fps animation breathe and captivate immediately!
- **Ultra-Clean Collapsible Floating Corner Controls**: Place ONE sleek, low-profile floating translucent pill in the bottom-right corner (`Play/Pause`, `Controls`, `Export`, `Code`, <= 40px tall, collapsed by default). Clicking `Controls / Export` opens a sleek floating glass popover with aspect switcher (`16:9 / 9:16 / 1:1 / Alpha`), copy/theme/color inputs, gesture-gated SFX toggle, `Export 60fps WebM`, and `Export 2x PNG`; clicking `Code` opens the slide-over drawer with 1-click copy tabs for `HTML+GSAP (HyperFrames)`, `Remotion TSX`, and `React Motion` (zero external CDN links).

---

# AI Agent Workflow Node Flow Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps AI motion studio for [BRAND] focused on an animated glowing data-beam pipeline for [PIPELINE_TITLE] flowing across four customizable AI agent workflow nodes ([NODE_1_LABEL], [NODE_2_LABEL], [NODE_3_LABEL], and [NODE_4_LABEL]) with comet-tail packet streams and radial pulse bursts. Users customize node labels, telemetry tags, glyphs, accent colors, pipeline topology, dark/light optical themes, and beam physics, scrub the deterministic 60fps timeline, export real offline 60fps WebM video or 2x transparent PNG overlays, and copy clean HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: AI founders, developer-tools teams, DevRel engineers, and technical video producers creating launch films, documentation loops, keynote visuals, and explainer reels.
- Goal: Render a captivating 60fps photonic AI agent node flow animation immediately on load while delivering effortless 4-node live editing, adaptive 16:9/9:16/1:1/Alpha framing, offline WebM/PNG export, and CDN-free multi-engine code snippets with zero backend.
- Tone: High-craft photonic telemetry clarity, optical-fiber energy precision, sculptural architectural UI geometry, zero marketing clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, outDir: 'dist' }.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and await document.fonts.ready before Canvas 2D label and badge measurements.
  - Organize the project into 18 clean modular TypeScript and React files: src/content.ts, src/types.ts, src/engine/topologyLayout.ts, src/engine/bezierMath.ts, src/engine/pulseBursts.ts, src/engine/nodeGlyphs.ts, src/engine/pipelineRenderer.ts, src/engine/presets.ts, src/engine/audioSynth.ts, src/engine/exporter.ts, src/engine/codeSnippets.ts, src/components/StudioHeader.tsx, src/components/CinemaStage.tsx, src/components/TransportBar.tsx, src/components/NodeDeckEditor.tsx, src/components/InspectorPanel.tsx, src/components/CodePanel.tsx, and src/components/StudioFooter.tsx.
  - Implement a pure deterministic Canvas 2D compositor renderAgentPipelineFrame(ctx, width, height, t, state) driven strictly by normalized progress t in [0, 1], solving adaptive 4-node layout geometry, cubic Bezier optical waveguides, luminous comet-tail data packets, node socket ignition halos, seeded radial diamond pulse bursts, and synchronized completion shockwaves — guaranteeing exact parity across 60fps real-time playback, Alpha compositing (alpha=0), 2x PNG snapshots, and 60fps WebM recordings.
  - Centralize all default variables, four-node workflow presets, color theme tokens, glyph definitions, and export filename prefixes in src/content.ts so swapping [BRAND], [PIPELINE_TITLE], [NODE_1_LABEL], [NODE_2_LABEL], [NODE_3_LABEL], or [NODE_4_LABEL] updates the canvas, editor controls, and generated code cohesively.

## Variables
- [BRAND] — Agent motion studio brand (default: "RelayForge"). Short invented studio brand displayed in the header and export file prefix.
- [PIPELINE_TITLE] — Workflow pipeline title badge (default: "Autonomous Triage Pipeline"). Header telemetry label shown subtly above the 4-node canvas diagram.
- [NODE_1_LABEL] — First workflow node title (default: "Signal Intake"). Ingress trigger node label at step 01.
- [NODE_2_LABEL] — Second workflow node title (default: "Intent Planner"). Reasoning or planning node label at step 02.
- [NODE_3_LABEL] — Third workflow node title (default: "Tool Runner"). Execution or retrieval node label at step 03.
- [NODE_4_LABEL] — Fourth workflow node title (default: "Action Commit"). Verification or output dispatch node label at step 04.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-agent-workflow-node-flow-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-agent-workflow-node-flow-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-agent-workflow-node-flow-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
