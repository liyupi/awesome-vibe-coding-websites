---
name: "3D Custom Coffee Bar Counter Planner"
rounded: "full"
colors:
  warm_architectural_paper: "#F4EFE6"
  travertine_limestone_card: "#EBE3D5"
  cast_iron_graphite: "#1E1D1B"
  roasted_umber_slate: "#5C574F"
  burnished_copper_accent: "#B86B35"
  botanical_espresso_sage: "#3A5A40"
  industrial_millwork_dark: "#262320"
  drafting_hairline_rule: "#D6CCC0"
typography:
  editorial_headings_brand_serif: { family: "Fraunces", weights: [500, 600, 700] }
  configurator_controls_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dimensions_kelvin_pricing_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Spacious architectural layout with 1440px max container width, 64px top header bar, split 66%/34% interactive 3D studio hero on desktop (>= 1024px) stacking cleanly to a full-width 380px 3D viewport above tabbed controls on 390x844 mobile, followed by generously padded editorial bands (64px–88px vertical rhythm) with crisp 1px drafting dividers."
radius: "4px crisp industrial drafting cards and spec tables, 8px configurator panels and swatch buttons, 9999px camera angle pills and status badges."
---

# 3D Custom Coffee Bar Counter Planner — Design System

## Overview
An interactive Three.js 3D specialty coffee shop counter and commercial espresso bar layout configurator for a fictional bespoke hospitality millwork studio ([BRAND]). Visitors orbit a sunlit architectural 3D bar, customize counter footprint, stone/wood/steel materials via procedural PBR textures, dual-group espresso machine finish, grinder/knockbox and curved pastry vitrine placement, and overhead pendant lighting warmth while inspecting a live synchronized 2D blueprint, barista workflow ergonomics, and an itemized commercial quote builder.

- Audience: Specialty coffee founders, hospitality interior architects, commercial millwork fabricators, and cafe equipment consultants planning build-outs.
- Tone: Warm architectural studio editorial meets tactile industrial precision: sunlit travertine paper, cast-iron graphite typography, burnished copper drafting accents, and calm mechanical craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Architectural Paper** `#F4EFE6` — Primary editorial page canvas and sunlit studio viewport surround
- **Travertine Limestone Card** `#EBE3D5` — Secondary specification cards, material dossier tiles, and KPI panels
- **Cast-Iron Graphite** `#1E1D1B` — Editorial serif display headings, primary UI ink, and active segmented pills
- **Roasted Umber Slate** `#5C574F` — Technical annotations, body copy, blueprint measurement labels, and secondary metadata
- **Burnished Copper Accent** `#B86B35` — Primary quote CTA button, active swatch rings, and 3D barista workflow path indicators
- **Botanical Espresso Sage** `#3A5A40` — Ergonomic clearance pass badges, utility readiness tags, and live throughput confirmation
- **Industrial Millwork Dark** `#262320` — Quote summary bar, evening ambiance contrast chrome, and dark editorial footer
- **Drafting Hairline Rule** `#D6CCC0` — Crisp 1px architectural grid lines, table rules, and subtle control borders

## Typography
- **Editorial Headings & Brand Serif** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Configurator Controls & Body Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Dimensions, Kelvin & Pricing Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Spacious architectural layout with 1440px max container width, 64px top header bar, split 66%/34% interactive 3D studio hero on desktop (>= 1024px) stacking cleanly to a full-width 380px 3D viewport above tabbed controls on 390x844 mobile, followed by generously padded editorial bands (64px–88px vertical rhythm) with crisp 1px drafting dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time procedural Three.js WebGL architecture and Canvas 2D PBR textures: chamfered commercial espresso machine with dual portafilters, steam wands, pressure dials, ceramic cup stack, precision hopper grinder, recessed knockbox, curved glass refrigerated pastry vitrine with artisan pastries, machined overhead pendant lights, live animated 3D dimension callouts, and synchronized 2D SVG architectural floor plan. Zero external images or GLB files.

## Shapes
- Border radius: 4px crisp industrial drafting cards and spec tables, 8px configurator panels and swatch buttons, 9999px camera angle pills and status badges. (token: `full`)

## Components
- Top Architectural Studio Header (Full-width flex bar (`h-16 px-4 lg:px-8 flex items-center justify-between border-b border-[#D6CCC0]`); on 390px mobile shows compact [BRAND] logo, live estimate badge, and clean hamburger menu toggle so zero elements wrap or overflow.)
- Interactive 3D Coffee Bar Studio & Configurator Split (Two-column architectural split (`grid-cols-1 lg:grid-cols-12 border-b border-[#D6CCC0]`): 8 columns for interactive Three.js canvas (`relative min-h-[380px] sm:min-h-[480px] lg:h-[calc(100vh-64px)] lg:max-h-[780px]`), 4 columns for scrollable warm-paper configurator (`bg-[#F4EFE6] border-t lg:border-t-0 lg:border-l border-[#D6CCC0]`).)
- Synchronized 2D Barista Workflow & Footprint Blueprint (Contained editorial grid (`max-w-[1440px] mx-auto px-4 lg:px-8 py-16 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start`) with crisp 1px `#D6CCC0` blueprint frames.)
- Architectural Material Craft & Finish Dossier (4-column responsive drafting grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5`) over subtle `#EBE3D5/55` warm-paper elevation cards with `#D6CCC0` hairline borders.)
- Commercial Specification & Itemized Quote Builder (Two-column split (`grid-cols-1 lg:grid-cols-12 gap-8`) inside `max-w-[1440px] mx-auto px-4 lg:px-8 py-16` with clean tabular monospace pricing alignment.)
- Architectural Studio Footer (Structured 3-column responsive footer (`py-12 px-4 lg:px-8 border-t border-[#332F2B]`) collapsing cleanly to a single vertical stack on 390px mobile.)

## Do's and Don'ts
- Don't: Do not include any backend, server endpoints, external API calls, CDN fonts, CDN scripts, or external HDRI/GLB/image URLs.
- Don't: Do not mention, brand, or copy silhouettes of any real commercial espresso machine makers, grinder manufacturers, coffee chains, or trademarked furniture studios.
- Don't: Do not display any calendar dates, copyright years, or dated project timelines anywhere on the frontend UI.
- Don't: Do not leave the 3D canvas blank, unlit, or overflowing horizontally on 390x844 mobile or 1440x900 desktop; ensure WebGL renderer resizes cleanly via ResizeObserver and disposes geometries/materials properly on unmount.
- Don't: Do not forget graceful WebGL fallback UI if a context is unavailable, while keeping primary Three.js scene rich, brightly lit, and immediately framed at the 3/4 Hero angle on initial load.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative static paths (`base: './'`).
- Don't: Do not use hardcoded placeholder prices that ignore configurator selections; every toggle in Counter, Equipment, and Lighting must immediately update both the 3D bar, the 2D floor plan SVG, workflow metrics, and the itemized quote total.

## Motion
- Smooth damped Three.js OrbitControls with polar angle clamping (12°–82°) so the camera never clips under the terrazzo plinth.
- 650ms cubic ease-out camera preset glides when switching between 3/4 Hero, Barista Side, Top Blueprint, and Espresso Detail angles.
- Smooth spring interpolation (320ms) when shifting grinder stations, toggling the curved pastry vitrine side, or adjusting counter run lengths in 3D space.
- Subtle continuous procedural espresso steam wisps rising softly from the dual-group machine plus real-time spotlight intensity and color-temperature transitions (2400K / 2700K / 3200K and Evening Glow toggle), all cleanly paused/simplified under prefers-reduced-motion.

## Imagery
100% real-time procedural Three.js WebGL architecture and Canvas 2D PBR textures: chamfered commercial espresso machine with dual portafilters, steam wands, pressure dials, ceramic cup stack, precision hopper grinder, recessed knockbox, curved glass refrigerated pastry vitrine with artisan pastries, machined overhead pendant lights, live animated 3D dimension callouts, and synchronized 2D SVG architectural floor plan. Zero external images or GLB files.

## Tone
Warm architectural studio editorial meets tactile industrial precision: sunlit travertine paper, cast-iron graphite typography, burnished copper drafting accents, and calm mechanical craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-coffee-bar-counter-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
