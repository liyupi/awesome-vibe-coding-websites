# Glowing Beam Circuit Flow FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage deep obsidian SaaS architecture motion block showing luminous light pulses streaming along precision cubic Bezier circuit traces from four input triggers into a central AI hub node and fanning out to four live destinations, featuring interactive click/hover burst triggers, deterministic 60fps window.__vfRenderAt(t) playback, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: AI and SaaS founders, design engineers, developer-relations teams, and motion creators needing an iconic glowing circuit-flow visual for websites, decks, or product videos.
- Goal: Deliver a razor-sharp, high-converting SaaS architecture animation with active beams mid-flight right at t=0, tactile interactive node bursts, seamless desktop-to-mobile responsive routing, and zero-friction code or video export.
- Tone: Engineered, luminous, crisp, precision dark-mode SaaS infrastructure.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static builds run from any relative subpath with zero source maps.
  - Import self-hosted @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and await document.fonts.ready before first draw.
  - Centralize default brand mark, central hub title, 4 input node labels, 4 output node labels, palette themes, and beam dynamics in src/content.ts so customizing any field updates both the live circuit and the generated Web/HyperFrames/Remotion code snippets.
  - Render the entire circuit architecture (subtle technical dot grid within the diagram footprint, Bezier traces, multi-pass additive glowing energy comets, rotating central core rings, shockwave ripples, glassmorphic node cards, crisp geometric vector icons, and typography) on a full-viewport HiDPI HTML5 Canvas 2D (devicePixelRatio capped at 2) so live rendering, window.__vfRenderAt(t), 2x PNG export, and 60fps MediaRecorder WebM capture match pixel-for-pixel.
  - Use exact parametric cubic Bezier evaluation with arc-length lookup tables (LUTs) so every glowing light pulse moves at silky constant visual speed along curved traces and draws smoothly tapered gradient comet trails.
  - Expose window.__vfRenderAt = (t: number) => void on mount to step the seamless 4.8-second deterministic loop to any exact second t and synchronously repaint the canvas.
  - Implement offline local export directly from the canvas: crisp 2x PNG via canvas.toBlob('image/png') and watermark-free 60fps WebM via canvas.captureStream(60) + MediaRecorder running one deterministic 4.8s cycle.

## Variables
- [BRAND] — Fictional platform name etched subtly onto the central hub badge (default: "AXON MESH"). Short uppercase fictional platform name (no real brands).
- [HUB_LABEL] — Primary label inside the glowing central orchestration core (default: "NEURAL CORE"). 2-word technical name for the central router or AI hub.
- [INPUT_NODES] — Comma-separated list of 4 left-side input trigger node names (default: "Webhook Stream, Vector Index, Event Queue, Edge Gateway"). Keep each node name 2 short words (10-16 characters) for crisp pill proportions.
- [OUTPUT_NODES] — Comma-separated list of 4 right-side destination node names (default: "Realtime API, Analytics Mesh, Agent Cluster, Audit Ledger"). Keep each node name 2 short words (10-16 characters) for symmetrical balance.
- [PRIMARY_BEAM] — Primary luminous beam glow color (default: "#38BDF8"). Vibrant electric cyan, emerald, indigo, or amber beam color.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/glowing-beam-circuit-flow-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/glowing-beam-circuit-flow-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/glowing-beam-circuit-flow-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
