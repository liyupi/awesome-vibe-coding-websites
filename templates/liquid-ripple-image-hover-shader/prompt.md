# Liquid Ripple Image Hover Shader

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage interactive WebGL2 liquid ripple and chromatic refraction shader framing a procedurally rendered museum-grade editorial art plate on a uniform warm alabaster canvas, complete with live cursor wake ripples, deterministic 60fps window.__vfRenderAt(t) playback, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Design engineers, creative front-end developers, brand studios, and motion designers shipping tactile hero frames on the web or crisp 60fps title visuals in video timelines.
- Goal: Deliver a razor-sharp, immediately reusable interactive fluid-refraction motion block that looks unmistakably luminous at t=0, feels physically responsive under hover and drag, and exports cleanly to web code or video.
- Tone: Architectural, tactile, serene, optical, high-fashion editorial precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static hosting works from any subpath with zero source maps.
  - Import self-hosted @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly inside src/main.tsx.
  - Centralize all default brand copy, plate presets, color tokens, and physics defaults in src/content.ts so swapping variables updates the procedural artwork texture and generated code tabs automatically.
  - Implement the shader in WebGL2 (with clean WebGL1 and Canvas 2D wave-displacement fallback if WebGL is unavailable) using analytical multi-emitter ring-buffer ripples passed via uniforms rather than float FBO extensions so rendering is 100% deterministic and works identically across GPUs and software rasterizers.
  - Expose window.__vfRenderAt = (t: number) => void on mount to step the deterministic 6.0-second seamless loop to any exact timestamp t in seconds and synchronously redraw the canvas for headless video capture or frame inspection.
  - Implement offline browser export using the rendered WebGL canvas (with preserveDrawingBuffer: true): 2x PNG snapshot via offscreen upscale or native HiDPI canvas.toBlob('image/png') and watermark-free 60fps WebM via canvas.captureStream(60) + MediaRecorder stepping deterministically through one full loop.

## Variables
- [BRAND] — Studio or brand mark displayed on the editorial plate (default: "ATELIER SOLIS"). Short uppercase studio or collection name rendered cleanly inside the artwork plate.
- [PLATE_TITLE] — Editorial artwork title on the plate (default: "Chromatic Equilibrium"). 2-3 word sculptural title rendered in display serif on the art plate.
- [PLATE_SUBTITLE] — Micro specification caption on the plate (default: "SERIES 04 · LIQUID OPTICS"). Short uppercase monospace descriptor on the plate corner.
- [ACCENT_HEX] — Primary optical accent color inside the artwork (default: "#295BFF"). Rich cobalt or jewel tone that refracts vividly across wave crests.
- [SECONDARY_HEX] — Secondary warm architectural highlight color (default: "#D95D39"). Warm terracotta or coral hue paired with the primary accent for high-contrast depth.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-ripple-image-hover-shader in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/liquid-ripple-image-hover-shader?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-ripple-image-hover-shader · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
