# 3D Hydrofoil Electric Boat Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D carbon-fiber electric hydrofoil day-cruiser configurator and live foiling flight-height simulator for [BRAND], featuring the [MODEL_NAME] vessel. The centerpiece is a full-bleed procedural 3D marine viewport floating over sunlit animated ocean swells where users drag a 0-32 knot throttle to watch the boat physically lift out of the water onto submerged carbon T-foils above 16 knots with wake dissipation, real-time drag and kWh/nm efficiency curves, tactile hull/teak/bimini/battery customization, and offline 2x PNG and print-to-PDF itemized marine build sheet export.

- Audience: Prospective electric yacht owners, marine naval architects, industrial designers, and luxury mobility collectors evaluating hydrofoil efficiency and commissioning bespoke vessel trim.
- Goal: Let visitors experience the dramatic hydrodynamic transition from displacement to silent foiling flight in real-time 3D, tailor every finish and battery option with instant visual and price feedback, and export a studio-grade itemized commissioning build sheet.
- Tone: Architectural, precision nautical, calm Mediterranean luxury — tactile engineering clarity with zero hype clichés and zero calendar dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works from any subpath with no source maps.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; configure fontFamily.display, fontFamily.sans, and fontFamily.mono in tailwind.config.js.
  - Centralize all brand metadata, vessel copy, trim swatch options, battery specs, hydrodynamic physics lookup curves, camera preset labels, engineering specs, and commissioning sheet copy inside a single src/content.ts module.
  - Create a dedicated src/scene/HydrofoilScene.ts class using pure Three.js (WebGLRenderer with antialias: true, preserveDrawingBuffer: true, ACESFilmicToneMapping, exposure 1.08, SRGBColorSpace, DPR capped at 2) so canvas capture and resize handling are deterministic.
  - CRITICAL headless-WebGL stability rule: NEVER use PMREMGenerator, HalfFloatType/FloatType render targets, EffectComposer post-processing, or external HDRI/GLTF files. Build rich marine reflections and realism purely through a multi-light coastal rig (warm golden-hour directional sun with 2048x2048 PCFSoftShadowMap, deep-ocean HemisphereLight, azure water bounce DirectionalLight, and rim accent light), a procedural gradient sky dome with soft solar glow, and high-resolution CanvasTexture PBR albedo/roughness/bump maps (woven carbon fiber, planked Burmese/silver/espresso teak with black caulk seams, stitched marine upholstery, brushed titanium).
  - Synthesize optional gentle marine soundscape (soft electric pod harmonic whine scaling smoothly with kW draw plus subtle filtered hull water rush that hushes into airy whisper above 16 kn) purely via Web Audio API in src/audio/MarineAudio.ts, initialized strictly on explicit user toggle click.
  - Include a dedicated @media print stylesheet in src/index.css formatting the Itemized Marine Build Sheet cleanly for A4/US Letter PDF export with dark-on-white architectural typography, embedded snapshot render, and hidden interactive controls.

## Variables
- [BRAND] — Marine Shipyard Brand (default: "VelaFoil Marine"). Fictional electric hydrofoil yacht builder name
- [MODEL_NAME] — Vessel Model Designation (default: "VF-28 Horizon"). Short alphanumeric vessel model code and name
- [TAGLINE] — Hero Positioning Line (default: "Zero-wake carbon flight above sunlit swells"). Concise 5-8 word marine luxury subtitle
- [SHIPYARD_LOCATION] — Atelier Shipyard Address (default: "Quay 14, Port Vauban Basin, Antibes"). Fictional coastal commissioning quay
- [BASE_PRICE] — Base Vessel Commission Price (default: "$348,000"). Starting USD price before bespoke trim options
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-hydrofoil-electric-boat-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-hydrofoil-electric-boat-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-hydrofoil-electric-boat-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
