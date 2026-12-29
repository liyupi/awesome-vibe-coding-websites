# Interactive Node Flow Mini Canvas

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Interactive Node Flow Mini Canvas UI component for [BRAND] centered on a pure dark dot-grid studio backdrop (#0A0B0F). Inside a precision metallic dark frame, four connected automation nodes—Event Trigger, Intent Router, Vector Search, and Action Webhook—can be dragged freely while pure SVG cubic Bezier wires dynamically re-route at 60fps with animated glowing emerald/cyan data-packet pulses. Users can click Run Pipeline to watch sequential step-by-step execution status rings and millisecond latency badges, click any node to inspect its structured JSON payload, and open a compact bottom-right floating Controls & Code pill to tweak simulation settings or copy the standalone TSX component.

- Audience: Frontend engineers, design engineers, AI tooling founders, and product designers seeking a lightweight, zero-dependency interactive node-graph component.
- Goal: Present a museum-grade interactive workflow graph component in its signature active state on a pure studio stage, allowing immediate node dragging, pipeline execution playback, payload inspection, and TSX code copying.
- Tone: Precision technical instrument — crisp, tactile, luminous on obsidian, restrained and legible.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Centralize all workflow copy, node definitions, initial coordinates, latency timings, and realistic JSON payloads in src/content.ts so swapping [BRAND], [PIPELINE_NAME], [TRIGGER_ENDPOINT], and [ROUTER_MODEL] rewrites every label consistently.
  - Implement the entire node graph widget as a self-contained reusable React component in src/components/NodeFlowCanvas.tsx using native Pointer Events, ResizeObserver, and inline SVG cubic Bezier path math with zero external graph libraries.
  - Synthesize optional soft mechanical clicks, node pickup detents, and completion chimes purely via Web Audio API in src/audio.ts (starts only after a user gesture, with a mute toggle).
  - Include a clean, copyable standalone TSX snippet string in src/codeSnippet.ts powering the bottom-right Code drawer.

## Variables
- [BRAND] — Fictional workspace name (default: "Kestrel Flow"). Displayed inside the component's window title tag and HTML <title>.
- [PIPELINE_NAME] — Workflow pipeline name (default: "Inbound Triage Pipeline"). Compact header label inside the mini canvas toolbar.
- [TRIGGER_ENDPOINT] — Trigger node endpoint label (default: "POST /hooks/triage"). Monospace subtitle displayed inside the first Trigger node.
- [ROUTER_MODEL] — Fictional router engine label (default: "Argo-8B Classifier"). Fictional model/engine label inside the second Router node (never use real AI vendor names).
- [ACCENT_THEME] — Telemetry signal palette label (default: "Emerald & Cyan Telemetry"). Controls the active pulse gradient accent shown in the controls popover.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-node-flow-mini-canvas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/interactive-node-flow-mini-canvas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-node-flow-mini-canvas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
