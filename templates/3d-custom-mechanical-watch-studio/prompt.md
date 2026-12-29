# 3D Custom Mechanical Watch Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark editorial and industrial Three.js 3D bespoke mechanical wristwatch configurator and horology storefront for [BRAND], featuring a real-time procedural PBR timepiece ([MODEL_NAME], Caliber [CALIBER]) with 4Hz sweeping seconds hand, customizable case alloys, procedural dial textures, bezel profiles, straps, live 3D exhibition caseback engraving, optional synthesized Web Audio escapement tick, interactive movement blueprint, and persistent bespoke commission drawer.

- Audience: Independent watchmakers, bespoke hardware ateliers, luxury e-commerce brands, and collectors exploring real-time 3D product customization.
- Goal: Pair museum-grade interactive 3D mechanical realism with serene haute horlogerie editorial storytelling so visitors can configure, inspect inside and out, and reserve a personalized mechanical timepiece completely offline.
- Tone: Velvet obsidian luxury meets industrial precision engineering — quiet, tactile, editorial, and mechanically authentic.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve under any subpath with no source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource-variable/inter, and @fontsource/jetbrains-mono in src/main.tsx.
  - Build the entire 3D watch procedurally in src/scene/watchScene.ts using Three.js WebGLRenderer (ACESFilmicToneMapping, antialias, dpr capped at 2), OrbitControls, and RoomEnvironment via PMREMGenerator — zero external GLTF, HDRI, or texture network requests.
  - Generate high-resolution procedural CanvasTexture maps in src/scene/watchTextures.ts for Sunburst Midnight Navy, Guilloche Warm Ivory (diamond clous-de-Paris micro-relief), Smoked Forest Emerald dials, brushed metal roughness maps, tachymeter bezel numerals, and the live custom caseback rim engraving ring.
  - Synthesize an optional subtle 4Hz (28,800 vph) mechanical escapement acoustic tick purely via Web Audio API in src/audio/escapement.ts; keep muted by default and only start AudioContext after explicit user toggle click.
  - Store all catalog options, prices, Caliber [CALIBER] specifications, exploded movement callouts, metallurgy descriptions, and process steps in src/content.ts, and persist saved bespoke commissions in localStorage.

## Variables
- [BRAND] — Horology maison name (default: "Atelier Varenne"). Fictional independent watchmaking studio name printed on the dial, header, and dossier.
- [MODEL_NAME] — Flagship timepiece reference (default: "Chronométrie No. 04"). Fictional reference title for the configurable mechanical wristwatch.
- [CALIBER] — In-house movement caliber (default: "AV-09"). Short alphanumeric mechanical caliber designation shown in blueprints and specs.
- [ATELIER_CITY] — Invented atelier locale (default: "Val-de-Brie"). Fictional alpine horology valley displayed on the dial footer and contact block.
- [DEFAULT_ENGRAVING] — Default caseback engraving (default: "POUR L'ÉTERNITÉ · NO. 04"). Initial custom text laser-engraved on the 3D sapphire exhibition caseback rim.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-custom-mechanical-watch-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-mechanical-watch-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
