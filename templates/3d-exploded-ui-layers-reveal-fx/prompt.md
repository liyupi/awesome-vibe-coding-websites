# 3D Exploded UI Layers Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a full-viewport 100vw x 100vh isometric 3D exploded frosted-glass UI layers motion stage for [BRAND] using Three.js WebGL plus a synchronized 2D architectural HUD overlay (and graceful 2D isometric fallback), featuring 4 code-textured glass interface planes exploding smoothly along the vertical Z-axis with floating measurement ticks, vertical data signal beams, crisp feature pins, subtle Web Audio chimes, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: Product designers, developer-tool founders, creative engineers, and launch video producers showcasing layered software architecture, AI pipelines, or modular platform stacks.
- Goal: Deliver a breathtaking, museum-grade frosted-daylight 3D exploded UI reveal that opens directly at t=0 in its iconic separated hero posture, runs deterministically at 60fps via window.__vfRenderAt(t), allows live customization of all four layer titles, palette accents, spread depth, speed, and aspect ratio, and exports crisp watermark-free 60fps WebM video, 2x PNG frames, and code.
- Tone: Architectural frosted-daylight clarity: crisp studio daylight cyclorama, translucent glass refractions, calibrated cobalt-cyan-indigo layer hierarchy, precision drafting ticks, calm physical inertia.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly on any relative subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before generating procedural CanvasTextures.
  - Centralize default brand and four-layer stack titles/descriptions/metrics derived from [BRAND], [TOP_LAYER], [LOGIC_LAYER], [DATA_LAYER], and [BASE_LAYER] in src/content.ts.
  - Build a deterministic Three.js WebGLRenderer (antialias: true, alpha: true, preserveDrawingBuffer: true) in src/engine/scene3d.ts using procedural 1024x640 Canvas2D textures for each of the 4 rounded frosted-glass UI planes, plus a synchronized high-DPI 2D overlay renderer in src/engine/hudOverlay.ts that projects 3D anchor vectors into crisp screen-space measurement rulers, elevation ticks, and leader-line feature pins.
  - Include a deterministic Canvas 2D isometric fallback renderer in src/engine/fallback2d.ts automatically engaged only if WebGL context initialization throws, guaranteeing zero blank frames in any environment.
  - Expose window.__vfRenderAt = (t: number) => void and window.__vfDuration = 6.0 on window, compositing the WebGL canvas and 2D HUD overlay cleanly onto a single export canvas for offline 2x PNG and 60fps WebM recording via MediaRecorder (vp9 with vp8/webm fallback).
  - Synthesize subtle glass harmonic chimes and soft filtered hydraulic air glides via Web Audio API in src/engine/audio.ts, muted by default until user gesture.

## Variables
- [BRAND] — Platform brand name (default: "Aether Mesh"). Fictional platform name stamped on the top glass layer and architecture ruler.
- [TOP_LAYER] — Layer 04 title (top plane) (default: "Interaction Surface"). Short 2-3 word label for the topmost UI plane.
- [LOGIC_LAYER] — Layer 03 title (routing plane) (default: "Orchestration Logic"). Short 2-3 word label for the workflow / logic plane.
- [DATA_LAYER] — Layer 02 title (metrics plane) (default: "Telemetry Stream"). Short 2-3 word label for the analytics / metrics plane.
- [BASE_LAYER] — Layer 01 title (base plane) (default: "Runtime Foundation"). Short 2-3 word label for the bottom infrastructure plane.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-exploded-ui-layers-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-exploded-ui-layers-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-exploded-ui-layers-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
