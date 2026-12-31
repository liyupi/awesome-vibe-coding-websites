# 3D Boutique Perfume Bottle Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive 3D haute-parfumerie crystal flacon configurator and bespoke scent composition atelier for [BRAND] in [CITY]. Features a real-time procedural Three.js cut-crystal perfume bottle with animated liquid meniscus, swappable sculptural caps, live gold-foil plaque engraving directly on the 3D vessel, a Top/Heart/Base botanical pyramid blender with live sillage radar, synthesized Web Audio atomizer mist foley, offline 2x PNG keepsake card export, and a luxury coffret gift checkout drawer.

- Audience: Luxury fragrance collectors, bespoke gift buyers, boutique perfumery houses, and digital design studios seeking a tactile spatial commerce flagship.
- Goal: Let visitors sculpt, personalize, test-spritz, and reserve a bespoke crystal perfume flacon while exporting a shareable 2x high-DPI formula keepsake card completely client-side.
- Tone: Poised, tactile, architectural haute-parfumerie editorial — restrained Parisian salon warmth with crisp craft precision and zero marketing hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks splitting three into its own vendor chunk so production bundles stay clean and fast.
  - Import self-hosted Fontsource weights in src/main.tsx: @fontsource/cormorant-garamond (400, 500, 600, 400-italic), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500). Zero CDN font links.
  - Centralize ALL editable brand metadata, default variables, curated scent archetypes, botanical note library, bottle silhouette definitions, cap material presets, plaque styles, coffret gift options, and editorial craft ledger copy in a single src/content.ts file.
  - Initialize Three.js with THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }), renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)), THREE.ACESFilmicToneMapping, exposure 1.15, and THREE.SRGBColorSpace.
  - NEVER use PMREMGenerator, HalfFloatType render targets, RoomEnvironment, external HDRI URLs, or EffectComposer post-processing passes (which risk black-screen failures under software WebGL / headless Chromium). Instead generate a procedural 512x256 offscreen CanvasTexture studio lightbox environment map with THREE.EquirectangularReflectionMapping and THREE.SRGBColorSpace, paired with a calibrated 5-light studio rig (HemisphereLight, warm key DirectionalLight, champagne rim SpotLight, tinted amber/rose liquid backlight PointLight, and warm pedestal bounce PointLight).
  - NEVER use MeshPhysicalMaterial transmission > 0 render-target refraction passes. Achieve museum-grade heavy cut-crystal optics reliably across every GPU and headless Chromium using dual-sided layered MeshPhysicalMaterial (outer FrontSide shell with opacity 0.28, roughness 0.05, metalness 0.08, clearcoat 1.0, clearcoatRoughness 0.03, envMapIntensity 2.2, depthWrite: false + inner BackSide crystal thickness shell at opacity 0.16 + thickened solid crystal base punt + bright chamfered specular highlight edges).
  - Keep Web Audio API synthesis strictly inside a dedicated src/audio/atelierFoley.ts module that lazily creates AudioContext on first user gesture and safely honors a global mute toggle.

## Variables
- [BRAND] — Perfume house name (default: "Maison Solène"). Fictional haute-parfumerie house wordmark shown in the header, plaque metadata, keepsake card, and coffret drawer.
- [CITY] — Atelier city (default: "Paris"). Origin city engraved on the bottle label and shown in the salon footer.
- [SIGNATURE_SCENT] — Default bespoke fragrance title (default: "SOLSTICE NO. 07"). Default edition name rendered live onto the 3D gold-foil plaque.
- [MONOGRAM] — Default 3D engraved monogram (default: "MS"). 1 to 3 uppercase initials stamped at the top of the 3D bottle nameplate.
- [DEDICATION] — Default engraved dedication line (default: "Pour Clara — Atelier Privé"). Personal engraving script displayed along the bottom of the 3D bottle plaque.
- [BASE_PRICE] — Base 100ml price in USD (default: "265"). Numeric USD base price for a 100 ml Extrait flacon before volume, concentration, or walnut coffret adjustments.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-boutique-perfume-bottle-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-boutique-perfume-bottle-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-boutique-perfume-bottle-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
