# 3D Luxury Sailing Catamaran Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-viewport interactive Three.js 3D luxury ocean-cruising sailing catamaran configurator for [BRAND], showcasing the [VESSEL_MODEL] floating on sunlit animated ocean waves. Users inspect the sculpted twin-hull catamaran from five smooth camera angles, lift the coachroof into a live cutaway salon view, customize hull gelcoat, decking planks, sail cloth weave, rooftop solar array, berth layout, and hybrid electric propulsion pack, inspect live cruising range and solar-harvest telemetry, and export an itemized yacht build sheet as JSON, high-DPI PNG snapshot, or print-ready PDF dossier.

- Audience: Prospective yacht owners, marine brokers, bespoke shipyard clients, and naval architecture buyers commissioning custom ocean-cruising multihulls.
- Goal: Deliver an unmistakably high-craft 3D configurator where every aesthetic and engineering selection visibly transforms the procedural vessel in real time and produces an itemized commission dossier.
- Tone: Architectural maritime luxury: calm, precise, tactile, technical yet sunlit and restrained—zero hype, concrete nautical engineering metrics and pricing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static hosting under any subpath resolves relative assets cleanly with no source maps.
  - Import self-hosted weights for @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure tailwind.config.js with fontFamily display ('Cormorant Garamond', serif), sans ('Plus Jakarta Sans', sans-serif), and mono ('JetBrains Mono', monospace) plus custom deep pelagic navy, Aegean teal, and champagne brass tokens.
  - Centralize all brand variables, vessel dimensions, gelcoat swatches, decking finishes, sailcloth weaves, solar array tiers, hybrid propulsion specs, interior palettes, berth layouts, camera presets, and itemized base/option pricing inside a single src/content.ts module.
  - Instantiate THREE.WebGLRenderer with antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true, outputColorSpace = THREE.SRGBColorSpace, toneMapping = THREE.ACESFilmicToneMapping, toneMappingExposure = 1.12, and PCFSoftShadowMap. Never use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, EffectComposer, or MeshPhysicalMaterial transmission so rendering stays fast and black-screen-free under headless Chromium.
  - Build a clean procedural PBR material factory using offscreen HTMLCanvasElement CanvasTexture maps (teak planking with dark caulk seams, diagonal ripstop/carbon laminate sailcloth weave, monocrystalline solar cell grid with silver busbars, woven bow trampoline mesh, oak salon floorboards, and brushed stainless stanchions) plus a custom GLSL Gerstner-wave sunlit ocean ShaderMaterial with Fresnel sky reflection, turquoise subsurface crest glow, sun-glitter specular path, and bow/stern foam wakes.
  - Include a dedicated @media print stylesheet in src/index.css that hides floating WebGL controls and renders a crisp white-paper navy-and-brass Vessel Specification Dossier with an embedded canvas snapshot and itemized option table.

## Variables
- [BRAND] — Yacht builder name (default: "Aurelia Marine"). Fictional luxury catamaran atelier name
- [VESSEL_MODEL] — Catamaran model designation (default: "Aurelia 62"). Model name and length designation in feet
- [HOME_PORT] — Shipyard home port (default: "Antibes, Mediterranean"). Port and cruising region shown on the dossier
- [TAGLINE] — Vessel positioning line (default: "Bluewater Hybrid Sailing Catamaran"). Short descriptor beneath the vessel name
- [CURRENCY] — Pricing currency code (default: "USD"). Three-letter currency code such as USD or EUR
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-luxury-sailing-catamaran-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-luxury-sailing-catamaran-deck-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-sailing-catamaran-deck-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
