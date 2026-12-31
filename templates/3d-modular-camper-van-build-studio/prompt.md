# 3D Modular Camper Van Build Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An ultra-detailed Three.js 3D bespoke expedition camper van interior and pop-top roof cutaway configurator for [BRAND]. Set inside a sunlit warm-paper architectural studio, visitors orbit an original procedural 3D camper van with live wall cutaway, animating pop-top roof tent, opening rear barn doors, and convertible dinette-to-bed animation; customize cabinetry wood veneers (Nordic Birch, Smoked Walnut, Matte Sage), exterior overland paint, upholstery textiles, induction galley, compressor fridge, rooftop solar wattage, and lithium battery bank; analyze off-grid power autonomy days and GVWR payload weight balance in real time; enjoy subtle Web Audio wood-drawer and latch foley; and export a 2x studio PNG draftsman plate or printable architectural spec sheet.

- Audience: Overland travelers, custom camper van conversion clients, tiny-living architects, and bespoke vehicle outfitters specifying modular off-grid cabins.
- Goal: Let buyers visually configure every timber finish, sleeping layout, galley module, and off-grid solar/lithium power system while validating days off-grid, legal payload margin, and itemized build pricing before exporting a complete spec sheet.
- Tone: Warm architectural craft, grounded outdoor engineering, tactile Scandinavian drafting-room precision — inviting, honest, and richly detailed without cliched van-life hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './', build.sourcemap: false, and strict TypeScript compilation.
  - Configure Tailwind CSS with custom font families ('Fraunces' display, 'Plus Jakarta Sans' sans, 'JetBrains Mono' mono) and warm-paper architectural color tokens.
  - Centralize every studio text string, brand variable, wood veneer spec, exterior paint option, upholstery swatch, layout configuration, galley/fridge/comfort module (weights in kg, prices in USD), solar array tier (200W/400W/600W), lithium battery bank tier (2.4/4.8/7.2 kWh), daily appliance load defaults, and camera preset coordinates inside a single src/content.ts file so swapping [BRAND], [MODEL_NAME], [WORKSHOP_CITY], [TAGLINE], and [BASE_VAN_USD] updates the entire app and exports.
  - Build the 3D scene directly with vanilla Three.js inside a dedicated src/scene/CamperStage.ts class mounted into a React container with ResizeObserver, clean WebGL disposal, and OrbitControls from three/examples/jsm/controls/OrbitControls.js.
  - WebGL Headless & Cross-GPU Reliability Rule: Initialize WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, ACESFilmicToneMapping, toneMappingExposure 1.08, SRGBColorSpace, and pixelRatio capped at Math.min(window.devicePixelRatio, 2). NEVER use PMREMGenerator with HalfFloatType / RoomEnvironment float render targets or external HDRI/EXR/GLTF files, which risk black screens under headless Chromium or software WebGL. Instead, light the warm-paper studio with a crisp architectural daylight rig (HemisphereLight sky #FFF9ED / warm stone bounce #D8CDBB + sunlit DirectionalLight with PCFSoftShadowMap 2048x2048 shadows onto a warm-paper architectural plinth + cool soft fill DirectionalLight + warm interior cabin PointLights #FFB66B that glow warmly across timber cabinets when Cabin Lights or Dusk Camp mood is active) paired with procedural 512x512 CanvasTexture PBR albedo/bump/roughness maps for Nordic Birch woodgrain, Smoked Walnut timber, Matte Sage architectural laminate, woven linen upholstery, waterproof timber floor planks, ripstop canvas tent fabric, monocrystalline blue solar cells with silver busbars, and all-terrain tire tread.
  - Build a subtle Web Audio API tactile sound synthesizer in src/audio/cabinFoley.ts producing low warm wooden cabinet thuds, crisp brass latch clicks for rear barn doors, gentle pneumatic strut hiss when raising/lowering the pop-top roof, and subtle relay clicks for cabin lighting toggles. Strictly initialize AudioContext only after user interaction and expose a prominent Audio mute/unmute button.
  - Include a dedicated @media print stylesheet in src/index.css that hides the interactive 3D viewport and UI chrome and formats a crisp single-page warm-architectural A4/Letter build dossier containing a captured 3D render, itemized carpentry & systems BOM, solar/battery autonomy summary, and GVWR payload table.
  - Create ASSETS.md at project root documenting all self-hosted Fontsource packages, Lucide icons, and 100% procedural Three.js / Canvas / Web Audio assets.

## Variables
- [BRAND] — Workshop name (default: "Nomad Timber Works"). Fictional bespoke camper van outfitter name
- [MODEL_NAME] — Expedition cabin series (default: "Timberline 170"). Fictional modular camper van series designation
- [WORKSHOP_CITY] — Workshop location (default: "Bend, Oregon"). City and region printed on studio title blocks
- [TAGLINE] — Studio descriptor (default: "Hand-joined modular timber cabins built for multi-week off-grid travel."). Concise architectural tagline shown on header and export plate
- [BASE_VAN_USD] — Base expedition chassis & shell price (USD) (default: "64500"). Numeric base price in USD before modular interior and off-grid upgrades
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-camper-van-build-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-camper-van-build-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-camper-van-build-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
