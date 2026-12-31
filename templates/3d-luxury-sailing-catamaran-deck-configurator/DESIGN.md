---
name: "3D Luxury Sailing Catamaran Configurator"
rounded: "full"
colors:
  pelagic_abyss: "#071422"
  deep_marina_slate: "#0D2134"
  aegean_horizon: "#12687C"
  champagne_brass: "#D4AF6A"
  alabaster_sail: "#F4F6F8"
  seafoam_mist: "#9BB6C4"
  teak_warmth: "#A67449"
typography:
  display_headings_shipyard_wordmark_vessel_designation_and_dossier_title: { family: "Cormorant Garamond", weights: [500, 600] }
  configurator_labels_tab_navigation_option_cards_and_body_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  maritime_telemetry_readouts_cruising_range_figures_kw_metrics_and_itemized_prices: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw by 100dvh interactive 3D viewport with floating architectural glass overlays inset 20px on desktop (12px on mobile), 356px wide right configurator dock leaving over 70% unobstructed ocean stage, 12px/16px internal card rhythm, and 44px minimum touch targets on mobile."
radius: "Crisp nautical architectural corners: 16px for floating glass panels, 12px for swatch and package cards, 999px pill strips for camera presets and atmosphere toggles."
---

# 3D Luxury Sailing Catamaran Configurator — Design System

## Overview
A full-viewport interactive Three.js 3D luxury ocean-cruising sailing catamaran configurator for [BRAND], showcasing the [VESSEL_MODEL] floating on sunlit animated ocean waves. Users inspect the sculpted twin-hull catamaran from five smooth camera angles, lift the coachroof into a live cutaway salon view, customize hull gelcoat, decking planks, sail cloth weave, rooftop solar array, berth layout, and hybrid electric propulsion pack, inspect live cruising range and solar-harvest telemetry, and export an itemized yacht build sheet as JSON, high-DPI PNG snapshot, or print-ready PDF dossier.

- Audience: Prospective yacht owners, marine brokers, bespoke shipyard clients, and naval architecture buyers commissioning custom ocean-cruising multihulls.
- Tone: Architectural maritime luxury: calm, precise, tactile, technical yet sunlit and restrained—zero hype, concrete nautical engineering metrics and pricing.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pelagic Abyss** `#071422` — Primary translucent dark-glass HUD panels, top navigation veil, and modal backdrops
- **Deep Marina Slate** `#0D2134` — Elevated option cards, nested telemetry pills, and active tab containers
- **Aegean Horizon** `#12687C` — Oceanic subsurface accent, solar autonomy telemetry fill, and secondary interactive highlights
- **Champagne Brass** `#D4AF6A` — Primary luxury accent for active swatch rings, configured price emphasis, camera indicators, and primary CTAs
- **Alabaster Sail** `#F4F6F8` — High-contrast primary typography and icons on pelagic dark-glass surfaces (WCAG AAA)
- **Seafoam Mist** `#9BB6C4` — Secondary labels, technical unit captions, and hairline dividers
- **Teak Warmth** `#A67449` — Warm nautical highlight for deck wood cues and interior finish accents

## Typography
- **Display headings, shipyard wordmark, vessel designation, and dossier title** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Configurator labels, tab navigation, option cards, and body descriptions** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Maritime telemetry readouts, cruising range figures, kW metrics, and itemized prices** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw by 100dvh interactive 3D viewport with floating architectural glass overlays inset 20px on desktop (12px on mobile), 356px wide right configurator dock leaving over 70% unobstructed ocean stage, 12px/16px internal card rhythm, and 44px minimum touch targets on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D marine architecture, custom GLSL ocean and skydome shaders, canvas-synthesized PBR material maps (teak planks, sailcloth weave, solar cells, trampoline mesh, oak flooring), and crisp Lucide icons plus an inline SVG shipyard compass crest. Zero external photographs, zero external HDRI/GLTF files, zero third-party URLs.

## Shapes
- Border radius: Crisp nautical architectural corners: 16px for floating glass panels, 12px for swatch and package cards, 999px pill strips for camera presets and atmosphere toggles. (token: `full`)

## Components
- Full-Viewport Procedural Three.js Ocean & Sailing Catamaran Stage (Fixed full-bleed 100vw by 100dvh canvas positioned behind floating glass HUD chrome. Supports smooth OrbitControls drag rotation, pinch/wheel zoom bounded safely above the waterline (polar angle clamped so the camera never clips underwater), and right-click or two-finger pan reset.)
- Top Architectural Navigation & Camera Preset Bar (Floating translucent dark-glass bar (#071422 at 78% opacity with 12px backdrop blur and 1px rgba(244,246,248,0.12) border) pinned 16px from top edge on desktop. On mobile (< 768px), collapses cleanly to a compact brand + Cutaway + Build Sheet top header while moving the five camera presets into a horizontally scrollable pill strip directly over the bottom edge of the 3D canvas.)
- Bottom-Left Live Maritime Telemetry & Sea-State Strip (Pinned bottom-left on desktop (inset 20px left/bottom) as a sleek two-row dark-glass HUD capsule keeping the central ocean silhouette open. On mobile, folds into a single compact swipe-free 3-metric bar above the bottom configurator drawer.)
- Right Floating Configurator Dock (5 Tabs) (Fixed right-side floating glass card (356px wide, top 84px to bottom 20px, internal scrollable option body with pinned header tabs and pinned configured price footer) on desktop. On mobile (< 768px), renders as a docked bottom configurator sheet with a toggle handle (collapsed bar showing configured total price and 'Customize' button, or expanded 46dvh tabbed panel) so the 3D yacht always stays unobstructed on top.)
- Itemized Yacht Build Sheet Modal & Print-Ready Vessel Dossier (Centered 820px max-width dark-glass architectural sheet on desktop (full-screen scrollable sheet on mobile) with high-contrast itemized table and crisp divider rules. Print stylesheet hides the WebGL viewport and floating HUD, printing a clean two-section single/two-page luxury yacht specification sheet.)

## Do's and Don'ts
- Don't: No real yacht builder names, marine hardware trademarks, regatta brands, or recognizable commercial vessel silhouettes anywhere in code, copy, or geometry.
- Don't: No hardcoded calendar years or dates (such as 2024, 2025, 2026, 2027, or dated delivery months) anywhere in the interface, hull badges, JSON exports, or printed build sheet.
- Don't: No external CDN scripts, external Google Fonts links, external HDRI/EXR environment maps, remote GLTF/GLB models, or third-party image URLs.
- Don't: No PMREMGenerator, RoomEnvironment, HalfFloatType render targets, EffectComposer post-processing pipelines, or MeshPhysicalMaterial transmission shaders that risk black screens or shader stalls in headless Chromium.
- Don't: No backend, API calls, authentication, analytics, or form submissions to external servers.
- Don't: No source maps in production build (build.sourcemap: false) and keep total dist/ size well under 20 MB.
- Don't: No blocky primitive box stacks for the catamaran: hulls, sails, coachroof overhang, and flybridge must use smooth sculpted parametric Three.js curves and custom lofted geometries.
- Don't: No mention of VibeFather or any competitor anywhere in the site except the optional [CREDIT] footer attribution if enabled.
- Don't: Never hide visible sections behind zero-height or clip-path reveal traps; the 3D scene and HUD controls must render immediately on load at both 1440x900 desktop and 390x844 mobile with zero console errors.

## Motion
- Continuous 60fps sunlit ocean Gerstner wave shader with subtle vessel buoyancy heave, pitch, and roll damped smoothly to sea state (settled upright in Cutaway Salon view or under prefers-reduced-motion).
- Aerodynamic cloth breathing and gentle luff ripple across the mainsail and genoa jib, plus smooth furling transitions between Full Canvas, Reefed Cruising, and At Anchor states.
- Smooth cubic-eased camera orbit flight transitions between the five inspection presets while always yielding immediately to user pointer drag or scroll zoom.
- Animated Cutaway Salon vertical canopy lift and opacity crossfade (520ms ease-out) that reveals illuminated salon furniture, galley island, helm console, and hull berth cabins.
- Respect prefers-reduced-motion by disabling continuous ocean rocking and sail flutter while preserving crisp instant material, camera, and cutaway state switches.

## Imagery
100% procedural Three.js 3D marine architecture, custom GLSL ocean and skydome shaders, canvas-synthesized PBR material maps (teak planks, sailcloth weave, solar cells, trampoline mesh, oak flooring), and crisp Lucide icons plus an inline SVG shipyard compass crest. Zero external photographs, zero external HDRI/GLTF files, zero third-party URLs.

## Tone
Architectural maritime luxury: calm, precise, tactile, technical yet sunlit and restrained—zero hype, concrete nautical engineering metrics and pricing.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-sailing-catamaran-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
