# 3D Cafe Racer Electric Moto Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, full-viewport Three.js 3D bespoke minimalist cafe-racer electric motorcycle configurator and powertrain X-Ray cutaway studio for [BRAND] showcasing the [MODEL_CODE] flagship. Every 3D chassis strut, inverted front fork, spoked wheel, LED halo optic, sculpted leather saddle, and internal battery-to-motor powertrain component is generated procedurally in Three.js with physically tuned PBR lighting, real-time customization, live SVG torque-vs-RPM dyno curves, a city/highway range simulator, subtle procedural Web Audio electric turbine acoustics, and offline itemized build-sheet PNG and print PDF export.

- Audience: Bespoke electric vehicle collectors, industrial designers, automotive visualization engineers, and studio founders commissioning flagship interactive 3D product configurators.
- Goal: Let visitors inspect the bespoke electric motorcycle from every angle, fade smoothly into X-Ray powertrain cutaway mode, configure finishes, trims, tire treads, and battery packs with live telemetry and throttle simulation, and export a museum-grade itemized build sheet locally in the browser.
- Tone: Architectural, precision-machined, restrained European industrial luxury — crisp engineering telemetry paired with calm dark-room gallery drama, zero hype cliches.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and clean production chunking so dist/ stays well under 20 MB and loads cleanly from any static subpath.
  - Centralize every brand string, model name, finish swatch, leather stitch preset, tire tread profile, battery pack specification, dyno curve dataset, range physics parameter, camera preset, 3D hotspot annotation, and atelier studio address in a single file: src/content.ts.
  - Self-host all fonts exclusively through @fontsource/syne (weights 600, 700, 800), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) imported in src/main.tsx — zero remote Google Fonts links.
  - Build the Three.js WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, pixel ratio clamped to Math.min(window.devicePixelRatio, 2), THREE.ACESFilmicToneMapping with toneMappingExposure = 1.18, THREE.SRGBColorSpace, and PCFSoftShadowMap.
  - NEVER use PMREMGenerator with HalfFloatType/FloatType render targets, external .hdr/.exr environment files, or fragile post-processing bloom passes that can produce a black WebGL screen under headless Chromium/SwiftShader. Instead, engineer museum-grade reflections using a procedural 8-bit UnsignedByte CanvasTexture studio softbox environment (THREE.EquirectangularReflectionMapping) paired with calibrated multi-point lights (warm tungsten key SpotLight with shadows, cool slate-cyan rim DirectionalLight, overhead studio softbox Rect/Directional fill, subtle HemisphereLight, and interior powertrain accent PointLights).
  - Synthesize all procedural surface detail maps (metallic paint micro-flake roughness, brushed CNC billet aluminum grain, stitched saddle leather bump/normal texture, swappable cafe-ribbed / track-slick / scrambler-knobby tire tread bump textures, and engraved turntable degree markings) directly onto offscreen HTML canvases as THREE.CanvasTexture — zero external texture downloads.
  - Implement a dedicated modular Web Audio engine in src/audio/turbineSynth.ts using purely native AudioContext oscillators, bandpass/lowpass filters, subtle amplitude modulation, and soft stereo gain envelopes (unlocked strictly on user gesture, muted by default until toggled or throttle interacted with after enabling audio).
  - Include both an offline high-DPI HTML Canvas build-sheet PNG exporter (capturing renderer.domElement + crisp rendered typography, swatches, torque mini-graph, and itemized totals) and a clean @media print specification sheet stylesheet.

## Variables
- [BRAND] — Atelier brand name (default: "VoltMoto Atelier"). Fictional bespoke electric motorcycle builder name shown in header, crest, and build sheet.
- [MODEL_CODE] — Flagship model designation (default: "VM-01 STRADA"). Short alphanumeric chassis designation for the hero bike and build sheet header.
- [TAGLINE] — Atelier descriptor (default: "Hand-built electric cafe racers machined from solid billet."). Concise single-line subtitle displayed on the studio intro badge and build sheet.
- [ATELIER_CITY] — Atelier location (default: "Zurich Design District"). Fictional studio district printed on the build sheet and footer specification line.
- [CURRENCY] — Display currency code (default: "USD"). Three-letter currency code (USD, EUR, GBP) used for itemized configurator pricing.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-cafe-racer-electric-moto-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-cafe-racer-electric-moto-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-cafe-racer-electric-moto-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
