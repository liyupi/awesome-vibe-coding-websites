# WebGL Shader Art Wallpaper Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A browser-native Three.js custom GLSL fragment shader art and wallpaper generator studio for [BRAND] ([EDITION_TAG], [STUDIO_HANDLE]). Framed in ultra-clean matte obsidian so the glowing procedural shader artwork commands ~70% of the viewport, users switch live among 6 genuine GPU fragment shader engines (Liquid Chrome Ripples, Chromatic Aurora Silk, Glass Caustics, Kinetic Halftone Matrix, Iridescent Soap Film, Voronoi Crystal Prism), ripple the shader field smoothly with cursor movement, dial Turbulence, Chromatic Dispersion, Film Grain, Speed, Zoom Scale, and 6 curated 4-stop color palettes (plus individual hex stop pickers), toggle output aspect-ratio frames (16:9 4K Desktop, 4:5 Editorial Poster, 1:1 Album Cover, 9:16 Mobile), inspect and copy the active GLSL fragment shader code in a slide-out code drawer, and export true offline high-resolution 2x/4K PNG artwork.

- Audience: Brand designers, indie makers, creative coders, musicians, and web developers creating bespoke hero backgrounds, posters, album art, and 4K wallpapers.
- Goal: Deliver hypnotic, gallery-grade real-time GPU shader beauty on frame 1 paired with tactile parameter control and true offline 4K PNG export.
- Tone: Ultra-minimal dark creative-coding instrument — crisp monochrome framing letting luminous procedural color steal the entire spotlight.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly in any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, and a rich Canvas2D procedural gradient fallback if WebGL fails — verify every single one of the 6 GLSL fragment shaders compiles cleanly with zero WebGL warnings or console errors.
  - Author 6 genuinely distinct, silky-smooth GLSL ES 1.00/3.00 compatible fragment shaders in src/shaders.ts accepting uniform float uTime, vec2 uResolution, vec2 uMouse, float uTurbulence, float uDispersion, float uGrain, float uScale, and vec3 uColorA/B/C/D.
  - Centralize brand variables, 6 shader engine metadata entries, 6 curated 4-stop color palettes (Obsidian Prism, Solar Vermilion, Glacial Mint, Cobalt Ultraviolet, Velvet Amber, Iridescent Pearl), and aspect-ratio export presets in src/content.ts.
  - Implement true offline high-resolution PNG export by rendering the active shader onto an offscreen/resized WebGL target matching the chosen aspect ratio (up to 3840x2160 or 2x crisp canvas resolution) and triggering an instant PNG download.

## Variables
- [BRAND] — Shader studio name (default: "ChromaGL"). Invented creative-coding art studio name
- [EDITION_TAG] — Engine version pill (default: "GLSL STUDIO V2"). Compact mono badge next to wordmark
- [STUDIO_HANDLE] — Watermark / metadata handle (default: "@chromagl"). Optional subtle handle for exported art metadata
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/webgl-shader-art-wallpaper-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/webgl-shader-art-wallpaper-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/webgl-shader-art-wallpaper-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
