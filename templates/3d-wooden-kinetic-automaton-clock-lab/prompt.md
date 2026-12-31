# 3D Wooden Kinetic Automaton Clock Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an extraordinary Three.js 3D handcrafted walnut and brushed-brass mechanical gear-train automaton clock physics lab for [BRAND], showcasing [CALIBRE_NAME]. The site presents a full-viewport procedural 3D skeletonized wooden clock featuring mathematically exact meshing involute spur gears, a deadbeat anchor escapement wheel, a swinging weighted brass bob pendulum, a wound mainspring barrel with power reserve indicator, coaxial minute/hour hands, and a Prussian-enamel planetary moonphase dial—all driven by synchronized angular velocity ratios. Visitors toggle Assembled, Exploded Assembly, and X-Ray Gear Train views plus Macro Escapement and Moonphase cameras, tune pendulum length, gear ratio presets, and simulation speed, listen to optional procedural Web Audio warm wooden escapement ticks, analyze a live 2D involute tooth & harmonic oscilloscope workbench, and export high-DPI PNG blueprint cards, printable PDF engineering sheets, and JSON calibration specs locally in the browser.

- Audience: Mechanical engineers, horology enthusiasts, industrial designers, kinetic sculptors, STEM educators, and craftsmanship-focused makers exploring precision wooden gear-train kinematics.
- Goal: Create an unmistakably tactile, warm-paper horological workshop in the browser where real involute gear geometry, deadbeat escapement stepping physics, acoustic feedback, and engineering specification exports work seamlessly with zero backend or external 3D asset dependencies.
- Tone: Artisanal horological benchcraft paired with rigorous mechanical precision: warm drafting-vellum clarity, exact tooth counts, modules, pitch diameters, and acoustic subtlety free of gimmicks or hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.minify: 'esbuild' so static bundles work from any subpath with zero source maps.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx and map font-display, font-sans, and font-mono in tailwind.config.js.
  - Centralize all brand variables, caliber narratives, gear-train ratio presets, timber/brass craft catalogs, escapement explanations, and workshop metadata inside a single src/content.ts file.
  - Implement genuine involute gear mathematics in src/scene/involuteGear.ts: compute pitch radius r_p = (m * Z) / 2, base radius r_b = r_p * cos(20deg), addendum r_a = r_p + m, dedendum r_d = r_p - 1.25 * m, involute flanks, beveled ExtrudeGeometry with crossed-out spokes, and exact meshing center distances C = m * (Z1 + Z2) / 2 with phase offset pi / Z2 so adjacent gears physically interlock without gaps or collisions.
  - Implement the synchronized horological physics engine in src/scene/clockKinematics.ts: pendulum period T = 2 * pi * sqrt(L / g), harmonic swing angle theta(t), discrete deadbeat escapement half-tooth stepping impulses on every zero-crossing propagating upstream and downstream by exact gear ratios, mainspring power reserve depletion, and planetary 59-tooth lunar moonphase progression.
  - Render the 3D scene in src/scene/ClockScene.ts with THREE.WebGLRenderer({ antialias: true, alpha: false, preserveDrawingBuffer: true }), THREE.SRGBColorSpace, THREE.ACESFilmicToneMapping (exposure 1.15), and THREE.PCFSoftShadowMap. NEVER use PMREMGenerator with HalfFloatType textures, external HDRI/EXR files, EffectComposer bloom passes, or MeshPhysicalMaterial transmission shaders that crash or render black in headless/software Chromium; achieve museum-grade walnut grain and radial brushed-brass sheen with MeshStandardMaterial, deterministic 512x512 CanvasTexture diffuse/bump/roughness maps (src/scene/woodBrassTextures.ts), and a calibrated multi-light workshop rig (warm overhead DirectionalLight key + cool drafting fill + brass rim PointLights + HemisphereLight).
  - Synthesize warm organic walnut-and-brass escapement tick-tock impulses and ratchet winding clicks purely in code via the Web Audio API in src/audio/clockAudio.ts (zero external audio files); remain strictly muted by default until the visitor clicks the header Escapement Audio toggle, then synchronize alternating tick/tock voices to exact pendulum zero-crossings.
  - Include a dedicated @media print stylesheet in src/index.css that hides UI chrome and prints a crisp archival drafting engineering sheet on A4 / US Letter.

## Variables
- [BRAND] — Horology workshop brand name (default: "Chronowood Atelier"). Fictional artisanal wooden clockmaking house displayed in the header, engraved brass plaque, and exported engineering sheets.
- [CALIBRE_NAME] — Automaton clock calibre designation (default: "Calibre CW-07 Meridian"). Fictional mechanical movement designation shown across the 3D lab, kinematic blueprints, and calibration export.
- [WORKSHOP_CITY] — Primary joinery workshop (default: "Neuchâtel Joinery Bench"). Fictional artisanal horology studio bench referenced in the engineering title block and footer.
- [POWER_RESERVE] — Mainspring power reserve spec (default: "8-Day Twin Barrel"). Baseline twin-barrel spring reserve shown in the hero telemetry and engineering dossier.
- [EDITION_NUMBER] — Bench serial plate engraving (default: "No. 014 / 050"). Small-batch workshop edition number engraved on the clock specification card and printed sheet.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-wooden-kinetic-automaton-clock-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-wooden-kinetic-automaton-clock-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-wooden-kinetic-automaton-clock-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
