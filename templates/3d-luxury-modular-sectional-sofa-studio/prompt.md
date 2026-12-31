# 3D Luxury Modular Sectional Sofa Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade Three.js 3D architectural living room configurator for [BRAND], an artisanal modular sofa studio based in [CITY]. Visitors assemble and customize the [COLLECTION_NAME] directly in a sunlit travertine gallery space using magnetic grid snapping, procedural PBR textiles, live architectural floor-plane laser rulers, adjustable solar daylight angles, and one-click JSON and print-ready PDF specification quotes.

- Audience: Interior architects, residential spatial planners, and discerning homeowners specifying bespoke modular seating for contemporary living spaces.
- Goal: Let clients configure exact room-scaled sectional footprints, compare tactile upholstery under realistic shifting daylight, verify walkway clearance, and export an itemized studio quote without leaving the browser.
- Tone: Architectural, serene, tactile, editorial Milanese luxury — restrained typography, warm limestone and terracotta materiality, millimeter spatial precision, zero sales clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so the production bundle loads cleanly from any static subpath with zero source maps.
  - Import self-hosted fonts from @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; map them in tailwind.config.js to font-display, font-sans, and font-mono.
  - Centralize all studio copy, brand defaults, currency formatting, module catalog metadata, upholstery specs, lighting presets, room presets, and quote disclaimers in a single src/content.ts file so changing variables updates every screen, tooltip, and exported document cleanly.
  - Configure Three.js WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, outputColorSpace = THREE.SRGBColorSpace, toneMapping = THREE.ACESFilmicToneMapping, toneMappingExposure = 1.08, and PCFSoftShadowMap. Never use HalfFloatType, PMREMGenerator, RoomEnvironment, or external HDRI files so headless Chromium and all desktop/mobile GPUs render crisp lit frames without black-screen WebGL failures.
  - Organize procedural 3D modules cleanly into src/three/sofaGeometry.ts (sculpted rounded-bevel pillowed cushion BufferGeometry generator, TubeGeometry French-seam piping loops, lumbar cushions, draped chaise throw, fluted travertine side table, and recessed smoked-oak plinths), src/three/materials.ts (512x512 seamless procedural CanvasTexture albedo, bump, and roughness maps for all four upholsteries, honed travertine, Venetian plaster, smoked walnut, woven rug, and brushed brass), src/three/roomStudio.ts (sunlit architectural L-walls, arched gallery niche with ceramic vessels, blackened-bronze mullioned window frame with angled sun-shaft shadow slats, travertine floor, and toggleable woven area rugs), and src/three/laserRulers.ts (floor-plane architectural dimension lines, extension ticks, walkway clearance perimeter, and crisp high-DPI canvas sprite measurement callouts).
  - Include a dedicated @media print stylesheet in src/index.css that hides the interactive 3D viewport chrome and floating docks while revealing a clean, high-contrast single-page A4/Letter specification quote sheet containing the captured 3D viewport snapshot, live dynamic SVG top-down floorplan with exact dimensions, upholstery swatch card, and itemized pricing ledger.

## Variables
- [BRAND] — Furniture studio name (default: "Forma Milano"). Fictional architectural furniture house displayed in the header wordmark, canvas watermark, and specification quote sheet.
- [COLLECTION_NAME] — Modular sofa collection name (default: "Brera Modular System"). Signature sectional product line shown in the studio subtitle and itemized quote header.
- [CITY] — Atelier city (default: "Milan"). Studio origin city displayed in the provenance tag and specification sheet.
- [CURRENCY] — Pricing currency code (default: "USD"). Currency symbol and formatting used across module cards, live total pill, and exported quote JSON/PDF (USD or EUR).
- [SHOWROOM_ADDRESS] — Showroom street address (default: "Via Solferino 18, Brera District"). Invented showroom street address printed on the architectural specification quote footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-luxury-modular-sectional-sofa-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-luxury-modular-sectional-sofa-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-modular-sectional-sofa-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
