# 3D Bespoke Carbon Road Bike Builder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade Three.js 3D custom carbon aero road bicycle configurator and rider geometry fitting studio for [BRAND]. Visitors inspect a fully procedural 3D aero road bike on an obsidian studio turntable, customize frame finishes, raw carbon weaves, wheelset depths, drivetrains, cockpits, and saddles, view an animated exploded component assembly, analyze live gram weight and wind-tunnel aero watt-savings curves, compute personalized frame fit geometry, audition synthesized Web Audio freehub ratchet acoustics, and export a 2x studio PNG or printable architectural build sheet.

- Audience: Discerning road cyclists, custom framebuilder clients, industrial design studios, and luxury cycling ateliers evaluating bespoke high-performance builds.
- Goal: Let visitors configure a complete bespoke carbon road bicycle in real time, verify its engineering weight, aero performance, and rider fit geometry, and export a shareable studio specification plate.
- Tone: Architectural, precision-engineered, understated luxury — tactile Italian atelier craft meets wind-tunnel telemetry with zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './', build.sourcemap: false, and clean TypeScript strict compilation.
  - Configure Tailwind CSS with custom font families ('Syne' display, 'Plus Jakarta Sans' sans, 'JetBrains Mono' mono) and dark atelier color tokens.
  - Centralize every studio text string, brand variable, frame finish specification, component option (weights in grams, aero drag delta in watts, prices in USD), frame size geometry table (49/52/54/56/58 cm), camera preset coordinates, and lighting mood config inside a single src/content.ts file so swapping [BRAND], [MODEL_NAME], [ATELIER_CITY], [TAGLINE], and [BASE_PRICE_USD] updates the entire app and exports.
  - Build the 3D scene directly with vanilla Three.js inside a dedicated src/scene/BikeStage.ts class mounted into a React canvas container with ResizeObserver, clean WebGL disposal, and OrbitControls from three/examples/jsm/controls/OrbitControls.js.
  - WebGL Headless & Cross-GPU Reliability Rule: Initialize WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, ACESFilmicToneMapping, toneMappingExposure 1.18, SRGBColorSpace, and pixelRatio capped at Math.min(window.devicePixelRatio, 2). NEVER use PMREMGenerator with HalfFloatType / RoomEnvironment float render targets or external HDRI/EXR files, which cause black screens in headless Chromium and software WebGL. Instead, light the bike with a sculpted studio 5-light rig (HemisphereLight + warm key DirectionalLight with PCFSoftShadowMap 2048x2048 shadows + cool Chameleon Pearl rim DirectionalLight + Champagne Gold low kicker SpotLight + overhead soft strip Rect-simulated fill PointLight) combined with procedural 512x512 CanvasTexture albedo, bump, and roughness maps for 1K/UD woven carbon fiber, brushed metallic lacquer, perforated bar tape, tire tread, and machined disc rotors.
  - Generate a subtle procedural Web Audio API sound engine in src/audio/freehubAudio.ts synthesizing crisp 54-tooth ratchet freehub clicks (bandpass-filtered impulse bursts decaying naturally as rear-wheel angular velocity slows) plus ultra-soft mechanical detent clicks when switching parts or camera views. Strictly initialize AudioContext only after user interaction and expose a prominent mute/unmute toggle.
  - Include a dedicated @media print stylesheet in src/index.css that hides the interactive 3D canvas and dock chrome and renders a clean, high-contrast architectural single-page build specification sheet with itemized component table, total mass, wind-tunnel telemetry, and rider geometry blueprint.
  - Create ASSETS.md at project root documenting all self-hosted Fontsource packages, Lucide icons, and 100% procedural Three.js / Canvas / Web Audio assets.

## Variables
- [BRAND] — Atelier name (default: "Veloce Atelier"). Fictional bespoke carbon bicycle studio name
- [MODEL_NAME] — Flagship frame model (default: "Strada RS-01"). Fictional aero road frame designation
- [ATELIER_CITY] — Workshop location (default: "Bergamo, Italy"). City and country shown on studio spec plates
- [TAGLINE] — Studio subtitle (default: "Hand-laid monocoque carbon shaped in the wind tunnel."). Short architectural descriptor shown on header and exports
- [BASE_PRICE_USD] — Base frameset price (USD) (default: "4850"). Numeric USD price for the carbon frameset before hardware options
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-bespoke-carbon-road-bike-builder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-bespoke-carbon-road-bike-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-carbon-road-bike-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
