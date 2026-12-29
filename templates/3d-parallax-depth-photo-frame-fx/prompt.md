# 3D Parallax Depth Photo Frame FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps 2.5D multi-plane parallax depth photo frame motion studio for [BRAND]. Renders six procedural Z-depth architectural and landscape plates inside a museum-framed gallery viewport with slow cinematic camera drift, real depth occlusion over editorial typography, atmospheric mist and dust bokeh, synthesized Web Audio ambience, transparent/solid backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Motion designers, editorial lookbook directors, creative front-end engineers, and video producers needing watermark-free 60fps parallax title frames and exportable motion code.
- Goal: Deliver an immediately mesmerizing, deterministic 60fps 2.5D parallax cinema frame occupying 85%+ of the viewport on load, with effortless real-time customization and working browser-native WebM, PNG, and code exports.
- Tone: Gallery cinema editorial, poised, atmospheric, sculptural, and technically crisp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so all static assets resolve cleanly from any subdirectory without exposing source maps.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and await document.fonts.ready before painting Canvas 2D typography.
  - Centralize all default copy, brand variables, scene palette presets, camera choreographies, and code export templates inside src/content.ts so swapping [BRAND], [EYEBROW], [HEADLINE], [SUBTITLE], and [SCENE_PRESET] updates the stage and code exports consistently.
  - Implement the deterministic multi-plane renderer in src/engine/parallaxRenderer.ts exporting renderAt(ctx, width, height, tNorm, state) with a seeded Mulberry32 PRNG (zero Math.random() per frame) and pre-baked offscreen film grain tile for locked 60fps performance.
  - Implement browser-native export helpers in src/engine/exporter.ts for 60fps WebM capture (deterministic offscreen canvas stepping via captureStream + MediaRecorder with vp9/vp8 fallback) and crisp 2x PNG frame download preserving alpha transparency when transparent backdrop mode is enabled.
  - Implement an original procedural ambient pad synthesizer in src/engine/ambientAudio.ts using native Web Audio API oscillators, stereo detune, low-pass filter sweep, and gentle delay feedback that initializes strictly on user click.
  - Expose window.__MOTION_STUDIO__ with renderAt(t), setPlaying(bool), and getState() so deterministic scrubbing and frame verification work reliably.

## Variables
- [BRAND] — Studio or publication house name (default: "Solstice Atelier"). Fictional editorial house or creative studio shown in the subtle frame folio mark and code header
- [EYEBROW] — Frame catalog eyebrow label (default: "AUTUMN MONOGRAPH · NO. 04"). Short uppercase editorial plate label above the title (no calendar years or dates)
- [HEADLINE] — Main floating 3D title (default: "HORIZON STUDY"). 1–3 dramatic display words placed inside the Z-depth stack
- [SUBTITLE] — Editorial caption beneath headline (default: "Architectural light across five atmospheric planes"). Concise single-line subtitle drifting softly with the title plane
- [SCENE_PRESET] — Default atmospheric palette preset (default: "Twilight Colonnade"). One of: Twilight Colonnade, Crimson Monolith, Silver Observatory
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-parallax-depth-photo-frame-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-parallax-depth-photo-frame-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-parallax-depth-photo-frame-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
