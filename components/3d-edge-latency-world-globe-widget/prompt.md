# 3D Edge Latency World Globe Widget

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade standalone UI component for [BRAND]: a compact interactive 3D dotted-matrix edge network globe widget showcasing [POP_COUNT] global PoPs, animated great-circle packet arcs, clickable region camera focus pills, and live sub-30ms latency badges. Present ONLY this single centered component on a pure uniform deep obsidian studio canvas (#080A0F) with zero headers, navigation bars, marketing copy blocks, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Frontend engineers, developer-tool founders, and product designers who want a drop-in dark infrastructure telemetry card demonstrating global low-latency reach.
- Goal: Deliver an immediately recognizable, buttery 60fps interactive 3D dotted globe widget at realistic reusable card proportions (max-width 680px) that renders crisply on frame one, feels tactile on drag and region selection, adapts cleanly down to 390px mobile, and exposes clean copyable TSX code inside its corner drawer.
- Tone: Architectural, precision-engineered, high-contrast, quiet confidence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static hosting works from any subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all brand variables, PoP coordinates, regions, routes, and telemetry presets in src/content.ts so swapping variables updates the entire component automatically.
  - Build the 3D dotted globe using pure TypeScript orthographic/perspective 3D projection on a high-DPI HTML5 2D Canvas (devicePixelRatio capped at 2) with an embedded compact continent polygon/grid land mask (~1,100 Fibonacci sphere points), depth sorting, atmospheric fresnel rim gradient, and animated great-circle quadratic Bezier packet arcs so rendering is 100% deterministic at 60fps with zero WebGL context failures.
  - Synthesize optional ultra-subtle Web Audio API mechanical micro-ticks in src/sound.ts using short filtered sine/triangle pulses only after user gesture, defaulting cleanly with an accessible mute/unmute button inside the corner chrome pill.

## Variables
- [BRAND] — Network brand name (default: "Cinder Edge"). Short invented infrastructure or platform name shown in the widget header.
- [POP_COUNT] — Global PoP count (default: "248 PoPs"). Compact count badge displayed beside the edge network status.
- [PRIMARY_REGION] — Default focused region (default: "North America"). Initial active region pill focused on first load (North America, Europe, Asia-Pacific, South America, or Global).
- [AVG_LATENCY] — Global median latency label (default: "14 ms p95"). Headline latency readout displayed in the top-right status badge.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-edge-latency-world-globe-widget in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/3d-edge-latency-world-globe-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-edge-latency-world-globe-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
