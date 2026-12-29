# 3D Glass Product Callout Orbit FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-viewport 60fps deterministic motion studio occupying 85%+ of the viewport, staging an original 3D floating sculptural product core with three orbiting translucent glass technical callout pins, animated elbow leader lines, glowing pointer beams, and tabular telemetry counters over an editorial warm-paper stark drafting grid (#F4F1E8) with true alpha-transparent toggle. Includes Play/Pause, interactive timeline scrubber, synthesized Web Audio synth sweeps, live copy and accent customization, watermark-free 60fps WebM and 2x PNG export, and tabbed Web / HyperFrames / Remotion code export tucked into a compact floating bottom-right control bar.

- Audience: Motion designers, industrial product studios, hardware founders, and creative developers producing sharp technical callout product reels.
- Goal: Deliver an immediately playable, frame-deterministic 3D callout motion studio whose viewport playback, 60fps WebM export, 2x PNG capture, and HyperFrames/Remotion code stay 100% synchronized.
- Tone: Editorial Swiss industrial specification, warm architectural paper precision, crisp kinetic clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/instrument-serif/400.css, @fontsource/plus-jakarta-sans (400/500/600/700), and @fontsource/jetbrains-mono (400/500/600) in src/main.tsx and await document.fonts.ready before initial export snapshots so Canvas renders exact embedded typography.
  - Implement the entire 3D perspective projection, brushed titanium/brass/sapphire sculptural core, drafting grid, frosted-glass callout cards, elbow leader beams, and telemetry counters inside a pure deterministic engine src/engine/orbitScene.ts exposing renderAt(ctx, width, height, timeSec, config) so live 60fps playback, 2x PNG export, and 60fps WebM capture are pixel-identical and immune to headless WebGL context failures.
  - Keep defaults, accent presets, and dynamic Web/HyperFrames/Remotion code template generators in src/content.ts; isolate MediaRecorder/PNG export in src/lib/exporter.ts and synthesized Web Audio sweeps in src/lib/sound.ts.

## Variables
- [BRAND] — Fictional hardware studio name (default: "Norden Optics"). Editorial studio label stamped quietly in the upper-left drafting sheet margin.
- [PRODUCT_NAME] — Sculptural product model title (default: "KOVA-01 Field Resonator"). Original invented hardware title displayed alongside the studio mark.
- [CALLOUT_ONE] — Hotspot 1 (Title | Metric | Detail) (default: "Sapphire Optics | 99.4% | Multi-coat refractive prism core"). Pipe-separated title, tabular metric value, and short technical detail for orbital callout pin 01.
- [CALLOUT_TWO] — Hotspot 2 (Title | Metric | Detail) (default: "Titanium Gimbal | 0.02mm | 5-axis CNC chamfered ring"). Pipe-separated title, tabular metric value, and short technical detail for orbital callout pin 02.
- [CALLOUT_THREE] — Hotspot 3 (Title | Metric | Detail) (default: "Aperture Iris | 148 Hz | Harmonic whisper-drive damper"). Pipe-separated title, tabular metric value, and short technical detail for orbital callout pin 03.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-glass-product-callout-orbit-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-glass-product-callout-orbit-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-glass-product-callout-orbit-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
