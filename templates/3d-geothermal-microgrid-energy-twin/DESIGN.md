---
name: "3D Geothermal Microgrid Energy Twin"
rounded: "full"
colors:
  volcanic_obsidian: "#060B12"
  graphite_console: "#0D1623"
  grid_cyan: "#22E3C9"
  geothermal_magma: "#FF6B2B"
  volt_emerald: "#34D399"
  solar_gold: "#F5B942"
  ice_mist: "#EAF2F8"
  steel_telemetry: "#8AA1B4"
typography:
  platform_title_district_header_zone_inspection_headings_and_modal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  command_controls_slider_labels_scenario_buttons_and_operational_descriptions: { family: "Inter", weights: [400, 500, 600] }
  megawatt_dispatch_metrics_frequency_readouts_battery_soc_carbon_offset_and_event_logs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw by 100dvh 3D command viewport with floating dark-glass overlays inset 16px on desktop (10px on mobile), 360px right command dock keeping over 70% of the coastal diorama unobstructed, crisp 12px/14px card rhythm, and 44px minimum touch targets on mobile."
radius: "Technical industrial corners: 14px for floating command panels, 10px for control cards and buttons, 999px pills for zone camera presets and grid-status badges."
---

# 3D Geothermal Microgrid Energy Twin — Design System

## Overview
A full-viewport B2B Three.js 3D smart renewable microgrid and geothermal energy digital twin command platform for [BRAND], monitoring [DISTRICT_NAME] on the [REGION] ([GRID_CAPACITY] peak, [GRID_FREQUENCY] nominal). Operators orbit and inspect a procedural coastal eco-district featuring spinning wind turbines, sun-tracking solar farms, a geothermal steam exchange plant with rising steam plumes, modular battery megabanks with state-of-charge LEDs, and luminous power-flow particles racing along elevated transmission arcs. Interactive wind speed, cloud cover, solar elevation, and city demand sliders plus a one-click Grid Outage Stress-Test drive automatic battery islanding, a live 24-hour stacked MW dispatch curve, real-time carbon-offset telemetry, and offline CSV, JSON, and PNG scenario exports.

- Audience: Energy utility executives, microgrid engineers, climate-tech SaaS buyers, municipal resilience planners, and industrial digital-twin engineering teams.
- Tone: Precision industrial energy telemetry: dark, crisp, calm, authoritative, high-contrast, and technically grounded with concrete megawatt, megawatt-hour, hertz, and carbon metrics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Volcanic Obsidian** `#060B12` — Primary night-command canvas atmosphere, backdrop void, and modal base
- **Graphite Console** `#0D1623` — Translucent command dock, floating telemetry pills, and chart containers
- **Grid Cyan** `#22E3C9` — Primary clean power-flow arcs, wind generation telemetry, active camera indicators, and healthy frequency lock
- **Geothermal Magma** `#FF6B2B` — Geothermal wellhead glow, baseload dispatch series, thermal piping, and outage islanding alert accent
- **Volt Emerald** `#34D399` — Battery megabank charging status, islanded storage stabilization bars, and avoided carbon readouts
- **Solar Gold** `#F5B942` — Sun-tracking photovoltaic dispatch channel, midday irradiance highlights, and solar array status
- **Ice Mist** `#EAF2F8` — High-contrast primary UI text, active numerals, and icons on dark surfaces (WCAG AAA)
- **Steel Telemetry** `#8AA1B4` — Secondary engineering captions, chart axes, scale annotations, and hairline borders

## Typography
- **Platform title, district header, zone inspection headings, and modal titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Command controls, slider labels, scenario buttons, and operational descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Megawatt dispatch metrics, frequency readouts, battery SoC, carbon offset, and event logs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw by 100dvh 3D command viewport with floating dark-glass overlays inset 16px on desktop (10px on mobile), 360px right command dock keeping over 70% of the coastal diorama unobstructed, crisp 12px/14px card rhythm, and 44px minimum touch targets on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D coastal energy infrastructure, sculpted dark-basalt terrain with topographic contour shading, animated dark harbor water shader, multi-layered atmospheric fjord horizon ridges, offscreen CanvasTexture architectural facades and photovoltaic cell grids, additive luminous power-flow particles, inline SVG 24-hour dispatch chart and brand hexagon emblem, plus Lucide icons. Zero external images, zero external HDRI/GLTF files, zero third-party URLs.

## Shapes
- Border radius: Technical industrial corners: 14px for floating command panels, 10px for control cards and buttons, 999px pills for zone camera presets and grid-status badges. (token: `full`)

## Components
- Full-Viewport Procedural Three.js Coastal Microgrid Digital Twin Stage (Fixed full-bleed 100vw by 100dvh WebGL canvas behind translucent dark-glass HUD panels. Default District Overview camera explicitly frames the entire peninsula inside the unobstructed viewport area left of the 360px right command dock and below the 64px top bar with >= 24px clearance around the tallest wind turbine blades and coastline. Supports smooth OrbitControls drag, clamped polar angle above sea level, scroll/pinch zoom, and click-to-inspect Raycaster picking on any of the six zones.)
- Top Command Header & 5-Zone Camera Focus Strip (Floating translucent dark-glass bar (#060B12 at 82% opacity, 12px backdrop blur, 1px rgba(234,242,248,0.12) hairline border) pinned 14px from top on desktop. On mobile (< 768px), displays [BRAND] + [DISTRICT_NAME], grid-state badge, and concise labeled action buttons ('Outage', 'Export') while placing all five compact camera pills ('Overview', 'Geo', 'Wind', 'BESS', 'Grid') cleanly in one non-clipping strip over the lower edge of the 3D canvas.)
- Bottom-Left Explicit-Scale Grid Telemetry Ribbon (Pinned bottom-left on desktop (inset 16px left/bottom) as a compact 4-column translucent dark-glass capsule keeping the 3D coastal silhouette completely unobstructed. On mobile (< 768px), renders as a balanced 2x2 grid directly above the collapsible bottom command drawer so all four metrics remain visible at a glance.)
- Right Floating Microgrid Command & Stress-Test Dock (3 Tabs) (Fixed right-side floating glass panel (360px wide, top 78px to bottom 16px, pinned tab bar, internally scrollable workspace, pinned Net Reserve & Export footer) on desktop. On mobile (< 768px), collapses into a docked bottom sheet with a clear 'Controls & Dispatch' handle (showing live Net MW + Outage toggle when collapsed, expanding to 45dvh with >= 44px touch targets when opened) so the upper 3D coastal twin stays crisp and interactive.)
- Scenario Report & Telemetry Export Modal (Centered 760px max-width dark-glass modal on desktop (full-screen scrollable drawer on mobile) with tabular monospace preview table and clear close control.)

## Do's and Don'ts
- Don't: No real energy utility companies, wind turbine manufacturers, battery vendors, geothermal firms, or industrial SCADA trademarks anywhere in code, copy, or labels.
- Don't: No hardcoded calendar years or dated timestamps (such as four-digit years or calendar months) anywhere in the UI, event logs, CSV exports, or JSON scenario files—use timeless cycle hours and T+MM:SS elapsed ticks.
- Don't: No external CDN scripts, external Google Fonts links, external HDRI/EXR environment maps, remote GLTF/GLB models, or third-party image URLs.
- Don't: No PMREMGenerator, RoomEnvironment, HalfFloatType render targets, EffectComposer, UnrealBloomPass, or MeshPhysicalMaterial transmission shaders that risk black screens or shader stalls in headless Chromium.
- Don't: No backend, API calls, authentication, analytics, or external form submissions.
- Don't: No source maps in production build (build.sourcemap: false) and keep total dist/ size well under 20 MB.
- Don't: Never clip the tallest wind turbine blades or geothermal towers behind the top navigation bar in the default desktop overview camera, and never leave telemetry progress bars without explicit scale or capacity labels.
- Don't: No icon-only unlabeled toolbars on mobile and no duplicate toggle labels between the camera focus strip and top action controls.
- Don't: No mention of VibeFather or any competitor anywhere in the site except the optional [CREDIT] footer attribution if enabled.
- Don't: Never hide visible sections behind zero-height or clip-path reveal traps; the 3D scene and command HUD must render immediately on load at both 1440x900 desktop and 390x844 mobile with zero console errors.

## Motion
- Continuous 60fps Three.js simulation: wind turbine rotors spin smoothly proportional to Wind Speed (m/s), solar tracker rows tilt dynamically to Solar Elevation, and layered soft steam puffs rise and drift downwind from the geothermal cooling towers.
- Luminous additive particle streams race continuously along elevated curved 3D transmission conduits between generators, substation, battery megabanks, and the eco-district; particle speed, brightness, and direction reverse smoothly between battery charging and discharging.
- One-click Grid Outage Stress-Test triggers an immediate visual fault sequence: mainland tie-line pulses crimson then disconnects dark, substation fault beacons blink amber-red, battery megabank LED columns shift to high-output amber-emerald discharge, and power particles reroute instantaneously from the BESS park into the city feeders.
- Smooth cubic-eased camera flight transitions between the five zone presets and clicked 3D structures while always yielding instantly to pointer drag or wheel zoom.
- Respect prefers-reduced-motion by pausing continuous particle streaming, steam drift, and rotor rotation while keeping instant slider responses, static directional power arrows, camera focus jumps, and outage state colors fully functional.

## Imagery
100% procedural Three.js 3D coastal energy infrastructure, sculpted dark-basalt terrain with topographic contour shading, animated dark harbor water shader, multi-layered atmospheric fjord horizon ridges, offscreen CanvasTexture architectural facades and photovoltaic cell grids, additive luminous power-flow particles, inline SVG 24-hour dispatch chart and brand hexagon emblem, plus Lucide icons. Zero external images, zero external HDRI/GLTF files, zero third-party URLs.

## Tone
Precision industrial energy telemetry: dark, crisp, calm, authoritative, high-contrast, and technically grounded with concrete megawatt, megawatt-hour, hertz, and carbon metrics.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-geothermal-microgrid-energy-twin · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
