---
name: "3D Limited Sneaker Customizer Drop Store"
rounded: "none"
colors:
  gallery_obsidian: "#080A0D"
  studio_concrete_stage: "#12161D"
  tactical_charcoal_seam: "#242B36"
  titanium_chalk_ink: "#F3F5F8"
  titanium_silver: "#9AA5B4"
  electric_volt_lime: "#C8FF2E"
  kinetic_cyan_rim: "#38BDF8"
  scarcity_amber: "#F59E0B"
typography:
  condensed_runway_display_headlines_model_titles_and_bold_drop_banners: { family: "Barlow Condensed", weights: [600, 700, 800] }
  configurator_ui_material_descriptions_preset_copy_and_checkout_drawer_forms: { family: "Inter", weights: [400, 500, 600] }
  live_drop_countdown_shoe_weight_g_energy_return_size_matrices_and_serial_pass_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight gallery precision with a 1400px max-width studio container, 16px mobile / 32px desktop outer padding, high-density tactile customizer grid above the fold, and 88px–112px vertical rhythm separating the lookbook presets, biomechanics cutaway, and drop spec matrix."
radius: "Tactical industrial geometry: 4px sharp corners on size tiles, material chips, and spec matrices, 12px chamfered frames on the 3D studio stage and lookbook cards, and 9999px pills solely for lighting rig toggles and status badges."
---

# 3D Limited Sneaker Customizer Drop Store — Design System

## Overview
A high-conversion 3D interactive limited-edition athletic footwear customizer and flagship drop storefront for [BRAND] featuring [MODEL_NAME], an original sculpted runner silhouette with zero real-world brand trademarks. Centers on an interactive raycastable Three.js 3D turntable sneaker where shoppers click five sculpted panels (Midsole Cushion, Upper Mesh, Heel Cage, Lace Loops, Outsole Tread) to customize colors and procedural PBR materials live, switch three studio lighting rigs, inspect dynamic weight and energy-return telemetry, load runway lookbook presets, pick US/EU/CM sizes, and complete a local limited-drop reservation in an ultra-responsive slide-over checkout drawer.

- Audience: Footwear collectors, streetwear enthusiasts, industrial design fans, and e-commerce shoppers evaluating bespoke limited-run technical sneakers.
- Tone: Sharp, kinetic, gallery-grade technical streetwear—confident condensed runway headlines paired with authentic biomechanical engineering telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Obsidian** `#080A0D` — Primary dark runway canvas and high-contrast drop storefront background
- **Studio Concrete Stage** `#12161D` — Elevated 3D studio plinth panels, configurator dock, preset lookbook cards, and checkout drawer
- **Tactical Charcoal Seam** `#242B36` — Crisp 1px structural hairline borders, telemetry dividers, and inactive size tiles
- **Titanium Chalk Ink** `#F3F5F8` — High-contrast condensed display typography and primary body ink on dark surfaces
- **Titanium Silver** `#9AA5B4` — Secondary engineering captions, unit labels, coordinate ticks, and metallic hardware accents
- **Electric Volt Lime** `#C8FF2E` — Signature kinetic primary accent for Reserve Drop CTAs, active 3D zone ring, propulsion telemetry bars, and countdown indicator
- **Kinetic Cyan Rim** `#38BDF8` — Secondary tactical studio rim-light accent, airflow vector highlights, and carbon-plate stiffness telemetry
- **Scarcity Amber** `#F59E0B` — Low-stock size alert badges ('2 LEFT') and limited edition status tags

## Typography
- **Condensed runway display headlines, model titles, and bold drop banners** — Barlow Condensed (OFL), weights 600/700/800. Self-host the font files.
- **Configurator UI, material descriptions, preset copy, and checkout drawer forms** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live drop countdown, shoe weight (g), energy return %, size matrices, and serial pass codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight gallery precision with a 1400px max-width studio container, 16px mobile / 32px desktop outer padding, high-density tactile customizer grid above the fold, and 88px–112px vertical rhythm separating the lookbook presets, biomechanics cutaway, and drop spec matrix.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js WebGL sculpted athletic footwear geometry with locally synthesized HTML5 CanvasTexture knit, carbon-weave, ripstop, and micro-suede PBR maps lit by local RoomEnvironment reflections, plus bespoke inline SVG isometric colorway badges and biomechanical cross-section schematics. Zero external 3D models, HDRIs, or photographs.

## Shapes
- Border radius: Tactical industrial geometry: 4px sharp corners on size tiles, material chips, and spec matrices, 12px chamfered frames on the 3D studio stage and lookbook cards, and 9999px pills solely for lighting rig toggles and status badges. (token: `none`)

## Components
- Tactical Drop Header & Live Allocation Ticker (Full-width fixed dark bar aligned to 1400px studio grid; collapses cleanly on 390px mobile to brand mark, compact remaining-pairs badge, and Drop Bag trigger.)
- Centerpiece Interactive 3D Sneaker Customizer Cockpit (12-column high-conversion studio split visible immediately above the fold at 1440x900 (min-h-[760px]: 8 cols interactive 3D viewport framed with tactical corner crosshair ticks and floating toolbar pills; 4 cols bordered #12161D customizer control dock). On 390x844 mobile, stacks a crisp 360px interactive 3D stage at the top with compact horizontal zone pills and full-width swatch/material/size controls underneath with zero horizontal overflow.)
- Curated Runway Lookbook Presets & Saved Custom Builds (4-column desktop / 1-column mobile bordered #12161D card grid on #080A0D separated by 1px #242B36 seams.)
- Biomechanical Cutaway Schematic & Performance Telemetry (12-column dark engineering exhibit inside a #12161D bordered studio box: 7 columns interactive layered SVG technical cross-section blueprint with pulsing hotspot markers; 5 columns active component dossier and animated monospace performance bars.)
- Limited Drop Mechanics & Technical Specification Matrix (3-column drop process grid above a hairline-divided 2-column specification matrix inside the 1400px studio container.)
- Slide-Over Limited Drop Checkout Drawer & Obsidian Footer (460px max-width full-height slide-over drawer on #12161D (100% width bottom/side sheet on 390px mobile) with sticky header, scrollable recipe body, sticky volt-lime submit bar, backdrop blur, and Escape dismissal. Footer uses a crisp 3-column hairline grid on #080A0D.)

## Do's and Don'ts
- Don't: Do not reference, imitate, or display any real footwear or sportswear brands, swooshes, three-stripes, jumpman icons, or trademarked commercial sneaker silhouettes.
- Don't: Do not display any copyright years, calendar drop dates, or release dates anywhere on the frontend UI; use relative countdown timers (HH:MM:SS) and numbered edition tags (EDITION 01 · 142 / 500) instead.
- Don't: Do not load external 3D GLTF/GLB models, remote HDRI maps, remote images, external fonts, CDN stylesheets, or remote scripts; keep all Three.js geometry, CanvasTexture maps, RoomEnvironment reflections, fonts, and spec downloads 100% local and self-contained.
- Don't: Do not apply overflow: hidden in a way that clips sticky headers or breaks responsive scrolling; keep zero horizontal overflow at both 1440px desktop and 390px mobile.
- Don't: Do not hide sections with opacity: 0 or clip-path: inset(0 0 100% 0) waiting on IntersectionObserver triggers; all sections must be visible by default.
- Don't: Do not emit source maps in dist/ or use absolute root asset paths; configure Vite with base: './' and build.sourcemap: false.
- Don't: Do not include any backend API calls, real payment gateways, or mentions of VibeFather or competitors anywhere in the site copy or metadata (except the optional [CREDIT] footer slot).

## Motion
- Interactive pointer-drag Three.js turntable orbit with inertia damping, smooth camera preset slerp/lerp, and subtle emissive pulse when clicking any 3D sneaker zone
- Instant PBR material & procedural canvas-texture hot-swapping across all 5 sculpted shoe zones with live lighting rig transitions
- Animated biomechanics telemetry bars (weight, energy return, stiffness) gliding smoothly whenever materials change
- Crisp SVG cutaway hotspot halo illumination synchronized with component detail cards
- Ultra-responsive right-edge slide-over drop checkout drawer (240ms cubic-bezier(0.22, 1, 0.36, 1)) adapting seamlessly to full-width mobile sheet

## Imagery
100% procedural Three.js WebGL sculpted athletic footwear geometry with locally synthesized HTML5 CanvasTexture knit, carbon-weave, ripstop, and micro-suede PBR maps lit by local RoomEnvironment reflections, plus bespoke inline SVG isometric colorway badges and biomechanical cross-section schematics. Zero external 3D models, HDRIs, or photographs.

## Tone
Sharp, kinetic, gallery-grade technical streetwear—confident condensed runway headlines paired with authentic biomechanical engineering telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-limited-sneaker-customizer-drop-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
