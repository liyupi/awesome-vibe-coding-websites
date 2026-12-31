# 3D Geothermal Microgrid Energy Twin

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-viewport B2B Three.js 3D smart renewable microgrid and geothermal energy digital twin command platform for [BRAND], monitoring [DISTRICT_NAME] on the [REGION] ([GRID_CAPACITY] peak, [GRID_FREQUENCY] nominal). Operators orbit and inspect a procedural coastal eco-district featuring spinning wind turbines, sun-tracking solar farms, a geothermal steam exchange plant with rising steam plumes, modular battery megabanks with state-of-charge LEDs, and luminous power-flow particles racing along elevated transmission arcs. Interactive wind speed, cloud cover, solar elevation, and city demand sliders plus a one-click Grid Outage Stress-Test drive automatic battery islanding, a live 24-hour stacked MW dispatch curve, real-time carbon-offset telemetry, and offline CSV, JSON, and PNG scenario exports.

- Audience: Energy utility executives, microgrid engineers, climate-tech SaaS buyers, municipal resilience planners, and industrial digital-twin engineering teams.
- Goal: Deliver an unmistakably high-craft, real-time 3D renewable microgrid command twin where every environmental slider and outage stress-test visibly reconfigures the 3D power grid, particle flows, and dispatch telemetry.
- Tone: Precision industrial energy telemetry: dark, crisp, calm, authoritative, high-contrast, and technically grounded with concrete megawatt, megawatt-hour, hertz, and carbon metrics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static builds resolve cleanly under any subpath with zero source maps.
  - Import self-hosted weights for @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Configure tailwind.config.js with fontFamily display ('Space Grotesk', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace) plus Volcanic Basalt Obsidian, Grid Cyan, Geothermal Magma Amber, Volt Emerald, and Solar Gold palette tokens.
  - Centralize all brand variables, district metadata, microgrid zone specs, scenario presets, initial slider parameters, and export formatters inside a single src/content.ts module.
  - Place the deterministic microgrid physics & 24-hour dispatch calculation engine in src/simulation.ts (cubic wind power curve, solar elevation and cloud attenuation, geothermal baseload plus islanding reserve ramp, battery SoC charging/discharging balance, frequency deviation model, and avoided CO2 calculation).
  - Instantiate THREE.WebGLRenderer with antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true, outputColorSpace = THREE.SRGBColorSpace, toneMapping = THREE.ACESFilmicToneMapping, toneMappingExposure = 1.15, and PCFSoftShadowMap. Never use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, EffectComposer, UnrealBloomPass, or MeshPhysicalMaterial transmission so rendering stays fast and black-screen-free under headless Chromium.
  - Synthesize all procedural surface textures via offscreen HTMLCanvasElement CanvasTexture maps (topographic contour elevation grid on dark basalt terrain, solar photovoltaic cell grid with silver busbars, eco-district illuminated facade window grids, ribbed cooling tower cladding, and BESS container louvres) plus additive glowing particle sprites for power-flow pulses and soft radial-gradient puffs for rising geothermal steam.
  - Fit the default District Overview camera framing precisely to the unobstructed viewport area left of the 360px right command dock and below the 64px top bar on desktop (1440x900) so the tallest wind turbine rotor tip, geothermal towers, coastal harbor, and eco-district skyline all sit inside the frame with at least 24px margin and zero clipping behind the top bar.

## Variables
- [BRAND] — Platform brand name (default: "GridPulse Twin"). Fictional B2B energy digital twin platform name
- [DISTRICT_NAME] — Microgrid district name (default: "Nordfjell Eco-District"). Fictional coastal eco-district monitored by the twin
- [REGION] — Geographic coastal region (default: "North Atlantic Coast"). Coastal zone displayed alongside the district title
- [GRID_CAPACITY] — Installed nameplate capacity (default: "122 MW"). Combined renewable and geothermal nameplate capacity
- [GRID_FREQUENCY] — Nominal grid frequency (default: "60 Hz"). Nominal alternating-current grid frequency (60 Hz or 50 Hz)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-geothermal-microgrid-energy-twin in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-geothermal-microgrid-energy-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-geothermal-microgrid-energy-twin · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
