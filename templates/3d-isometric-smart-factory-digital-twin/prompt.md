# 3D Isometric Smart Factory Digital Twin

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-value B2B Three.js 3D isometric smart factory digital twin and real-time shop-floor telemetry command center for [BRAND] monitoring [PLANT_NAME] ([SHIFT_CODE]). Features a procedural animated automated manufacturing floor with articulated 6-axis robotic arms, moving assembly conveyors, an autonomous AGV fleet, an overhead gantry crane, glowing status beacons, instant Standard / Thermal Heatmap / Wireframe X-Ray view modes, clickable production cell drill-down charts (OEE, cycle time, defect PPM, kWh energy), interactive fault injection with live AGV auto-rerouting, synthesized Web Audio cues, and offline JSON/CSV shift telemetry export.

- Audience: Industrial IoT SaaS founders, smart manufacturing operations directors, robotics automation teams, and frontend architects showcasing real-time 3D telemetry products.
- Goal: Deliver a tactile, zero-backend B2B industrial digital twin where visitors inspect live 3D shop-floor motion, toggle thermal and X-Ray views, drill into cell OEE telemetry, simulate faults with live AGV bypass routing, and export shift telemetry reports in JSON or CSV.
- Tone: Precision dark-industrial engineering command center — calm, high-signal, disciplined futuristic minimalism with crisp tabular telemetry and zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks splitting three into a dedicated vendor chunk.
  - Import self-hosted Fontsource weights in src/main.tsx: @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600). Zero CDN font links.
  - Centralize ALL editable brand variables, plant metadata, 6 production cell specifications, baseline OEE/cycle/PPM/kWh telemetry profiles, fault simulation scenarios, AGV fleet definitions, and crane specs inside a single src/content.ts file.
  - Initialize Three.js with THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }), renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)), THREE.ACESFilmicToneMapping, exposure 1.12, and THREE.SRGBColorSpace.
  - NEVER use PMREMGenerator, HalfFloatType render targets, RoomEnvironment, external HDRI URLs, or EffectComposer post-processing passes (which risk black-screen failures in headless Chromium / software WebGL). Generate a procedural 512x256 offscreen CanvasTexture industrial sky-bay reflection map with THREE.EquirectangularReflectionMapping and THREE.SRGBColorSpace, paired with a crisp 4-light architectural rig (cool HemisphereLight, directional isometric key light with soft PCF shadow map, cyan rim DirectionalLight, and warm industrial bay PointLight).
  - Use a narrow-FOV isometric-feel PerspectiveCamera (fov: 28, initial isometric 3/4 framing showing all 6 cells, central conveyor, AGV loop, and overhead gantry crane cleanly centered) with damped pointer orbit, zoom clamping, raycasting cell selection, and smooth camera focus transitions.
  - Synthesize all subtle industrial telemetry ticks, mode-switch chirps, fault alert pulses, and recovery confirmation tones exclusively via Web Audio API inside src/audio/twinFoley.ts, initialized lazily on first user gesture and governed by a visible mute toggle in the top bar.

## Variables
- [BRAND] — Digital twin platform name (default: "Helios Twin OS"). Fictional industrial digital twin OS name displayed in the command header, report exports, and footer.
- [PLANT_NAME] — Monitored facility name (default: "Nordic Robotics Gigafab 04"). Fictional smart factory plant name shown in the top bar telemetry context and shift report header.
- [SHIFT_CODE] — Active shift & line identifier (default: "SHIFT-ALPHA · LINE B"). Timeless shift and production line identifier (never a calendar date) displayed in the HUD and exports.
- [TARGET_OEE] — Plant OEE target threshold (default: "92.5%"). Benchmark Overall Equipment Effectiveness percentage plotted as the reference threshold in telemetry charts.
- [ENERGY_BUDGET] — Shift peak power budget (default: "420 kW"). Plant power ceiling shown alongside live kW consumption metrics.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-isometric-smart-factory-digital-twin in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-isometric-smart-factory-digital-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-isometric-smart-factory-digital-twin · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
