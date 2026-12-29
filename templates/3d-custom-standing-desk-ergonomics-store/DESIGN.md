---
name: "3D Custom Standing Desk Ergonomics Store"
rounded: "full"
colors:
  warm_architectural_paper: "#F5F1E9"
  studio_linen_surface: "#FDFBF7"
  machined_graphite_steel: "#1B1E23"
  kiln_terracotta_signal: "#C4552D"
  oiled_studio_oak: "#C89D6C"
  forest_linoleum_moss: "#2F4A40"
  drafting_hairline_rule: "#DDD5C7"
  warm_muted_stone: "#6B655D"
typography:
  storefront_section_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_copy_controls_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  height_readouts_dimensions_specs_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Spacious architectural layout with max-w-[1380px] centered container, 24px–32px desktop gutters, crisp 1px drafting borders (#DDD5C7), generous vertical section breathing room (72px–96px desktop, 48px mobile), and a clean 62%/38% split hero configurator on desktop that stacks cleanly (interactive 3D desk viewport on top at ~360px height, controls below) on 390x844 mobile with zero horizontal overflow."
radius: "14px 3D studio stage frame and primary architectural cards, 10px swatch selectors and add-on toggles, 9999px preset height pills and bag count badges."
---

# 3D Custom Standing Desk Ergonomics Store — Design System

## Overview
A high-conversion warm-paper industrial minimal e-commerce storefront featuring a real-time Three.js 3D motorized standing desk configurator where shoppers slide desk height live from 68 cm sitting to 122 cm standing watching 3-stage telescopic legs extend smoothly, customize solid oak, walnut, and architectural linoleum tabletops, desktop widths, frame finishes, cable tray, monitor arm, under-desk drawer, and standing mat in 3D, calculate personalized ergonomic posture heights, and complete orders via an instant slide-over checkout drawer.

- Audience: Architectural furniture DTC founders, workspace hardware brands, interior studio designers, and product makers selling configurable physical goods online.
- Tone: Warm architectural paper editorial minimalism fused with tactile Japanese-Nordic industrial engineering: calm parchment surfaces, machined graphite ink, precision millimeter telemetry, and restrained kiln-terracotta accents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Architectural Paper** `#F5F1E9` — Primary warm paper storefront background with subtle architectural hairline grid cues
- **Studio Linen Surface** `#FDFBF7` — Elevated configurator panels, posture calculator cards, spec blocks, and slide-over checkout drawer
- **Machined Graphite Steel** `#1B1E23` — Primary display typography, dark industrial steel frame finish, high-contrast buttons, and schematic strokes
- **Kiln Terracotta Signal** `#C4552D` — Memorable industrial signal accent for active height elevation indicator, posture highlights, and selected state accents
- **Oiled Studio Oak** `#C89D6C` — Warm natural white oak timber surface tone and material swatch accent
- **Forest Linoleum Moss** `#2F4A40` — Architectural matte linoleum tabletop finish and verified acoustic/ergonomic metric accent
- **Drafting Hairline Rule** `#DDD5C7` — Crisp 1px architectural borders, dimension rules, and specification table dividers
- **Warm Muted Stone** `#6B655D` — Secondary engineering metadata, unit labels, and subtle caption ink

## Typography
- **Storefront & Section Display Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Editorial Copy, Controls & Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Height Readouts, Dimensions, Specs & Prices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Spacious architectural layout with max-w-[1380px] centered container, 24px–32px desktop gutters, crisp 1px drafting borders (#DDD5C7), generous vertical section breathing room (72px–96px desktop, 48px mobile), and a clean 62%/38% split hero configurator on desktop that stacks cleanly (interactive 3D desk viewport on top at ~360px height, controls below) on 390x844 mobile with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js WebGL PBR studio rendering + procedural HTML5 Canvas macro material textures + crisp architectural SVG engineering schematics and posture elevation diagrams. Zero external photographs, zero stock hotlinks, zero external HDRI/GLTF files, and zero branded computer/monitor/chair silhouettes.

## Shapes
- Border radius: 14px 3D studio stage frame and primary architectural cards, 10px swatch selectors and add-on toggles, 9999px preset height pills and bag count badges. (token: `full`)

## Components
- Sticky Minimal Architectural Header (Sticky `top-0 z-40 h-16` full-width bar inside `max-w-[1380px]` container with `px-4 sm:px-6` safe margins.)
- Interactive Three.js 3D Motorized Desk Hero Configurator (Two-column responsive grid (`grid-cols-1 lg:grid-cols-12 gap-6`) inside `max-w-[1380px] mx-auto px-4 sm:px-6 pt-5 pb-12`. Left 3D stage spans `lg:col-span-7` (`h-[380px] sm:h-[520px] lg:h-[640px]`); right configurator spans `lg:col-span-5`.)
- Interactive Ergonomic Posture Calculator (`#posture`) (Bordered `#FDFBF7` studio module (`rounded-[14px] border border-[#DDD5C7] p-6 sm:p-10`) split `grid-cols-1 lg:grid-cols-12 gap-8` inside `max-w-[1380px]`.)
- Industrial Engineering & Telemetry Breakdown (`#engineering`) (Top 4-up metric grid (`grid-cols-2 lg:grid-cols-4 gap-4`) above a `grid-cols-1 lg:grid-cols-12` blueprint schematic module with crisp `#DDD5C7` rules.)
- Procedural Surface & Material Craft Gallery (`#materials`) (4-column card grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5`) with uniform card heights and clean 1px `#DDD5C7` borders.)
- Studio Reviews & Architectural FAQ (`#faq`) (3-column review cards (`grid-cols-1 md:grid-cols-3 gap-5`) above a centered max-w-3xl single-column accordion with hairline dividers.)

## Do's and Don'ts
- Don't: Do not include any backend, server routes, real payment gateways, external APIs, CDN fonts, CDN scripts, or external image/GLTF/HDRI files.
- Don't: Do not mention, imitate, or display any real standing desk, ergonomic chair, or computer/monitor brand names or recognizable commercial hardware silhouettes.
- Don't: Do not display any calendar dates, years, copyright years, or dated shipping/review timestamps anywhere on the storefront.
- Don't: Do not hide page sections with opacity: 0 or clip-path waiting for IntersectionObserver; ensure every section is immediately visible on load and scroll.
- Don't: Do not allow horizontal overflow, cramped buttons, or clipped 3D canvas controls on 390x844 mobile or 1440x900 desktop; ensure vertical page scrolling works effortlessly past the 3D hero on touch/mobile screens.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not auto-play Web Audio before a user gesture; keep sound muted by default with a clear toggle in the header.

## Motion
- Real-time 60fps Three.js telescopic column actuation: sliding the height control or clicking Sit (72 cm), Perch (92 cm), or Stand (112 cm) smoothly drives all 3 nested rectangular steel leg stages with realistic velocity damping so upper, mid, and lower columns extend proportionally from 68 cm to 122 cm while the tabletop, recessed handset readout, cable tray, and monitor arm rise cleanly in unison.
- Smooth camera-view transitions (520ms cubic easing) between 4 curated inspection angles: 3/4 Studio, Front Elevation, Under-Desk Tray, and Top Grain Detail, seamlessly handing control back to damped OrbitControls on pointer drag.
- Tactile material & accessory transitions: toggling tabletop finishes, widths, frame coats, or modular 3D accessories smoothly updates geometry scale and PBR material maps with crisp 180ms UI pill feedback and zero canvas flicker.
- Posture Lab live SVG silhouette interpolation: dragging the user height slider smoothly adjusts the seated and standing anthropometric figure geometry, elbow 90-degree angle guide lines, and eye-level sightlines in real time.
- Respect prefers-reduced-motion by disabling idle camera breathing and snapping elevation/camera transitions cleanly while keeping full 3D interactivity.

## Imagery
100% procedural Three.js WebGL PBR studio rendering + procedural HTML5 Canvas macro material textures + crisp architectural SVG engineering schematics and posture elevation diagrams. Zero external photographs, zero stock hotlinks, zero external HDRI/GLTF files, and zero branded computer/monitor/chair silhouettes.

## Tone
Warm architectural paper editorial minimalism fused with tactile Japanese-Nordic industrial engineering: calm parchment surfaces, machined graphite ink, precision millimeter telemetry, and restrained kiln-terracotta accents.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-standing-desk-ergonomics-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
