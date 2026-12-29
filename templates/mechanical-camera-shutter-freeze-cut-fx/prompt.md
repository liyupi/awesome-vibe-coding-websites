# Mechanical Camera Shutter Freeze Cut FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship pure full-viewport 100vw x 100vh runway-lookbook motion block combining an articulated multi-blade mechanical camera iris shutter snap, tungsten strobe exposure flash, optical viewfinder HUD, and silver-halide contact-sheet freeze-frame hold for [BRAND], driven by deterministic 60fps renderAt(t), optional two-stage Web Audio mechanical shutter clicks, live customization, offline 60fps WebM and 2x PNG export, and Web/HyperFrames/Remotion code tabs.

- Audience: Fashion filmmakers, creative directors, luxury brand designers, and video editors crafting tactile mechanical freeze-frame cuts for lookbooks and launch reels.
- Goal: Deliver a museum-grade editorial shutter transition that opens immediately on an iconic luxury viewfinder composition at t=0 across both 1440x900 desktop and 390x844 mobile and exports crisp video/stills locally.
- Tone: High-fashion darkroom editorial precision—tactile anodized steel, warm tungsten light, silver-halide contrast, and restrained runway poise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bodoni-moda (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so relative paths work cleanly on static CDN hosting.
  - Import @fontsource/bodoni-moda/600.css, @fontsource/bodoni-moda/700.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/jetbrains-mono/400.css, @fontsource/jetbrains-mono/500.css, and @fontsource/jetbrains-mono/600.css in src/main.tsx and await document.fonts.ready before painting.
  - Centralize editable defaults ([BRAND], [SCENE_A_TITLE], [SCENE_B_TITLE], [TELEMETRY_TAG], [ACCENT_COLOR]) and 3 lookbook color-grade presets in src/content.ts.
  - Implement the deterministic multi-blade mechanical iris geometry, procedural runway lookbook plates, viewfinder HUD, exposure flash, and silver-halide contact-sheet freeze renderer in src/engine/shutterCutEngine.ts, exposing renderAt(ctx, width, height, tSeconds, config) and binding window.__vfRenderAt(t).
  - Implement optional two-stage Web Audio mechanical leaf-shutter snap and damped winding-gear sound synthesis in src/engine/audioEngine.ts, staying strictly muted until user click.

## Variables
- [BRAND] — Fashion House or Studio Name (default: "MAISON VERRE"). Uppercase editorial maison or studio identifier etched into the viewfinder margin and contact sheet.
- [SCENE_A_TITLE] — Live Plate A Headline (default: "NOCTURNE FORM"). Monumental high-contrast serif headline framed inside the live optical viewfinder at t=0.
- [SCENE_B_TITLE] — Freeze Plate B Headline (default: "SILVER EDITION"). Editorial serif headline revealed inside the crisp silver-halide freeze-frame hold after the shutter snap.
- [TELEMETRY_TAG] — Viewfinder Exposure Readout (default: "f/1.8 · 1/2000 · ISO 400 · PLATE 24A"). Technical optical exposure telemetry bar displayed along the viewfinder bottom rail (no calendar dates).
- [ACCENT_COLOR] — Tally & Focus Accent Hex (default: "#D92B2B"). Crisp optical tally dot, focus confirmation diamond, and contact-sheet proof stamp accent.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-camera-shutter-freeze-cut-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-camera-shutter-freeze-cut-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-camera-shutter-freeze-cut-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
