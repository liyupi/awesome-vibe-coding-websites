# 3D Vintage Analog Camera Lens Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, zero-backend interactive 3D analog rangefinder camera and exploded optical-lens atelier for [BRAND] showcasing the [CAMERA_MODEL] and [LENS_LINE] prime lenses. The centerpiece is a fully procedural Three.js 3D camera stage with machined brass top plate, vulcanite leatherette wrap, rotating shutter-speed and ISO dials, interchangeable prime lens barrels (28mm, 35mm, 50mm, 90mm), an interactive exploded optical-element cutaway with live ray paths, and a working 9-blade mechanical aperture iris diaphragm. Pair the 3D workbench with a real-time depth-of-field bokeh optical viewfinder simulator, interactive glass-element optical blueprint with MTF curves, Web Audio mechanical cloth shutter release and dial detents, and a bespoke brass top-plate engraving customizer with genuine offline high-DPI PNG specification sheet export.

- Audience: Fine-art analog photographers, industrial designers, luxury hardware collectors, optical engineers, and design-led studios seeking a tactile interactive 3D product configurator and optical showcase.
- Goal: Let visitors inspect precision optical craftsmanship from every angle, feel mechanical camera detents through live 3D motion and synthesized Web Audio feedback, experiment with real exposure and depth-of-field physics, and export a personalized brass-engraved specification dossier.
- Tone: Architectural, unhurried, museum-curated optical craft: concrete micrometer tolerances, crisp instrument typography, restrained luxury warmth on deep obsidian surfaces, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and standard React plugin so static output in dist/ opens cleanly at any subpath.
  - Import self-hosted Fontsource CSS weights in src/main.tsx: @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600); register them in tailwind.config.ts as font-display, font-sans, and font-mono.
  - Centralize every piece of copy, brand identity, lens catalog (28mm/35mm/50mm/90mm), optical glass prescriptions, finish palettes, film emulsion profiles, craftsmanship specs, and default engraving strings inside a single src/content.ts file so swapping variables rebrands the entire atelier cleanly.
  - Implement the Three.js scene directly using vanilla three + OrbitControls from three/examples/jsm/controls/OrbitControls.js inside a clean React ref component with full ResizeObserver handling, animation-frame disposal, and preserveDrawingBuffer: true for offline PNG spec-card capture.
  - CRITICAL WebGL stability: NEVER use THREE.PMREMGenerator, THREE.HalfFloatType, EffectComposer, external .hdr/.exr environment maps, or MeshPhysicalMaterial.transmission > 0 (which requires extra floating-point FBO passes that can render black in headless Chromium or restricted GPUs). Instead light the camera with a rich multi-light museum studio rig (HemisphereLight + warm tungsten key DirectionalLight with PCFSoftShadowMap + cool optical cyan rim DirectionalLight + under-bounce warm brass PointLight + subtle fill DirectionalLight) and craft optical lens glass with MeshPhysicalMaterial using transparent: true, opacity: 0.44-0.58, roughness: 0.05, metalness: 0.14, clearcoat: 1.0, clearcoatRoughness: 0.04, iridescence: 0.85, anti-reflective color tints, and crisp retaining rings.
  - Generate all surface micro-textures procedurally at runtime via offscreen HTMLCanvasElement -> THREE.CanvasTexture: diamond-knurled brass bump map, brushed satin metal grain roughness map, fine vulcanite leatherette pebble bump map, engraved shutter-speed/ISO dial legends, and live dynamic brass top-plate engraving texture that updates whenever the user edits their inscription.
  - Synthesize all mechanical sounds purely via Web Audio API inside src/audio/shutterAudio.ts (zero external audio files): brass dial detent click (filtered micro impulse burst), mechanical cloth focal-plane shutter release (dual-curtain band-pass noise snap + spring resonance scaled to shutter speed), and film advance ratchet wind. Initialize AudioContext strictly on first user interaction and respect the top-bar mute toggle.
  - Provide a clean @media print stylesheet for printing the Atelier Specification Dossier cleanly on one A4/Letter page.

## Variables
- [BRAND] — Optical house brand name (default: "Optik Kronos"). Fictional precision camera maker name displayed in header, engraving, and spec sheet
- [CAMERA_MODEL] — Rangefinder body model name (default: "Kronos IV Rangefinder"). Fictional mechanical camera model designation
- [LENS_LINE] — Prime lens series name (default: "Aurelon"). Fictional optical prime series prefix used across 28mm, 35mm, 50mm, and 90mm lenses
- [ATELIER_CITY] — Atelier city and region (default: "Sarnen, Switzerland"). Workshop origin shown in engraving defaults and technical colophon
- [HERO_HEADLINE] — Hero stage headline (default: "Machined Brass. Ground Glass."). Short museum-grade display headline overlaid in the 3D atelier hero
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-vintage-analog-camera-lens-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-vintage-analog-camera-lens-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-vintage-analog-camera-lens-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
