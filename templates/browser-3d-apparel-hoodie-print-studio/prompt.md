# 3D Apparel Hoodie Print Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinematic, zero-backend browser Three.js 3D heavyweight streetwear hoodie and oversized boxy tee print configurator studio for [BRAND], featuring procedural draped cotton fleece garments, custom PNG/SVG and built-in vector UV print placement across chest, back, and sleeves, 10 garment-dyed pigment washes, 360-degree turntable controls, and direct 2x PNG lookbook and 60fps turntable WebM export.

- Audience: Independent streetwear labels, apparel graphic designers, creative merch studios, and custom print-on-demand brands.
- Goal: Let designers drape custom graphics onto realistic 3D heavyweight streetwear blanks in real time, iterate on pigment dyes, print finishes, and multi-zone placement without desktop 3D software, and export client-ready 2x PNG lookbook shots or 60fps 360-degree WebM turntable reels locally in the browser.
- Tone: Tactile luxury streetwear atelier — moody darkroom lighting, precision garment-spec typography, physical fabric craftsmanship, and crisp hardware-like controls.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all static files resolve relatively with zero source maps.
  - Import @fontsource/syne (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure Tailwind custom colors and fontFamily tokens (display: Syne, sans: Inter, mono: JetBrains Mono) in tailwind.config.ts.
  - Keep all brand metadata, garment technical specs, 10 garment-dyed pigment swatches, 6 original built-in vector streetwear artwork specs, 3 studio lighting moods, camera presets, and UI strings in one single file: src/content.ts.
  - Implement pure Three.js studio modules under src/studio/: procedural high-subdivision draped hoodie & boxy tee geometry with clean non-overlapping UV print regions (garmentGeometry.ts), procedural cotton fleece weave / rib-knit / pigment wash CanvasTexture and bump/roughness generators (fabricTextures.ts), real-time multi-zone Chest/Back/Sleeve UV print & finish compositor (printCompositor.ts), rock-solid 5-point studio lighting & OrbitControls viewport engine (sceneEngine.ts), and 2x PNG lookbook + 60fps 360-degree MediaRecorder WebM exporter (exporter.ts).
  - CRITICAL WEBGL STABILITY RULE: Use standard THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true }) with THREE.SRGBColorSpace, ACESFilmicToneMapping, PCFSoftShadowMap, standard MeshStandardMaterial, and standard HTML CanvasTexture maps ONLY. NEVER use PMREMGenerator, HalfFloatType, FloatType, RoomEnvironment, RGBELoader, EXRLoader, or EffectComposer post-processing passes so software WebGL and all desktop GPUs render richly lit garments with zero black-screen failures.
  - Provide a subtle optional Web Audio tactile detent click module (src/studio/sound.ts) activated only after user gesture with a visible mute/unmute icon in the top bar.

## Variables
- [BRAND] — 3D apparel studio name (default: "Atelier Garment 3D"). Displayed in the studio header, woven inner neck label, lookbook export card, and footer.
- [STUDIO_SUBTITLE] — Short studio descriptor shown in top bar and lookbook spec strip (default: "Heavyweight Fleece & Jersey UV Print Lab"). Keep under 54 characters.
- [COLLECTION_CODE] — Fictional drop or garment series code (no calendar years) (default: "SERIES-04 HEAVYWEIGHT"). Short uppercase garment batch code containing zero calendar years or dates.
- [DEFAULT_SKU] — Filename prefix used when exporting 2x PNG lookbook shots and 60fps WebM reels (default: "ag3d-hoodie-480"). Lowercase hyphenated slug.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-apparel-hoodie-print-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-3d-apparel-hoodie-print-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-3d-apparel-hoodie-print-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
