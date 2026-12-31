---
name: "3D Bespoke Carbon Road Bike Builder"
rounded: "full"
colors:
  void_obsidian: "#07080B"
  brushed_carbon_slate: "#111319"
  machined_titanium: "#232734"
  alpine_crimson: "#D9382E"
  champagne_titanium: "#C8A878"
  chameleon_pearl_mist: "#7BA8B8"
  ceramic_ivory: "#F4F2ED"
  graphite_ash: "#9CA3B2"
typography:
  display_headings_studio_wordmark_and_hero_weight_figure: { family: "Syne", weights: [600, 700, 800] }
  ui_controls_component_descriptions_and_configuration_tabs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_engineering_metrics_gram_weights_cda_prices_and_geometry_mm_values: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh studio viewport on desktop with a 410px fixed right engineering dock (20px internal padding, 12px card rhythm, 1px titanium dividers) and generous floating pill insets (20px from canvas edges). On mobile (<1024px), clean stacked layout with 50dvh top 3D stage and smoothly scrollable bottom configuration sheet with 16px side margins and >=44px touch targets."
radius: "Precision chamfered industrial feel: 4px on spec badges and inputs, 10px on component cards and telemetry charts, 999px pill capsules on floating camera presets and audio controls."
---

# 3D Bespoke Carbon Road Bike Builder — Design System

## Overview
A museum-grade Three.js 3D custom carbon aero road bicycle configurator and rider geometry fitting studio for [BRAND]. Visitors inspect a fully procedural 3D aero road bike on an obsidian studio turntable, customize frame finishes, raw carbon weaves, wheelset depths, drivetrains, cockpits, and saddles, view an animated exploded component assembly, analyze live gram weight and wind-tunnel aero watt-savings curves, compute personalized frame fit geometry, audition synthesized Web Audio freehub ratchet acoustics, and export a 2x studio PNG or printable architectural build sheet.

- Audience: Discerning road cyclists, custom framebuilder clients, industrial design studios, and luxury cycling ateliers evaluating bespoke high-performance builds.
- Tone: Architectural, precision-engineered, understated luxury — tactile Italian atelier craft meets wind-tunnel telemetry with zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#07080B` — Primary 3D studio stage void and outer application canvas
- **Brushed Carbon Slate** `#111319` — Configurator rail surface, telemetry cards, and floating camera dock
- **Machined Titanium** `#232734` — Hairline 1px borders, inactive chip outlines, and subtle grid rules
- **Alpine Crimson** `#D9382E` — Primary race-atelier accent for CTA buttons, aero gain curve, brake caliper highlights, and active state indicators
- **Champagne Titanium** `#C8A878` — Secondary luxury metallic accent for UCI weight markers, active tab rules, studio telemetry callouts, and frame fit targets
- **Chameleon Pearl Mist** `#7BA8B8` — Rim-light studio reflection accent and baseline wind-tunnel comparison curve
- **Ceramic Ivory** `#F4F2ED` — Primary display typography, hero weight/price numbers, and active labels (high contrast)
- **Graphite Ash** `#9CA3B2` — Secondary technical labels, axis ticks, and component descriptors (WCAG AA compliant)

## Typography
- **Display headings, studio wordmark, and hero weight figure** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **UI controls, component descriptions, and configuration tabs** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular engineering metrics, gram weights, CdA, prices, and geometry mm values** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh studio viewport on desktop with a 410px fixed right engineering dock (20px internal padding, 12px card rhythm, 1px titanium dividers) and generous floating pill insets (20px from canvas edges). On mobile (<1024px), clean stacked layout with 50dvh top 3D stage and smoothly scrollable bottom configuration sheet with 16px side margins and >=44px touch targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D mechanical geometry, high-resolution procedural CanvasTexture PBR maps (unidirectional and 1K woven carbon fiber, pearl iridescent clearcoat micro-flake, brushed titanium, perforated handlebar tape, machined stainless rotor texture, radial studio floor vignette), crisp parametric 2D SVG geometry blueprints and wind-tunnel charts, and Lucide vector UI icons. Zero external images or remote textures.

## Shapes
- Border radius: Precision chamfered industrial feel: 4px on spec badges and inputs, 10px on component cards and telemetry charts, 999px pill capsules on floating camera presets and audio controls. (token: `full`)

## Components
- Full-Viewport 3D Procedural Carbon Bicycle Stage & Floating Studio HUD (Desktop (>=1024px): Full-viewport 100dvh flex-row shell with the 3D stage taking flex-1 (minimum 62% width, height 100dvh) and the engineering configurator rail pinned on the right (410px width, 100dvh, independent internal scroll). Mobile (<1024px): Vertical stack with 48dvh interactive 3D stage on top (compact brand/mass bar at top-left, Audio/Spin/Export icon pills at top-right, horizontal scrollable camera pills along bottom edge of canvas) and the configurator drawer filling the lower 52dvh with zero horizontal overflow.)
- Finish & Frame Architecture Panel (Tab 1: Finish) (Clean 2-column swatch grid for frame finishes (showing swatch preview, finish name, weight delta in grams, and price delta), horizontal pill toggles for accent tone and tire sidewall, and a 5-column precision frame-size selector strip.)
- Component & Drivetrain Configurator Panel (Tab 2: Spec) (Grouped vertical stack of compact engineering option cards inside the scrollable configurator rail; each card displays option name, key spec spec-line, gram weight badge, watt-savings tag, and USD price in tabular JetBrains Mono.)
- Engineering Weight Breakdown & Wind-Tunnel Aero Telemetry Panel (Tab 3: Aero) (Two clean stacked engineering cards inside the configurator rail: top Mass Breakdown card with segmented horizontal progress bar and 2-column gram grid; bottom Wind-Tunnel SVG chart card (responsive viewBox) with speed selector pills and 3-column tabular KPI strip.)
- Rider Geometry & Bike Fit Calculator Panel (Tab 4: Fit) (Compact slider control group with monospace value readouts, 3-segment posture selector, highlighted recommendation banner with apply button, 2x3 geometry metric grid, and a clean 16:10 architectural SVG blueprint frame.)
- Export Studio Plate Modal & Printable Architectural Build Sheet (Centered dark obsidian modal (max-width 640px, 1px titanium border) displaying a live preview of the configured build metadata, itemized BOM summary, and 3 crisp export action cards with icons and instant feedback states.)

## Do's and Don'ts
- Don't: NEVER mention or display any real-world bicycle, wheelset, groupset, saddle, tire, or cycling computer brand names, trademarks, or decals anywhere in code, 3D textures, or copy.
- Don't: NEVER display hardcoded calendar years (such as 2025, 2026, or 2027), copyright years, or calendar dates anywhere in the UI, spec sheets, footer, or exported PNG plates.
- Don't: NEVER use Three.js PMREMGenerator with HalfFloatType / RoomEnvironment float render targets or load external .hdr / .exr / .glb / texture files from remote CDNs — always build the studio lighting rig with standard Three.js lights plus procedural CanvasTextures so headless Chromium and every GPU render crisply without black screens.
- Don't: NEVER load Google Fonts, CDN scripts, analytics, or external images; every font, icon, texture, and audio sound must be bundled locally or synthesized in code.
- Don't: NEVER use primitive unshaped cylinders or boxy placeholders for the bicycle — sculpt an authentic aero carbon frame profile, realistic multi-spoke deep-section wheels, vented disc rotors, toothed chainrings/cassette, curved drop bars, and contoured saddle.
- Don't: NEVER autoplay Web Audio on page load; initialize AudioContext strictly on user gesture and provide an always-visible Audio mute/unmute toggle.
- Don't: NEVER include source maps in dist/ (set build.sourcemap: false) or exceed 20 MB total dist/ size; use Vite base: './'.
- Don't: NEVER leave horizontal overflow, overlapping HUD labels, or sub-44px touch targets at 1440x900 desktop or 390x844 mobile viewports.
- Don't: NEVER hide sections behind opacity: 0 or clip-path IntersectionObserver traps; everything must render visible and interactive immediately on load.
- Don't: NEVER mention VibeFather or any third-party template site inside the built app except the optional [CREDIT] footer link.

## Motion
- Smooth cubic-eased camera flight (0.85s) interpolating both camera position and OrbitControls target whenever switching between Hero 3/4, Drive Side, Cockpit, Drivetrain, and Exploded presets
- Continuous animated exploded-view interpolation smoothly offsetting wheels, disc rotors, cockpit, seatpost/saddle, crankset, and cassette along true mechanical assembly axes with live projected HTML callout pins
- Real-time rear wheel spin physics with realistic exponential angular deceleration, chainring/cassette synchronization, and coupled Web Audio 54T freehub ratchet click cadence
- Smooth tabular numeric transitions on total gram weight, watt savings, and itemized build price when hardware options swap
- Full prefers-reduced-motion support disabling idle camera drift and shortening camera/explode transitions to crisp instant snaps

## Imagery
100% procedural Three.js 3D mechanical geometry, high-resolution procedural CanvasTexture PBR maps (unidirectional and 1K woven carbon fiber, pearl iridescent clearcoat micro-flake, brushed titanium, perforated handlebar tape, machined stainless rotor texture, radial studio floor vignette), crisp parametric 2D SVG geometry blueprints and wind-tunnel charts, and Lucide vector UI icons. Zero external images or remote textures.

## Tone
Architectural, precision-engineered, understated luxury — tactile Italian atelier craft meets wind-tunnel telemetry with zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-carbon-road-bike-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
