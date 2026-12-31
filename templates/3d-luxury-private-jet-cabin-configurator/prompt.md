# 3D Luxury Private Jet Cabin Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D luxury private jet interior cabin configurator and global non-stop range planner for [BRAND], showcasing the flagship [MODEL_NAME] ultra-long-range airframe. The site combines a full-viewport procedural 3D cutaway fuselage cabin with live PBR material swapping (leather, book-matched hardwood veneer, silk-wool carpet, and brushed architectural metals), interactive electrochromic oval window tint dimming, circadian lighting scenes (Daylight Cruise, Golden Sunset, Midnight Star), three switchable 3D cabin floorplans, a synchronized 2D blueprint inspector, a spherical great-circle global range map, optional Web Audio cabin acoustics, and offline PNG/PDF/JSON completion dossier exports.

- Audience: Ultra-high-net-worth aviation principals, bespoke cabin completion directors, flight department advisors, luxury industrial designers, and technical buyers evaluating custom long-range aircraft interiors.
- Goal: Deliver a tactile, zero-latency browser-native 3D cabin completion studio where visitors configure every interior surface and lighting mood, inspect cabin zones and global non-stop city-pair reach, and export an itemized completion dossier with zero backend dependencies.
- Tone: Architectural, restrained haute-aviation craftsmanship: calm authoritative precision, concrete aeronautical dimensions and material provenance, warm obsidian-and-champagne luxury without loud marketing superlatives.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.minify: 'esbuild' so static bundles open cleanly from any subpath with zero source maps.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx and map font-display, font-sans, and font-mono in tailwind.config.js.
  - Centralize all brand variables, cabin copy, finish catalogs, pricing deltas, floorplan zone specs, departure hubs, and city-pair telemetry inside a single src/content.ts file so replacing variables updates the entire application cleanly.
  - Build the 3D scene in dedicated pure Three.js modules (src/scene/CabinScene.ts, src/scene/proceduralTextures.ts, src/scene/cabinGeometry.ts) using THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true }), THREE.SRGBColorSpace, THREE.ACESFilmicToneMapping (exposure 1.12), and THREE.PCFSoftShadowMap.
  - NEVER use PMREMGenerator with HalfFloatType targets, external HDRI/EXR files, EffectComposer post-processing bloom passes, or MeshPhysicalMaterial clearcoat/transmission chains that fail or render black in headless/software WebGL; achieve rich specular realism with MeshStandardMaterial, procedural 512x512 CanvasTexture diffuse/bump/roughness maps, and a calibrated multi-light rig (HemisphereLight + exterior DirectionalLight sun casting soft shadows through oval windows + warm interior ceiling cove PointLights + subtle aisle rim fill).
  - Include a clean OrbitControls controller with smooth damping, polar/azimuth constraints keeping the cutaway cabin framed, automatic cubic-eased camera fly-to transitions that yield immediately on pointer drag, and a safe ResizeObserver + disposal lifecycle on unmount.
  - Add a dedicated @media print stylesheet in src/index.css that hides interactive controls and outputs a crisp, high-contrast architectural completion specification dossier on A4 / US Letter.
  - Synthesize optional subtle Web Audio API cabin hush and soft brushed-metal detent clicks in src/audio/cabinAudio.ts with zero external audio files; start AudioContext strictly after an explicit user click on the header Audio toggle (muted by default).

## Variables
- [BRAND] — Aviation completion brand name (default: "Aureon Aviation"). Fictional bespoke business aviation marque shown in the header, 3D nameplate, and exported dossier.
- [MODEL_NAME] — Flagship airframe model (default: "Aureon V-900 Sovereign"). Fictional ultra-long-range jet designation displayed across the configurator, blueprint, and range planner.
- [MAX_RANGE_NM] — Maximum non-stop range (default: "7,700 NM"). Baseline long-range endurance figure used in the hero readout and great-circle range envelope.
- [BASE_PRICE] — Base completion investment (default: "$68.4M"). Starting turnkey aircraft and baseline interior completion figure before bespoke material upgrades.
- [STUDIO_HUB] — Primary completion center (default: "Geneva Completion Atelier"). Lead bespoke interior engineering facility referenced in the consultation drawer and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-luxury-private-jet-cabin-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-luxury-private-jet-cabin-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-private-jet-cabin-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
