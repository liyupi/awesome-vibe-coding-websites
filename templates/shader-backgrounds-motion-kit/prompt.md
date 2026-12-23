# Shader Backgrounds Motion Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luminous **12-Shader Deterministic WebGL/GLSL Motion Backdrop Studio** for '[STUDIO_NAME]' opening on '[PRESET_TITLE]'. Features a real hardware-accelerated WebGL2/WebGL1 fragment-shader viewport (with deterministic `u_time = (loopPhase * 2π)` periodic noise so every export loops seamlessly with zero jump cuts!) plus a clean Canvas 2D fallback if WebGL is unavailable. Includes **12 distinct original procedural shaders**: (1) **Borealis Silk Mesh** (flowing emerald/teal ribbons); (2) **Liquid Anodized Chrome** (specular molten silver ripples); (3) **Topographic Contour Lines** (illuminated elevation isolines); (4) **Prism Optical Caustics** (refracted sunlight water/glass beams); (5) **Swiss Halftone Dot Wave** (rhythmic optical dot matrix); (6) **Warm Terracotta Clay Grain** (organic matte pigment drift); (7) **Solar Corona Plasma** (amber-gold magnetic arcs); (8) **Frosted Glass Morph Blobs** (soft translucent depth fields); (9) **Isometric Grid Horizon** (subtle architectural wireframe wave); (10) **Ink Diffusion in Water** (monochrome sumi-e curl noise); (11) **Iridescent Oil-Film Sheen** (thin-film interference pearls); (12) **Minimalist Film-Grain Vignette** (cinema matte atmosphere). Right panel lets users edit 3 palette hex stops, Scale, Distortion, Loop Duration (`4s/6s/8s`), Film Grain, optional Hero Overlay Typography preview, **Export Seamless Loop WebM**, **Export 2x PNG Wallpaper**, and **Copy GLSL Shader / React Wrapper / Remotion TSX**.

- Audience: Creative developers, brand designers, and video editors needing loopable high-resolution motion backdrops.
- Goal: Provide 12 GPU-accelerated, seamlessly looping procedural backdrops with live uniform tuning and instant WebM/PNG/GLSL export.
- Tone: Gallery-grade generative shader instrument: serene obsidian framing, vivid luminous canvases, precise numeric uniform sliders.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 16+ modular files across src/shaders/ (webglHost.ts clean zero-dependency WebGL shader compiler & uniform renderer with preserveDrawingBuffer:true for crisp PNG/WebM export, shaderCatalog.ts 12 distinct GLSL fragment shaders with deterministic periodic `u_phase` looping, codeExport.ts GLSL/React/Remotion snippet builders), src/export/ (loopExporter.ts), and src/components/ (ShaderRail.tsx, ShaderStage.tsx, UniformPanel.tsx).
  - Ensure every shader compiles cleanly with zero WebGL warnings or console errors on macOS Metal/ANGLE Chromium.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Shader studio name (default: "ShaderReel"). Header studio name
- [PRESET_TITLE] — Default hero shader title (default: "Borealis Silk Mesh"). Initial active preset name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/shader-backgrounds-motion-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/shader-backgrounds-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/shader-backgrounds-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
