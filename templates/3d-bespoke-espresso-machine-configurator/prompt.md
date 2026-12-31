# 3D Bespoke Espresso Machine Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D bespoke dual-boiler lever espresso machine configurator and live extraction physics studio for [BRAND] showcasing the [MODEL_NAME] crafted in [ATELIER_CITY]. Visitors orbit and inspect a fully procedural 3D machine with custom finishes, toggle an internal dual-boiler X-Ray cutaway with animated thermal plumbing and clickable engineering callouts, pull the interactive 3D brew lever to run a real-time 9-bar pressure-profiling extraction with animated golden crema pouring into a glass demitasse and synchronized analog brass gauges, listen to synthesized Web Audio pump and steam acoustics, and export a bespoke PNG specification sheet or printable PDF atelier quote.

- Audience: Discerning home espresso enthusiasts, specialty cafe founders, industrial design collectors, and bespoke hardware buyers configuring made-to-order machines.
- Goal: Let visitors explore every external material and internal thermal assembly in tactile 3D, experience realistic extraction physics directly on the machine, and export a complete priced build dossier offline.
- Tone: Refined Milanese industrial atelier—warm, tactile, mechanically authoritative, restrained, and exact.

## Stack
- Framework: Vite 6 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and clean production minification so the site runs from any static subpath with zero source maps.
  - Import self-hosted Fontsource faces in src/main.tsx: @fontsource/cormorant-garamond (weights 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500); register them in tailwind.config.ts under fontFamily display, sans, and mono.
  - Centralize all brand variables, material finish catalogs, pricing tiers, extraction presets, engineering callout notes, and UI copy inside a single src/content.ts module so swapping [BRAND], [MODEL_NAME], [ATELIER_CITY], [ENGRAVING_DEFAULT], and [BASE_PRICE_USD] updates the entire application cleanly.
  - Build the Three.js renderer with { antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true }, THREE.ACESFilmicToneMapping (exposure 1.12), THREE.SRGBColorSpace, and THREE.PCFSoftShadowMap; set pixelRatio clamped to Math.min(window.devicePixelRatio, 2).
  - Generate a safe procedural 1024x512 CanvasTexture studio reflection environment map (warm overhead softboxes, architectural skylight bands, warm travertine floor bounce, dark metallic specular strips) with mapping = THREE.EquirectangularReflectionMapping and colorSpace = THREE.SRGBColorSpace assigned directly to scene.environment—never use fragile HalfFloatType or PMREMGenerator pipelines that can fail or render black in headless software WebGL.
  - Generate all material micro-detail maps procedurally via HTML5 Canvas in src/three/textures.ts: lathe-turned wood grain color and bump maps (walnut, olivewood, ebony, roasted maple), directional brushed-metal roughness/bump maps, crisp dual analog pressure gauge dial faces (0-14 bar brew and 0-2.5 bar steam), hammered copper bump map, and a dynamic laser-etched brass nameplate CanvasTexture that re-renders whenever the user edits the engraving text.
  - Keep Web Audio API synthesis strictly inside src/audio/espressoAudio.ts with zero external audio files; lazily initialize AudioContext on the first user gesture, keep master gain gentle (<= 0.18), and wire a prominent Mute/Unmute toggle in the top bar.
  - Add a dedicated @media print stylesheet in src/index.css that hides the interactive 3D chrome and formats the Bespoke Atelier Specification Quote cleanly onto a crisp single-page warm-editorial invoice/spec sheet.

## Variables
- [BRAND] — Atelier Brand Name (default: "Officina Crema"). Fictional bespoke espresso atelier name shown in the header, engraved badge, and exported quote.
- [MODEL_NAME] — Machine Series Name (default: "Veloce IX Dual-Boiler"). Model designation for the bespoke lever espresso machine.
- [ATELIER_CITY] — Workshop Location (default: "Brera Workshop, Milan"). Fictional city and workshop quarter printed on the dossier and specification sheet.
- [ENGRAVING_DEFAULT] — Default Nameplate Engraving (default: "OFFICINA CREMA · NO. 042"). Initial text etched on the 3D front brass nameplate (no calendar years).
- [BASE_PRICE_USD] — Base Build Price (USD) (default: "4850"). Starting numeric price in US dollars before bespoke finish upgrades.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-bespoke-espresso-machine-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-bespoke-espresso-machine-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-espresso-machine-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
