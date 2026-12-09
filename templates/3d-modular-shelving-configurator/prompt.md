# 3D Modular Shelving Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A parametric Three.js 3D modular shelving and furniture configurator for [BRAND] featuring [SYSTEM_NAME] crafted in [CITY] ([LEAD_TIME]). Staged inside a sunlit warm Nordic architectural plaster room accented with terracotta clay, deep forest slate, and brushed brass hardware, users adjust exact Width (120–360 cm), Height (90–240 cm), Depth (30–48 cm), Column Count (3–6), and Shelf Rhythm presets (Architectural Grid, Vinyl Archive, Asymmetric Gallery, Low Credenza) while the 3D shelving system rebuilds smoothly in real time. Users can click any shelf bay in 3D to cycle Open Bay → Cabinet Door → Twin Drawers (with an 'Animate Doors/Drawers' preview toggle), switch 5 procedural PBR wood and matte powder-coat finishes, toggle millimeter dimension overlays and styled room props (art books, stoneware vases, vinyl LPs), review live load rating + itemized quote, and export a 3D studio PNG snapshot or printable 2D millimeter fabrication spec sheet offline.

- Audience: Custom furniture DTC brands, interior architects, woodworking ateliers, and e-commerce developers building high-converting 3D product configurators.
- Goal: Showcase a museum-grade, genuinely parametric 3D furniture configurator with tactile craft, instant buyer transparency, and real offline spec-sheet + PNG export.
- Tone: Warm Nordic architectural minimalism — calm, tactile, precision joinery, honest materials, zero visual noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets work in any subpath.
  - Import @fontsource/fraunces (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a clean Canvas2D elevation fallback if WebGL fails — zero console errors.
  - Generate procedural Canvas PBR wood-grain and subtle matte powder-coat textures (Nordic Birch Plywood with visible ply-edge laminations, Smoked Walnut, Matte Terracotta Clay, Forest Sage Powder-Coat, Brushed Warm Aluminum) in src/materials.ts.
  - Centralize brand variables, finish definitions, rhythm presets, unit-pricing formulas, structural load engineering rules, and default decor layouts in src/content.ts.
  - Synthesize subtle opt-in wooden tap / soft cabinet-latch click sounds in src/audio.ts via Web Audio API (initialized on user gesture, muted/unmuted via top-bar toggle), and include both offline high-DPI 3D PNG snapshot download and a clean @media print / offline Canvas 2D Millimeter Fabrication Spec Sheet export.

## Variables
- [BRAND] — Furniture studio brand (default: "Nordframe"). Invented architectural furniture brand name
- [SYSTEM_NAME] — Modular shelving line name (default: "System 01 Wall"). Product collection title shown in top bar and spec sheet
- [LEAD_TIME] — Production lead-time copy (default: "Ships in 12 business days"). Lead-time note next to live price quote
- [CITY] — Design studio city (default: "Copenhagen"). Atelier city credit on fabrication spec sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-shelving-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-shelving-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-shelving-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
