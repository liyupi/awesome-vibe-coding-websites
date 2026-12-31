---
name: "3D Satellite Constellation Tracker"
rounded: "full"
colors:
  void_obsidian: "#030711"
  cockpit_slate: "#091224"
  instrument_border: "#1b3358"
  starlight_white: "#eef5ff"
  telemetry_mist: "#8ea7c7"
  optical_cyan: "#22e6ff"
  solar_amber: "#ffb547"
  signal_emerald: "#34f5b5"
  thermal_coral: "#ff5d6c"
typography:
  display_hud_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_descriptions: { family: "Inter", weights: [400, 500, 600] }
  telemetry_readouts_coordinates: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh cockpit viewport with zero page scroll on desktop; 52px top command bar, floating left (304px) and right (328px) glass rails inset 14px from screen edges, leaving >= 56% unobstructed central viewport for the 3D Earth and constellation. Internal panel padding 14px, tight 8px-10px instrumentation grid gaps, and generous tabular-nums alignment on every numeric readout."
radius: "Crisp technical chamfers: 12px for floating glass HUD panels, 8px for sub-cards and interactive presets, 6px for buttons and inputs, and 9999px for live telemetry status pills."
---

# 3D Satellite Constellation Tracker — Design System

## Overview
An aerospace-grade Three.js 3D low-Earth-orbit satellite constellation mission control center and optical inter-satellite link simulator for [BRAND] ([CONSTELLATION_CODE]). A full-viewport procedural 3D Earth globe with day/night illumination, night city lights, cloud deck, and Fresnel atmosphere is orbited by a 96-satellite Walker-Delta constellation with articulated solar wings, glowing laser mesh beams, optical photon pulses, and 8 steerable ground-station visibility cones. Users tune altitude (450-1,200 km), inclination, plane count, and time-warp to inspect real-time global latency heatmaps, shortest-path optical routing, link-budget dB telemetry, pass schedules, and offline CSV/JSON telemetry exports.

- Audience: Aerospace systems enthusiasts, orbital network architects, creative technologists, and technical teams evaluating real-time 3D geospatial telemetry interfaces.
- Tone: Precision aerospace instrumentation: calm, authoritative, data-dense yet visually uncluttered, combining crisp technical terminology with cinematic orbital light.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#030711` — Deep space canvas backdrop and viewport foundation
- **Cockpit Slate** `#091224` — Translucent glassmorphic HUD panels (at 78-84% opacity with subtle backdrop blur)
- **Instrument Border** `#1b3358` — Hairline 1px telemetry panel borders, hairline dividers, and inactive slider tracks
- **Starlight White** `#eef5ff` — Primary headings, active telemetry figures, and high-contrast labels
- **Telemetry Mist** `#8ea7c7` — Secondary labels, units, table headers, and inactive tab copy (WCAG AA compliant)
- **Optical Cyan** `#22e6ff` — Primary active accent: laser inter-satellite beams, atmospheric rim glow, active controls, and low-latency zones
- **Solar Amber** `#ffb547` — Secondary dramatic accent: active ground-station downlink beams, nightside city lights, selected route hops, and elevation warnings
- **Signal Emerald** `#34f5b5` — Nominal lock status pills, high-margin link budget indicators, and cross-plane laser confirmation
- **Thermal Coral** `#ff5d6c` — High-latency polar gap zones in the heatmap overlay and degraded link-margin alerts

## Typography
- **Display & HUD Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Labels & Descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry Readouts & Coordinates** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh cockpit viewport with zero page scroll on desktop; 52px top command bar, floating left (304px) and right (328px) glass rails inset 14px from screen edges, leaving >= 56% unobstructed central viewport for the 3D Earth and constellation. Internal panel padding 14px, tight 8px-10px instrumentation grid gaps, and generous tabular-nums alignment on every numeric readout.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL geometry, custom GLSL atmospheric & day/night planetary shaders, high-resolution offscreen CanvasTexture planetary atlases (albedo continents + bathymetry, specular ocean mask, bump relief, nightside city lights, and cloud layer), and crisp Lucide + custom inline SVG aerospace emblems. Zero external images, zero HDRI fetches, zero third-party CDNs.

## Shapes
- Border radius: Crisp technical chamfers: 12px for floating glass HUD panels, 8px for sub-cards and interactive presets, 6px for buttons and inputs, and 9999px for live telemetry status pills. (token: `full`)

## Components
- Full-Viewport Three.js 3D Orbital Stage (Fixed full-bleed canvas container (inset-0 w-full h-full) centered slightly toward the open cockpit window between the left and right rails on desktop, and occupying the full upper/background canvas on mobile 390x844 with smooth touch orbit and pinch-zoom.)
- Top Mission Command Header Bar (Fixed top translucent bar (h-[52px] px-4 flex items-center justify-between) with `bg-[#060d1b]/82 backdrop-blur-md border-b border-[#1b3358]/80`. On mobile (< 768px), collapses secondary toggles cleanly into a compact top strip (brand, MET, play/pause, export icon) so the header never wraps or overflows horizontally.)
- Left Floating Constellation & Optical Routing Rail (Desktop: floating left column (`fixed left-3.5 top-[66px] bottom-[50px] w-[304px] flex flex-col gap-3 overflow-y-auto pointer-events-auto`) with thin custom dark scrollbars. Mobile (< 768px): accessible via the bottom `Controls` tab as a smooth slide-up sheet covering at most 58% viewport height so the 3D globe remains visible above.)
- Right Floating Telemetry, Link Budget & Pass Schedule Rail (Desktop: floating right column (`fixed right-3.5 top-[66px] bottom-[50px] w-[328px] flex flex-col gap-3 overflow-y-auto pointer-events-auto`). Mobile (< 768px): accessible via the bottom `Telemetry` tab slide-up sheet.)
- Bottom Telemetry Status Strip & Mobile Command Dock (Fixed bottom bar (`h-[36px]` desktop centered/full-width with horizontal padding; `h-[56px]` mobile bottom dock with safe-area padding).)

## Do's and Don'ts
- Don't: Never include any hardcoded calendar years (such as 2024, 2025, 2026, 2027) or real-world calendar dates anywhere in the UI, tables, pass schedules, tooltips, or exports — always use relative Mission Elapsed Time (MET T+HH:MM:SS).
- Don't: Never mention or reference any real-world space agency, launch company, aerospace contractor, or commercial satellite constellation brand names, insignias, or mission names; keep all branding strictly tied to [BRAND] and fictional gateways.
- Don't: Never use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, external HDRI maps, or fragile post-processing EffectComposer pipelines that can produce blank or black WebGL screens in headless Chromium; use standard WebGLRenderer, explicit Three.js lights, procedural CanvasTextures, and custom GLSL Fresnel/additive shaders.
- Don't: Never load external CDN scripts, external fonts (fonts.googleapis.com), external Earth textures, or live third-party TLE/NORAD APIs; everything must run 100% offline as static files in dist/.
- Don't: Never enable production source maps (build.sourcemap must be false) and never copy src/ into dist/.
- Don't: Never obscure the 3D Earth globe behind opaque modals, marketing hero sections, or oversized panels on initial load; the glowing 3D Earth, 96 orbiting satellites, laser ISLs, and active ground-station cones must be immediately dramatic and visible at both 1440x900 desktop and 390x844 mobile.
- Don't: Never use clip-path hiding with IntersectionObserver reveals; all HUD elements and the WebGL stage must render visibly on initial load with zero console errors.
- Don't: Never mention VibeFather anywhere in the app copy except the optional [CREDIT] footer link.

## Motion
- Continuous 60fps orbital propagation of all 96 satellites along true 3D Keplerian ellipses with smooth quaternion attitude orientation (nadir-pointing bus, sun/velocity-aligned solar panels) and drifting Earth cloud deck.
- Live animated photon data pulses streaming along active multi-hop optical laser inter-satellite beams and pulsing elevation acquisition cones sweeping from active ground stations.
- Smooth damped OrbitControls rotation/zoom with spring-interpolated camera fly-to transitions when choosing camera presets (Global, Polar, Ground Lock, Sat Chase) or clicking a satellite/gateway.
- Subtle 160ms detent transitions on HUD controls and real-time Canvas/SVG telemetry sparklines scrolling smoothly without layout jitter; fully honors prefers-reduced-motion by reducing orbital playback speed and disabling pulsing animations.

## Imagery
100% procedural WebGL geometry, custom GLSL atmospheric & day/night planetary shaders, high-resolution offscreen CanvasTexture planetary atlases (albedo continents + bathymetry, specular ocean mask, bump relief, nightside city lights, and cloud layer), and crisp Lucide + custom inline SVG aerospace emblems. Zero external images, zero HDRI fetches, zero third-party CDNs.

## Tone
Precision aerospace instrumentation: calm, authoritative, data-dense yet visually uncluttered, combining crisp technical terminology with cinematic orbital light.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-satellite-constellation-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
