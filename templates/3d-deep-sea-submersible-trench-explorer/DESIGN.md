---
name: "3D Deep-Sea Submersible Trench Explorer"
rounded: "full"
colors:
  hadal_void: "#030A14"
  twilight_abyss: "#09263D"
  pressure_hull_panel: "#0B1624"
  safety_ochre: "#E89A2C"
  sonar_cyan: "#22E3FF"
  hydrothermal_amber: "#FF6B2B"
  brushed_titanium: "#9CB0C4"
  ice_telemetry: "#E8F4FA"
typography:
  display_headings_vessel_callsigns: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_mission_briefings: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  hydrostatic_metrics_coordinates_sonar_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL viewport stage with 16px edge-safe HUD margins on desktop (12px on mobile). Keep at least 68% of the desktop viewport cleanly unobstructed around the centered 3D submersible; compact 52px top telemetry bar, 272px bottom-left sonar telemetry cluster, and a collapsible 308px right-side Helm & Controls drawer."
radius: "6px precision-chamfered instrument panels, 4px telemetry readouts and segmented switches, 9999px status LEDs and zone quick-jump pills."
---

# 3D Deep-Sea Submersible Trench Explorer — Design System

## Overview
Build a museum-grade interactive Three.js 3D deep-ocean research submersible and abyssal trench sonar terrain explorer for [BRAND]. The full-viewport WebGL stage showcases [VESSEL_NAME] piloting through [TRENCH_NAME] from the Twilight Zone (200m) to the Hadal Trench floor (10,900m), complete with a multi-part procedural titanium pressure sphere, safety-ochre buoyancy fairing, twin articulated hydraulic sample manipulators, rotating ducted thrusters, volumetric dual floodlight cones, drifting bioluminescent marine snow, hydrothermal chimneys, an active 3D sonar bathymetry sweep shader, live hydrostatic telemetry HUD, procedural Web Audio sonar and hull-creak synthesis, and offline 2x PNG mission plate plus JSON dive-log exports.

- Audience: Interactive 3D web enthusiasts, creative developers, oceanography educators, scientific visualization studios, and portfolio visitors exploring high-craft browser WebGL applications.
- Tone: Scientific, cinematic, precision-engineered, calm under abyssal pressure, completely free of hype or filler.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Hadal Void** `#030A14` — Primary deep-ocean viewport backdrop and abyssal fog base
- **Twilight Abyss** `#09263D` — Upper water column gradient, mesopelagic fog shift, and elevated HUD glass tint
- **Pressure Hull Panel** `#0B1624` — Translucent telemetry rail and collapsible helm drawer surface (82% opacity with 1px cyan-slate hairline)
- **Safety Ochre** `#E89A2C` — Primary hero accent on submersible syntactic foam fairing, beacon highlights, and depth warning markers
- **Sonar Cyan** `#22E3FF` — Secondary hero accent for active 3D bathymetry ping waves, topographic contours, floodlight optics, and live interactive controls
- **Hydrothermal Amber** `#FF6B2B` — Volcanic trench fissure glow, high-pressure stress warnings, and cockpit interior instrument warmth
- **Brushed Titanium** `#9CB0C4` — Metallic pressure sphere hull, articulated manipulator booms, and secondary technical labels
- **Ice Telemetry** `#E8F4FA` — Primary high-contrast HUD text and numeric telemetry readouts (exceeds WCAG AA contrast on dark glass)

## Typography
- **Display headings & vessel callsigns** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI labels & mission briefings** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Hydrostatic metrics, coordinates & sonar telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL viewport stage with 16px edge-safe HUD margins on desktop (12px on mobile). Keep at least 68% of the desktop viewport cleanly unobstructed around the centered 3D submersible; compact 52px top telemetry bar, 272px bottom-left sonar telemetry cluster, and a collapsible 308px right-side Helm & Controls drawer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js geometry, custom GLSL shaders, procedural CanvasTexture PBR maps (brushed titanium seams, syntactic foam micro-grain, glowing cockpit instrument dial texture, soft radial particle sprites), inline SVG bathymetry diagrams, and Lucide icons. Zero external images, HDRIs, or remote files.

## Shapes
- Border radius: 6px precision-chamfered instrument panels, 4px telemetry readouts and segmented switches, 9999px status LEDs and zone quick-jump pills. (token: `full`)

## Components
- Full-Viewport 3D Abyssal Ocean & Submersible Stage (Fixed 100vw x 100dvh full-bleed canvas container (z-0) supporting OrbitControls (pointer drag orbit, wheel zoom clamped 5.5–22 units, smooth damping) plus keyboard piloting (W/S surge, A/D yaw, Q/E depth trim, Space active sonar ping, 1-5 camera presets, H toggle HUD). On initial load, fire an automatic opening sonar bathymetry sweep at t=0.4s so the glowing cyan canyon ring is visible immediately.)
- Top Mission Command Bar (Fixed top bar (height 52px on desktop, 48px compact bar on 390px mobile collapsing secondary badges cleanly into the drawer), flex justify-between items-center, backdrop-blur-md bg-[#0B1624]/82 border border-[#22E3FF]/20 rounded-md mx-4 mt-3 px-3.5 z-20.)
- Bottom-Left Bathymetry Sonar Scope & Hydrostatic Telemetry Cluster (Fixed bottom-4 left-4 w-[286px] bg-[#0B1624]/82 backdrop-blur-md border border-[#22E3FF]/20 rounded-md p-3 z-20 on desktop; on mobile (<768px) collapses into a compact bottom telemetry strip (depth, pressure, ping button, open helm button) with zero overlap.)
- Bottom-Center Quick Camera Rig & Depth-Zone Bar (Fixed bottom-4 left-1/2 -translate-x-1/2 hidden md:flex items-center gap-1.5 bg-[#0B1624]/80 backdrop-blur-md border border-[#22E3FF]/20 rounded-full px-2 py-1.5 z-20. On mobile (<768px), camera presets are accessible inside the slide-up Helm drawer.)
- Collapsible Right-Side Helm, Manipulator & Mission Control Drawer (Fixed top-[76px] right-4 bottom-4 w-[308px] overflow-y-auto bg-[#0B1624]/84 backdrop-blur-md border border-[#22E3FF]/20 rounded-md p-3.5 z-20 on desktop; transforms smoothly into a responsive slide-up bottom sheet (max-h-[72dvh] inset-x-3 bottom-3) on mobile (<768px) with >=44px touch targets and zero horizontal overflow.)
- Procedural Web Audio Abyssal Soundscape Engine (Controlled globally from the top command bar Audio toggle plus subtle volume/status indicator inside the Helm drawer.)

## Do's and Don'ts
- Don't: No backend, API calls, external CDN scripts, Google Fonts links, remote HDRIs, remote GLTF models, stock photographs, or external audio files.
- Don't: No calendar years (such as 2024, 2025, 2026, 2027) or calendar dates anywhere in the UI, HUD, mission briefings, JSON exports, or PNG dive-log plates — use Mission Elapsed Time (MET T+HH:MM:SS) and Dive numbers only.
- Don't: No real oceanographic institutes, naval programs, or real submersible names, logos, or recognizable commercial hardware silhouettes.
- Don't: No HalfFloatType/FloatType render targets, PMREMGenerator RoomEnvironment, or MeshPhysicalMaterial transmission passes that can fail or render black screens in headless Chromium WebGL; always set preserveDrawingBuffer: true on WebGLRenderer.
- Don't: No source maps in dist/, no src/ copied to dist/, and keep total dist/ bundle size well under 20 MB.
- Don't: No overlapping HUD panels or horizontal overflow at 1440x900 desktop or 390x844 mobile; keep the 3D hero submersible prominently lit and unobstructed on first load.
- Don't: No blank canvas on load, zero console errors or WebGL shader compile warnings, and never start Web Audio before a user gesture.
- Don't: No mention of VibeFather anywhere inside the site except the optional [CREDIT] link, and never mention any third-party template library or competitor.

## Motion
- Continuous subtle 6-DOF hydrodynamic buoyancy hover, gentle pitch/roll response to surge speed and heading yaw, and smooth damped OrbitControls transitions between 5 camera presets (0.9s cubic ease-out).
- Real-time articulated 7-DOF manipulator arm kinematics interpolating smoothly across 4 functional poses (Stowed, Sample Reach, Core Drill, Specimen Grip) with spinning ducted thruster blades proportional to propulsion output.
- Expanding 3D active sonar bathymetry wave ring sweeping outward over the procedural trench terrain mesh over 3.2 seconds per ping, synchronized with a glowing radial sweep arm on the 2D HUD sonar scope.
- Continuous drifting bioluminescent marine snow, rising hydrothermal black-smoker plume particles, and subtle dual volumetric floodlight caustic shimmer.

## Imagery
100% procedural WebGL Three.js geometry, custom GLSL shaders, procedural CanvasTexture PBR maps (brushed titanium seams, syntactic foam micro-grain, glowing cockpit instrument dial texture, soft radial particle sprites), inline SVG bathymetry diagrams, and Lucide icons. Zero external images, HDRIs, or remote files.

## Tone
Scientific, cinematic, precision-engineered, calm under abyssal pressure, completely free of hype or filler.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-deep-sea-submersible-trench-explorer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
