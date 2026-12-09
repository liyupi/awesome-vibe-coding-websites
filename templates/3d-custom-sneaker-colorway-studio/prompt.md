# 3D Custom Sneaker Colorway Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive Three.js 3D performance sneaker colorway customizer for [BRAND] unveiling [SHOE_MODEL] ([PRICE_USD]) with live custom heel monogram '[MONOGRAM]'. Staged in a bright warm limestone footwear studio punched with electric volt, deep indigo, and infrared coral accents, users orbit a smoothly sculpted anatomical 3D runner, click directly on any of 7 customizable shoe zones (Upper Knit, Mudguard, Heel Counter, Side Cage, Midsole Foam, Outsole Tread, Laces & Tongue) to apply curated color palettes and procedural PBR textures (Engineered Knit, Brushed Suede, Ripstop Nylon), choose curated pro colorway presets, scrub a 0-100% Exploded Sole Engineering slider separating upper, woven carbon propulsion plate, nitrogen midsole, and traction outsole, inspect live weight (g) & stack/drop specs, trigger subtle opt-in Web Audio tactile clicks, and export crisp 2x studio PNG colorway shots offline.

- Audience: Footwear DTC brands, sportswear product designers, sneaker creators, and e-commerce teams building flagship 3D configurators.
- Goal: Deliver a tactile, sculptural 3D sneaker customizer with unmistakable silhouette craft, genuine exploded-sole storytelling, and real offline 2x PNG export.
- Tone: Kinetic sportswear design lab — crisp, athletic, gallery-grade, tactile, zero gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly from any subdirectory.
  - Import @fontsource/syne (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a crisp Canvas2D profile fallback if WebGL fails — zero console errors.
  - Sculpt a cohesive, anatomically convincing procedural 3D sneaker mesh in src/sneakerGeometry.ts (contoured rocker midsole, beveled waffle outsole lugs, curved molded woven-carbon propulsion plate nestled inside the sole stack, smooth sculpted upper toe-box/collar/tongue, wraparound mudguard, aerodynamic heel counter with live CanvasTexture monogram, side support rib cage, and crossed tubular laces with metallic aglets) paired with procedural knit, suede, carbon-weave, and foam-pebble bump CanvasTextures.
  - Centralize brand variables, 5 signature colorway presets, 7 zone definitions, swatch palettes, US/EU sizing grid, and sole engineering telemetry in src/content.ts.
  - Implement subtle opt-in Web Audio tactile clicks in src/audio.ts (started on first gesture, visible Sound toggle) and offline 2x high-DPI Studio PNG colorway card export.

## Variables
- [BRAND] — Footwear studio brand (default: "StrideLab"). Invented performance footwear brand name
- [SHOE_MODEL] — Sneaker silhouette name (default: "Aero Carbon V2"). Flagship shoe model title
- [MONOGRAM] — Default heel-tab monogram (1-4 chars) (default: "SL2"). Short embroidered tag rendered live on the 3D heel tab
- [PRICE_USD] — Custom pair base price (default: "$225"). Retail customizer price displayed on the order bar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-custom-sneaker-colorway-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-custom-sneaker-colorway-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-sneaker-colorway-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
