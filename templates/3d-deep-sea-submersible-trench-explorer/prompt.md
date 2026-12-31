# 3D Deep-Sea Submersible Trench Explorer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D deep-ocean research submersible and abyssal trench sonar terrain explorer for [BRAND]. The full-viewport WebGL stage showcases [VESSEL_NAME] piloting through [TRENCH_NAME] from the Twilight Zone (200m) to the Hadal Trench floor (10,900m), complete with a multi-part procedural titanium pressure sphere, safety-ochre buoyancy fairing, twin articulated hydraulic sample manipulators, rotating ducted thrusters, volumetric dual floodlight cones, drifting bioluminescent marine snow, hydrothermal chimneys, an active 3D sonar bathymetry sweep shader, live hydrostatic telemetry HUD, procedural Web Audio sonar and hull-creak synthesis, and offline 2x PNG mission plate plus JSON dive-log exports.

- Audience: Interactive 3D web enthusiasts, creative developers, oceanography educators, scientific visualization studios, and portfolio visitors exploring high-craft browser WebGL applications.
- Goal: Deliver an unforgettable, smooth 60fps browser-native 3D oceanographic simulator that feels immediately dramatic on first paint, rewards hands-on depth piloting and mechanical inspection, and exports crisp high-DPI mission telemetry plates offline.
- Tone: Scientific, cinematic, precision-engineered, calm under abyssal pressure, completely free of hype or filler.

## Stack
- Framework: Vite 5 + React 18 + TS + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.minify: 'esbuild' so static files run cleanly from any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map font-display, font-sans, and font-mono in tailwind.config.ts.
  - Initialize THREE.WebGLRenderer with antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true, outputColorSpace: THREE.SRGBColorSpace, toneMapping: THREE.ACESFilmicToneMapping, and toneMappingExposure: 1.22. Clamp pixelRatio to Math.min(window.devicePixelRatio, 2).
  - Avoid HalfFloatType/FloatType render targets, PMREMGenerator RoomEnvironment passes, and MeshPhysicalMaterial transmission passes so the scene renders reliably with rich metallic contrast even on software WebGL / headless Chromium without black screens. Achieve PBR surface fidelity via procedural CanvasTexture bump/roughness/albedo maps and a multi-source abyssal lighting rig.
  - Organize code cleanly into src/content.ts (all brand, vessel, trench, depth zone, specimen, and mission copy), src/three/createSubmersible.ts, src/three/createTrenchTerrain.ts, src/three/createOceanEffects.ts, src/three/SubmersibleStage.ts, src/audio/abyssalAudio.ts, src/utils/exportDiveLog.ts, and modular HUD components under src/components/.
  - Respect prefers-reduced-motion: reduce ambient bobbing, marine snow drift speed, and camera transition velocity when enabled while keeping all interactive piloting, sonar sweeps, and exports functional.
  - Include a clean WebGL fallback notice only if canvas context creation fails, and dispose all geometries, materials, textures, and AnimationFrame handles cleanly on unmount.

## Variables
- [BRAND] — Research organization name (default: "Hadal Deep"). Fictional deep-ocean research institute or expedition name.
- [VESSEL_NAME] — Submersible callsign (default: "DSV Pelagos-7"). Fictional crewed research submersible designation.
- [TRENCH_NAME] — Abyssal trench sector (default: "Kermadec Rift Sector"). Oceanic trench or ridge sector being surveyed.
- [MISSION_CODE] — Expedition dive code (default: "HD-09 Abyssal Survey"). Short mission identifier shown in HUD and exported dive plates.
- [LEAD_PILOT] — Chief mission pilot (default: "Dr. Maren Solberg"). Fictional lead pilot listed in mission telemetry and dive-log exports.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-deep-sea-submersible-trench-explorer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-deep-sea-submersible-trench-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-deep-sea-submersible-trench-explorer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
