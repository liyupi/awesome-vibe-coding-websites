# 3D Browser Window Flythrough FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps 3D camera flythrough motion studio over a glowing SaaS browser dashboard frame for [BRAND]. Features isometric perspective sweeps across live-animated KPI spline charts, rising histogram bars, spotlighted feature cards, and Z-elevated floating metric callout badges with simulated depth-of-field tilt, procedural Web Audio synth rise, editable product title/domain/metrics/accent, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: SaaS founders, fintech product marketers, motion designers, and creative engineers creating high-craft 60fps 3D UI showcase trailers and transparent overlay renders.
- Goal: Open directly into an unmistakable, deterministic 60fps dark-obsidian 3D browser dashboard flythrough occupying 85%+ of the viewport, delivering crisp perspective telemetry, luminous depth-of-field sweeps, and one-click WebM, 2x PNG, and code exports.
- Tone: Precision dark SaaS, luminous fintech glass, cinematic camera choreography, crisp, and razor-sharp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before painting offscreen dashboard textures.
  - Centralize all default editable copy, variable bindings ([BRAND], [APP_DOMAIN], [PRIMARY_KPI], [SECONDARY_KPI], [CAPTION]), luminous accent presets, camera path modes, and live-parameterized Web / HyperFrames / Remotion code builders inside src/content.ts.
  - Implement the deterministic 60fps 3D projective renderer in src/engine/browserFlythroughRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state): draw the live animated SaaS browser dashboard (top chrome with abstract window dots & [APP_DOMAIN] lock pill, compact icon rail, glowing hero spline area chart, animated vertical metric bars, highlighted feature telemetry cards, and non-date epoch axis labels E01–E12) onto a crisp offscreen hi-DPI canvas, project it through a true 3D camera rig using subdivided perspective-correct affine mesh quads with extruded beveled glowing obsidian frame edges, render 3 Z-elevated floating glass callout badges connected via thin glowing vertical tether beams and projected shadows on the browser plane, apply subtle simulated depth-of-field peripheral tilt softening and diagonal specular glass sweep, and populate 36 seeded parallax light dust motes (zero Math.random() inside renderAt).
  - Implement local client-side 60fps WebM recording (canvas.captureStream(60) + MediaRecorder with vp9/vp8 fallback across the full 9.0s loop) and 2x PNG snapshot export (preserving true alpha channel transparency when Transparent Backdrop mode is active) in src/engine/exporter.ts.
  - Implement a procedural Web Audio API cinematic synth riser in src/engine/flythroughAudio.ts synthesizing a warm filtered low-pass pad swell, crystalline shimmer arpeggio pulses as each floating metric badge pops up, and a soft airy whoosh during the camera sweep — strictly initialized inside the user's explicit audio toggle click handler.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic frame scrubbing and inspection.

## Variables
- [BRAND] — SaaS product brand name (default: "StrataPulse"). Invented SaaS or fintech platform name shown in the dashboard workspace header.
- [APP_DOMAIN] — Browser address bar URL (default: "app.stratapulse.io"). Fictional workspace domain displayed inside the glowing browser window address pill.
- [PRIMARY_KPI] — Headline floating metric badge (default: "$4.82M VOL"). Primary hero metric lifted above the animated spline chart in 3D space.
- [SECONDARY_KPI] — Second floating telemetry badge (default: "+184% LIFT"). Secondary growth or speed callout badge tethered above the highlighted feature card.
- [CAPTION] — Subtle launch caption below frame (default: "REAL-TIME TREASURY INTELLIGENCE · ZERO LATENCY"). Concise single-line tracked uppercase launch caption beneath the floating 3D browser.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-browser-window-flythrough-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-browser-window-flythrough-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-browser-window-flythrough-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
