# 3D Botanical Glass Terrarium Sculptor

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a serene, tactile Three.js 3D geometric glass botanical terrarium sculptor and closed-ecosystem microclimate simulator for [BRAND]. Set on a sunlit warm-paper architectural studio tabletop, the interactive WebGL centerpiece showcases [VESSEL_TITLE] with switchable faceted brass-and-glass vessels, four visible substrate layers (river pebbles, activated charcoal, sphagnum moss, and contoured dark loam), interactive click-to-plant and transform sculpting for procedural 3D fern fronds, velvet moss mounds, weathered driftwood, slate stones, and miniature mushrooms, live mist spritz bursts, humidity condensation droplets and solar-hour lighting transitions, subtle Web Audio mist spritz and conservatory ambience, and offline 2x PNG keepsake render export plus JSON arrangement save/load.

- Audience: Creative developers, interactive 3D designers, botanical artists, calm-web enthusiasts, and portfolio visitors exploring tactile procedural WebGL craft.
- Goal: Create an immediately serene, tactile 60fps browser-native 3D botanical sculpting studio that opens in a lush curated arrangement, feels joyful to customize and mist, and exports museum-grade 2x PNG botanical keepsake prints offline.
- Tone: Serene, tactile, architectural, editorial, botanically precise, calm and unhurried with zero hype or filler.

## Stack
- Framework: Vite 5 + React 18 + TS + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.minify: 'esbuild' for clean static deployment under any subpath.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map font-display, font-sans, and font-mono in tailwind.config.ts.
  - Initialize THREE.WebGLRenderer with antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true, outputColorSpace: THREE.SRGBColorSpace, toneMapping: THREE.ACESFilmicToneMapping, toneMappingExposure: 1.12, and PCFSoftShadowMap. Clamp pixelRatio to Math.min(window.devicePixelRatio, 2).
  - Never use HalfFloatType/FloatType render targets, PMREMGenerator RoomEnvironment passes, or MeshPhysicalMaterial transmission passes that can fail or render dark/black under software WebGL / headless Chromium. Render crisp architectural glass using a custom GLSL Fresnel + specular window-reflection + procedural Voronoi condensation-droplet ShaderMaterial (transparent: true, depthWrite: false) paired with metallic burnished brass edge frames.
  - Organize the project cleanly into src/content.ts (all brand, vessel, species taxonomy, biome presets, substrate layer descriptions, and atelier copy), src/three/createVessel.ts, src/three/createSubstrate.ts, src/three/createBotanicals.ts, src/three/createGlassShader.ts, src/three/TerrariumStage.ts, src/audio/conservatoryAudio.ts, src/utils/exportKeepsake.ts, and modular UI components under src/components/.
  - When the desktop right-side Studio drawer is open, apply a smooth horizontal camera framing offset (camera.setViewOffset or target shift) so the glass terrarium sits visually centered inside the open left-center studio canvas with generous margins.
  - Respect prefers-reduced-motion: dampen ambient frond sway, dust mote drift, and camera transitions while keeping sculpting, misting, solar lighting, and PNG export fully interactive. Dispose all WebGL resources cleanly on unmount.

## Variables
- [BRAND] — Botanical glasshouse name (default: "Verdant Vessel"). Fictional glasshouse studio or botanical design atelier.
- [VESSEL_TITLE] — Terrarium edition title (default: "No. 04 Fern & Slate Geodesic"). Archival title displayed in the header and keepsake print export.
- [STUDIO_PLACE] — Atelier workshop subtitle (default: "Solstice Conservatory Atelier"). Short studio line shown in the keepsake colophon.
- [CURATOR] — Botanical sculptor name (default: "Linnea Lindholm"). Fictional curator credited on the keepsake specimen plate.
- [BIOME_NOTE] — Ecosystem microclimate note (default: "Temperate Cloud-Forest Microclimate"). Short descriptive biome tag for the default curated ecosystem.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-botanical-glass-terrarium-sculptor in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-botanical-glass-terrarium-sculptor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-botanical-glass-terrarium-sculptor · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
