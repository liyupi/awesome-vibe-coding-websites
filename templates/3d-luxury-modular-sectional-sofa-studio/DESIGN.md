---
name: "3D Luxury Modular Sectional Sofa Studio"
rounded: "full"
colors:
  warm_alabaster_paper: "#F6F2EA"
  limestone_travertine: "#E8E0D2"
  espresso_charcoal: "#211E1B"
  warm_stone_ink: "#6B6258"
  sienna_terracotta: "#B65436"
  antique_brushed_brass: "#B5935B"
  sage_mineral: "#7D8B74"
  cognac_saddle: "#8C4A27"
typography:
  display_headings_and_studio_wordmark: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  interface_controls_body_copy_and_specification_ledger: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  live_spatial_dimensions_skus_solar_angles_and_pricing_figures: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100vh desktop studio canvas with 16px outer viewport margin for floating frosted-paper panels; 56px minimal top architectural header, 296px collapsible left configurator dock with 16px internal card padding and 10px control rhythm, leaving over 75% of the viewport completely clear for the 3D sunlit living room. Below 768px, the dock collapses into a thumb-friendly bottom sheet drawer with 44px minimum touch targets so the 3D canvas occupies the upper 62% of the screen cleanly."
radius: "Refined architectural geometry: 14px for floating frosted studio docks and modals, 10px for module tiles and swatch cards, 999px pill radius for layout preset switches, camera buttons, and telemetry badges, and crisp 4px corners inside the printable architectural specification ledger."
---

# 3D Luxury Modular Sectional Sofa Studio — Design System

## Overview
A museum-grade Three.js 3D architectural living room configurator for [BRAND], an artisanal modular sofa studio based in [CITY]. Visitors assemble and customize the [COLLECTION_NAME] directly in a sunlit travertine gallery space using magnetic grid snapping, procedural PBR textiles, live architectural floor-plane laser rulers, adjustable solar daylight angles, and one-click JSON and print-ready PDF specification quotes.

- Audience: Interior architects, residential spatial planners, and discerning homeowners specifying bespoke modular seating for contemporary living spaces.
- Tone: Architectural, serene, tactile, editorial Milanese luxury — restrained typography, warm limestone and terracotta materiality, millimeter spatial precision, zero sales clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Paper** `#F6F2EA` — Primary sunlit studio canvas, floating drawer surfaces, and print quote backdrop
- **Limestone Travertine** `#E8E0D2` — Architectural floor plane, secondary control wells, subtle hairlines, and muted panel fills
- **Espresso Charcoal** `#211E1B` — Primary editorial headings, active pill states, crisp dimension typography, and high-contrast icons
- **Warm Stone Ink** `#6B6258` — Secondary labels, technical textile specs, metric captions, and subtle metadata
- **Sienna Terracotta** `#B65436` — Primary architectural accent for laser dimension rulers, active snap guides, selected module indicators, and primary quote CTA
- **Antique Brushed Brass** `#B5935B` — Secondary metallic accent for 3D snap anchor rings, furniture plinth feet, solar angle indicator, and subtle luxury trims
- **Sage Mineral** `#7D8B74` — Third botanical accent used in Belgian linen upholstery swatch, walkway clearance status badge, and room fit confirmation
- **Cognac Saddle** `#8C4A27` — Rich saddle-leather upholstery tone and warm walnut plinth contrast

## Typography
- **Display headings and studio wordmark** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Interface controls, body copy, and specification ledger** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Live spatial dimensions, SKUs, solar angles, and pricing figures** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh desktop studio canvas with 16px outer viewport margin for floating frosted-paper panels; 56px minimal top architectural header, 296px collapsible left configurator dock with 16px internal card padding and 10px control rhythm, leaving over 75% of the viewport completely clear for the 3D sunlit living room. Below 768px, the dock collapses into a thumb-friendly bottom sheet drawer with 44px minimum touch targets so the 3D canvas occupies the upper 62% of the screen cleanly.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js architectural 3D scene and seamless 512x512 HTML5 Canvas-synthesized PBR material maps (zero external photographs, zero external HDRIs, zero stock images). The hero viewport opens directly on the fully lit Milanese architectural living room with the Brera L-Shape sectional rendered in Ivory Boucle resting on a honed travertine woven rug, warm sunlit window slat shadows sweeping diagonally across the limestone floor, a recessed arched Venetian-plaster niche holding sculptural terracotta ceramics, and crisp architectural laser rulers tracing the live 350 x 265 cm footprint.

## Shapes
- Border radius: Refined architectural geometry: 14px for floating frosted studio docks and modals, 10px for module tiles and swatch cards, 999px pill radius for layout preset switches, camera buttons, and telemetry badges, and crisp 4px corners inside the printable architectural specification ledger. (token: `full`)

## Components
- Top Architectural Studio Bar (Fixed floating top bar inset 14px from viewport edges on desktop (height 52px, max-width 100%, frosted warm alabaster rgba(246, 242, 234, 0.86) with backdrop-blur-md and 1px #DDD4C5 border). On mobile (< 768px), collapses layout presets into a scrollable pill strip directly below a compact 48px brand-and-quote top bar with zero horizontal page overflow.)
- Full-Bleed Three.js Architectural Living Room & Modular Sofa Stage (Full-viewport WebGL canvas (position fixed/absolute inset-0, width 100%, height 100%, touch-action none) with damped OrbitControls (azimuthal freedom, polar angle clamped 12° to 84° above floor, distance 3.2 m to 11.5 m) and graceful WebGL fallback card if a browser disables WebGL.)
- Left Floating Collapsible Studio Configurator Dock (Floating left card (width 296px, top 80px, left 16px, max-height calc(100vh - 128px), overflow-y auto) in translucent warm alabaster rgba(246, 242, 234, 0.90) with soft layered elevation shadow and hairline #DDD4C5 border. On mobile (< 768px), docks neatly as a collapsible bottom drawer with drag/tap header bar ('Customize Modules & Materials').)
- Bottom Floating Spatial Telemetry & Contextual Selection Bar (Fixed bottom-center pill (bottom 16px, height 40px, horizontal flex with 1px vertical hairline dividers) with auto-compact two-metric summary on 390px mobile. Contextual selection pill floats 8px above it only when a module is selected.)
- Itemized Architectural Specification Sheet & Quote Export Modal (PDF & JSON) (Centered 840px architectural modal sheet over a soft warm-charcoal backdrop scrim (rgba(33, 30, 27, 0.42)), max-height 88vh with internal scroll; responsive single-column stack on mobile. Under @media print, expands cleanly to full A4/Letter page width with crisp monochrome-plus-terracotta ink styling and hides all interactive HUD elements.)

## Do's and Don'ts
- Don't: Do not include any calendar years, dates, timestamps, or seasonal release numbers (such as 2024, 2025, 2026, 2027, or copyright years) anywhere in the UI, canvas overlays, JSON exports, or printable PDF quote sheet.
- Don't: Do not mention any real furniture brands, real designer names, copyrighted furniture model names, or competitor websites anywhere in code, copy, variable defaults, or comments.
- Don't: Do not use THREE.HalfFloatType, PMREMGenerator, RoomEnvironment, RGBELoader, or external HDRI/GLTF/texture URLs — build a deterministic multi-light Three.js studio rig (DirectionalLight with PCFSoftShadowMap + HemisphereLight + Fill DirectionalLight + Niche PointLight + soft contact shadow planes) so headless Chromium and every GPU renders bright, sunlit, artifact-free frames.
- Don't: Do not build boxy primitive rectangles for sofa cushions — generate sculpted rounded-bevel pillowed cushion meshes with organic crown displacement, TubeGeometry French-seam piping, accent lumbar pillows, and recessed smoked-oak plinths.
- Don't: Do not load any external fonts, scripts, CDN assets, or third-party APIs; bundle everything locally via Vite with base: './' and build.sourcemap: false.
- Don't: Do not overcrowd the 3D viewport with opaque full-height sidebars or marketing copy walls — keep floating controls slim, collapsible, and warm-paper translucent so the 3D architectural living room occupies at least 75% of the desktop screen.
- Don't: Do not hide elements with clip-path inset or opacity: 0 waiting for IntersectionObserver triggers; render the complete studio immediately visible on initial load with zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Do not allow Web Audio playback before a user interaction gesture, and keep any synthesized click feedback soft and toggleable.
- Don't: Do not mention VibeFather anywhere in the site copy or exports except the optional [CREDIT] studio provenance link.

## Motion
- Layout preset transitions smoothly interpolate every sofa module's XZ position, Y rotation, and entry scale over 420ms with cubic-out spring settling so L-Shape, U-Shape, Pit, and Linear configurations glide physically across the travertine floor.
- Adding or dragging a module triggers magnetic grid-snapping preview ghosts with a subtle 140ms pulse on open adjacent brass snap rings and a crisp 260ms soft-settle drop bounce when locked into place.
- Switching PBR upholstery cross-fades tactile material attributes smoothly over 240ms while lighting changes smoothly animate solar azimuth, elevation, shadow angle, and warm-to-cool directional color temperature over 380ms.
- Camera preset buttons glide the OrbitControls camera position and target along a smooth eased arc over 650ms without jarring jumps; user orbit interaction cancels any active camera tween immediately.
- Optional subtle Web Audio API mechanical wood-and-linen click detent synthesized purely in code on module snap, rotation, and swatch switch (only unlocked after user gesture, muted toggle visibly available in top bar); all motion degrades to crisp instant states under prefers-reduced-motion.

## Imagery
100% procedural Three.js architectural 3D scene and seamless 512x512 HTML5 Canvas-synthesized PBR material maps (zero external photographs, zero external HDRIs, zero stock images). The hero viewport opens directly on the fully lit Milanese architectural living room with the Brera L-Shape sectional rendered in Ivory Boucle resting on a honed travertine woven rug, warm sunlit window slat shadows sweeping diagonally across the limestone floor, a recessed arched Venetian-plaster niche holding sculptural terracotta ceramics, and crisp architectural laser rulers tracing the live 350 x 265 cm footprint.

## Tone
Architectural, serene, tactile, editorial Milanese luxury — restrained typography, warm limestone and terracotta materiality, millimeter spatial precision, zero sales clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-modular-sectional-sofa-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
