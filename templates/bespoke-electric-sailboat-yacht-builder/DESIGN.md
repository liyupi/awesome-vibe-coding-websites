---
name: "Bespoke Electric Sailboat Yacht Builder"
rounded: "full"
colors:
  sea_mist_alabaster: "#EFF4F7"
  optical_frost: "#FFFFFF"
  deep_fjord_navy: "#0C2233"
  maritime_teal: "#0E7C86"
  solar_amber: "#E08E26"
  driftwood_mist: "#D7E2E8"
  slate_harbor: "#425A6B"
typography:
  architectural_naval_display_section_headings: { family: "Outfit", weights: [400, 500, 600, 700] }
  configurator_controls_prose_navigation: { family: "Inter", weights: [400, 500, 600, 700] }
  knots_kwh_telemetry_dimensions_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp nautical blueprint proportions on an 8px baseline: max-width 1360px editorial containers with 20px mobile / 48px desktop horizontal margins, 92px vertical cadence between below-the-fold sections, and slim translucent HUD panels hugging viewport edges so the 3D yacht and animated sea command maximum unobstructed area."
radius: "Sleek marine fairing radii: 18px on floating optical-frost configurator panels and blueprint cards, 12px on finish swatches and spec tiles, 9999px pill controls for camera viewpoints, lighting moods, and primary CTAs."
---

# Bespoke Electric Sailboat Yacht Builder — Design System

## Overview
Build a museum-grade interactive Three.js 3D solar-electric coastal sailing yacht configurator website for [BRAND], a bespoke Nordic clean-marine shipyard in [SHIPYARD_CITY] crafting the [YACHT_MODEL]. The site launches immediately into a full-bleed sunlit coastal ocean scene rendered with a custom GLSL Gerstner wave shader where visitors orbit the procedural yacht, customize hull paint, deck planking, sailcloth, solar-bimini hardtop, and battery bank size, toggle an animated 3D Cabin Cutaway exposing interior wood joinery and bilge lithium cells, inspect the underwater electric pod drive, run a live solar & hydro-regeneration nautical range calculator, and export an offline printable Build Specification Sheet.

- Audience: Coastal sailors, bespoke yacht commissioners, sustainable marine hospitality operators, and clean-propulsion enthusiasts configuring custom zero-emission vessels.
- Tone: Scandinavian maritime engineering — serene, precise, sunlit, seaworthy, grounded in naval data rather than luxury clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sea-Mist Alabaster** `#EFF4F7` — Crisp coastal frosted-daylight page canvas and light editorial sections
- **Optical Frost** `#FFFFFF` — Translucent glassmorphic configurator HUD cards (76% opacity, 18px backdrop blur) and blueprint containers
- **Deep Fjord Navy** `#0C2233` — Primary display headlines, high-contrast propulsion telemetry band, and deep maritime ink
- **Maritime Teal** `#0E7C86` — Primary interactive CTAs, active camera/finish pills, hydro-regeneration telemetry, and waterline highlights
- **Solar Amber** `#E08E26` — Photovoltaic bimini solar output readout, sunset lighting indicator, and clean-energy curve accent
- **Driftwood Mist** `#D7E2E8` — Hairline architectural borders, subtle blueprint gridlines, and elevated card frames
- **Slate Harbor** `#425A6B` — Editorial body copy, naval specifications, and secondary unit labels (WCAG AA compliant)

## Typography
- **Architectural Naval Display & Section Headings** — Outfit (OFL), weights 400/500/600/700. Self-host the font files.
- **Configurator Controls, Prose & Navigation** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Knots, kWh Telemetry, Dimensions & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp nautical blueprint proportions on an 8px baseline: max-width 1360px editorial containers with 20px mobile / 48px desktop horizontal margins, 92px vertical cadence between below-the-fold sections, and slim translucent HUD panels hugging viewport edges so the 3D yacht and animated sea command maximum unobstructed area.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Three.js naval hull lofting, custom GLSL Gerstner ocean shader, CanvasTexture deck planking (teak, bleached ash, graphite cork) and monocrystalline solar cell bimini grid, procedural interior Scandinavian wood saloon, RoomEnvironment coastal reflections, and inline SVG naval line drawings. Zero external photos or CDN URLs.

## Shapes
- Border radius: Sleek marine fairing radii: 18px on floating optical-frost configurator panels and blueprint cards, 12px on finish swatches and spec tiles, 9999px pill controls for camera viewpoints, lighting moods, and primary CTAs. (token: `full`)

## Components
- Coastal Frosted Navigation Bar (Sticky 68px full-width Optical Frost header (#EFF4F7/90 with backdrop-blur-lg and 1px #D7E2E8 bottom border), max-width 1360px inner bar.)
- Full-Bleed Interactive 3D Electric Yacht Configurator Hero (Desktop: full-bleed viewport stage (min-height 790px, calc(100vh - 68px)) with the 3D yacht centered cleanly in open sea space, compact title plaque top-left, camera/sky bar top-right, and slim 310px translucent frosted configurator panel docked on the right (with collapse button). Mobile (390x844): stacked clean editorial header, a 400px full-width interactive touch-orbit 3D ocean canvas + compact camera pill strip, and a clean 3-tab configurator card ('Exterior', 'Rig & Solar', 'Battery & Spec') underneath with zero overlapping HUD clutter.)
- Live Solar & Hydro-Regeneration Propulsion Range Calculator (Full-bleed Deep Fjord Navy (#0C2233) band with 12-column desktop split (5 cols tactile sliders & toggles, 7 cols KPI grid + live SVG propulsion curve); clean vertical stack on 390px mobile.)
- Naval Architecture & Interior Craft Blueprints (Max-width 1360px centered container with 6-column KPI ribbon (2x3 on mobile) above an Optical Frost (#FFFFFF) framed blueprint stage with hairline nautical grid background and callout detail panel.)
- Shipyard Commission Process, FAQ & Downloadable Build Sheet (4-column hairline process strip above a 12-column split (7 cols FAQ, 5 cols sea-trial dossier card); centered max-w-2xl frosted Build Sheet modal; clean vertical stack on 390px mobile.)
- Nordic Shipyard Footer (Compact 3-column desktop grid over #0C2233 with crisp 1px slate-navy top hairline; stacked mobile layout.)

## Do's and Don'ts
- Don't: No real yacht shipyards, boat manufacturers, marine motor brands, or sailmakers, and never mention competitor platforms anywhere in code or copy.
- Don't: No external HDRIs, stock ocean photos, external 3D .glb downloads, or CDN font/script tags — everything runs 100% locally from dist/.
- Don't: Never pass failIfMajorPerformanceCaveat: true to THREE.WebGLRenderer, and never block the initial 3D sailing yacht hero behind a loading spinner or click-to-enter curtain.
- Don't: No backend calls, external APIs, analytics, or network form submissions; set base: './' and build.sourcemap: false in vite.config.ts.
- Don't: Never use href='./' or bare directory links — use #section anchors throughout.
- Don't: Never display calendar years or copyright dates anywhere in the UI or footer.
- Don't: Never auto-play Web Audio before a user gesture — initialize AudioContext only inside an explicit user click handler with a clear mute/unmute toggle.
- Don't: Never hide sections with opacity: 0 or clip-path: inset(0 0 100% 0) waiting for IntersectionObserver, and prevent any horizontal overflow or overlapping HUD drawers on 390x844 mobile.

## Motion
- Continuous 60fps GLSL Gerstner ocean wave displacement and Fresnel shimmer synchronized with gentle realistic buoyant hull pitch and roll (0.28 Hz heave + 0.19 Hz roll).
- Smooth 650ms cubic-out camera transitions gliding across Exterior Orbit, Helm & Cockpit, Cabin Cutaway, and Underwater Keel & Pod angles with full interactive pointer/touch OrbitControls.
- Animated 3D Cabin Cutaway reveal (550ms ease-out): curved coachroof and foredeck hatch lift +1.9m upward and fade softly to translucent ghost wireframe, exposing interior ash joinery, dining saloon, V-berth, glowing bilge LiFePO4 battery modules, and electric pod drive.
- Smooth sail-trim toggle (Full Sail billowing curve vs Furled at Anchor), solar hardtop bimini reveal, and 450ms lighting transition across Nordic Noon, Golden Sunset, and Harbor Dusk (igniting warm LED cockpit & red/green nav lights).
- Respect prefers-reduced-motion: pause continuous ocean wave drift and hull rocking to a serene still-water reflection pose while preserving instant camera presets, cabin cutaway toggle, and material customization.

## Imagery
100% original procedural Three.js naval hull lofting, custom GLSL Gerstner ocean shader, CanvasTexture deck planking (teak, bleached ash, graphite cork) and monocrystalline solar cell bimini grid, procedural interior Scandinavian wood saloon, RoomEnvironment coastal reflections, and inline SVG naval line drawings. Zero external photos or CDN URLs.

## Tone
Scandinavian maritime engineering — serene, precise, sunlit, seaworthy, grounded in naval data rather than luxury clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-electric-sailboat-yacht-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
