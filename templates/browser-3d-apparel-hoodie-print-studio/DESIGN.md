---
name: "3D Apparel Hoodie Print Studio"
rounded: "full"
colors:
  cyclorama_obsidian: "#0B0B0D"
  atelier_graphite: "#121216"
  tactile_slate: "#1A1A21"
  seam_hairline: "#2B2B35"
  chalk_ivory: "#F4F1EA"
  muted_ash: "#9895A1"
  signal_vermilion: "#F05A28"
  acid_volt: "#D4F34A"
  warm_tungsten: "#E8C088"
  ice_rim: "#7AB8F5"
typography:
  studio_wordmark_garment_titles_and_lookbook_export_headers: { family: "Syne", weights: [600, 700] }
  inspector_controls_swatch_names_upload_prompts_and_navigation_labels: { family: "Inter", weights: [400, 500, 600] }
  gsm_garment_weights_pigment_hex_codes_uv_x_y_scale_coordinates_and_60fps_webm_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Editorial atelier precision on a 4px grid: 56px top bar, full-bleed 68% 3D studio stage paired with a 380px–420px docked right inspector panel, 16px internal inspector padding, generous breathing room around circular fabric dye swatches and tactile sliders."
radius: "Tactile studio geometry: 12px for floating stage HUD pills and modal cards, 10px for artwork thumbnail tiles and garment silhouette selectors, 8px for segmented switches and action buttons, 999px for garment-dyed pigment swatch circles and status dots."
---

# 3D Apparel Hoodie Print Studio — Design System

## Overview
A cinematic, zero-backend browser Three.js 3D heavyweight streetwear hoodie and oversized boxy tee print configurator studio for [BRAND], featuring procedural draped cotton fleece garments, custom PNG/SVG and built-in vector UV print placement across chest, back, and sleeves, 10 garment-dyed pigment washes, 360-degree turntable controls, and direct 2x PNG lookbook and 60fps turntable WebM export.

- Audience: Independent streetwear labels, apparel graphic designers, creative merch studios, and custom print-on-demand brands.
- Tone: Tactile luxury streetwear atelier — moody darkroom lighting, precision garment-spec typography, physical fabric craftsmanship, and crisp hardware-like controls.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cyclorama Obsidian** `#0B0B0D` — Primary darkroom backdrop and 3D photographic studio cyclorama void
- **Atelier Graphite** `#121216` — Top command bar, docked right-hand configurator inspector, and export drawer surface
- **Tactile Slate** `#1A1A21` — Raised swatch wells, segmented switches, drag-and-drop upload card, and floating stage pills
- **Seam Hairline** `#2B2B35` — 1px stitched structural borders, slider tracks, and panel dividers
- **Chalk Ivory** `#F4F1EA` — Primary editorial ink, garment headings, active button labels, and high-contrast artwork strokes
- **Muted Ash** `#9895A1` — Secondary labels, GSM fabric readouts, UV coordinate specs, and helper hints
- **Signal Vermilion** `#F05A28` — Primary woven-label brand accent, active swatch ring, primary Export CTA, and active print zone indicator
- **Acid Volt** `#D4F34A` — Secondary streetwear accent for live 60fps recording pulse, Puff Ink finish badges, and hero vector artwork highlights
- **Warm Tungsten** `#E8C088` — Key studio softbox warmth tint and brushed-metal drawstring aglet highlight
- **Ice Rim** `#7AB8F5` — Cool studio back-rim light accent and UV wireframe overlay tint

## Typography
- **Studio wordmark, garment titles, and lookbook export headers** — Syne (OFL), weights 600/700. Self-host the font files.
- **Inspector controls, swatch names, upload prompts, and navigation labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **GSM garment weights, pigment HEX codes, UV X/Y/scale coordinates, and 60fps WebM telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Editorial atelier precision on a 4px grid: 56px top bar, full-bleed 68% 3D studio stage paired with a 380px–420px docked right inspector panel, 16px internal inspector padding, generous breathing room around circular fabric dye swatches and tactile sliders.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL 3D garment geometry, high-resolution HTML5 CanvasTexture cotton fleece weave / ribbed knit / enzyme pigment wash / screen-print UV compositing, 6 original built-in vector streetwear artworks rendered via crisp Canvas/SVG paths, custom inline SVG geometric brand mark, and Lucide vector icons. Zero external images, zero remote HDRIs, zero real apparel brands.

## Shapes
- Border radius: Tactile studio geometry: 12px for floating stage HUD pills and modal cards, 10px for artwork thumbnail tiles and garment silhouette selectors, 8px for segmented switches and action buttons, 999px for garment-dyed pigment swatch circles and status dots. (token: `full`)

## Components
- Top Atelier Command Bar (Fixed 56px full-width obsidian bar (#121216) with 1px bottom border (#2B2B35). On 1440px desktop displays full labeled controls cleanly with zero crowding; on 390px mobile collapses neatly into a 52px header showing brand mark, garment toggle pill, and compact labeled 'PNG' and 'WebM' export buttons with zero horizontal overflow.)
- Interactive 3D Garment Viewport & Cyclorama Stage (Hero Visual Anchor) (Left main column of the full-viewport studio shell (`flex-1 min-w-0 relative`) with radial darkroom vignette backdrop (#17171D center fading to #0B0B0D edge), responsive ResizeObserver sizing canvas cleanly at DPR up to 2, and full pointer orbit/zoom touch handling.)
- Right Docked Tactile Configurator Inspector — Tab 1: Garment & Pigment Dye (Scrollable dark graphite dock (#121216) with 1px left seam border (#2B2B35), clear section eyebrows in JetBrains Mono uppercase, 44px circular dye swatches with Signal Vermilion active ring, and crisp range sliders with monospace live value badges.)
- Right Docked Tactile Configurator Inspector — Tab 2: Artwork & Multi-Zone UV Print (Clean structured stack inside the right studio dock with zero cramped overlap, tactile 2D drag pad (140px tall with subtle dashed seam guides and live coordinate readout), and crisp two-column slider rows.)
- Right Docked Tactile Configurator Inspector — Tab 3: Studio Lighting & Lookbook Export (Structured studio cards inside the right dock (#1A1A21 cards on #121216 surface) with unmistakable hierarchy, live status telemetry, and zero external API hooks.)
- Compact Atelier Footer Strip (Full-width 30px obsidian footer (#0D0D10) with 1px top border (#2B2B35), hidden or streamlined cleanly on mobile so the viewport stays unobstructed.)

## Do's and Don'ts
- Don't: Do NOT use THREE.PMREMGenerator, THREE.HalfFloatType, THREE.FloatType, RoomEnvironment, RGBELoader, EXRLoader, EffectComposer, or remote HDRI/GLB/GLTF fetches — use standard MeshStandardMaterial, CanvasTexture maps, and a 5-point Three.js light rig so desktop and headless software WebGL never produce a black screen.
- Don't: Do NOT render crude primitive boxes or disconnected cylinders for the hoodie or tee — sculpt smooth high-subdivision procedural draped garment meshes with natural drop shoulders, ribbed cuffs/hem, hood, kangaroo pocket, drawstrings, and clean distortion-free UV print zones.
- Don't: Do NOT mention or mimic any real clothing, sneaker, luxury fashion, or streetwear brands, logos, or trademarks anywhere in UI copy, built-in vector artworks, colorway names, or sample filenames.
- Don't: Do NOT hardcode any calendar years, four-digit year stamps, or calendar date strings anywhere in the UI, collection codes, garment neck tags, lookbook export strips, or downloaded filenames.
- Don't: Do NOT make any backend calls, external API fetches, CDN font/script loads, or analytics requests — custom PNG/SVG upload, 2x PNG capture, and 60fps WebM recording must run 100% offline in the browser.
- Don't: Do NOT ship source maps (build.sourcemap must be false), do NOT omit base: './' in Vite config, and do NOT leave console or WebGL errors at 1440x900 desktop or 390x844 mobile.
- Don't: Do NOT hide the 3D garment or inspector panels behind scroll-reveal opacity: 0 or clip-path rules; the sculpted Mineral Sage hoodie with pre-applied chest and back prints must render immediately visible on first paint.
- Don't: Do NOT use commercial fonts or restricted UI libraries; list bundled Fontsource fonts, Three.js, and Lucide icons in ASSETS.md at the project root.

## Motion
- Smooth damped 3D OrbitControls camera interpolation (420ms ease-out) whenever switching camera presets (3/4 Hero, Front, Back, Sleeve) or selecting a different print zone.
- Continuous subtle garment breathing float and optional motorized 360-degree turntable spin with adjustable RPM (0.5x, 1x, 2x) paused smoothly while the user drags.
- Tactile 97% press detent and 160ms border-glow response on pigment swatches, artwork cards, and export buttons with optional synthesized Web Audio shutter/detent clicks.
- Full prefers-reduced-motion support disables idle auto-rotation and snaps camera preset transitions cleanly while preserving full manual drag orbit and WebM turntable export.

## Imagery
100% procedural WebGL 3D garment geometry, high-resolution HTML5 CanvasTexture cotton fleece weave / ribbed knit / enzyme pigment wash / screen-print UV compositing, 6 original built-in vector streetwear artworks rendered via crisp Canvas/SVG paths, custom inline SVG geometric brand mark, and Lucide vector icons. Zero external images, zero remote HDRIs, zero real apparel brands.

## Tone
Tactile luxury streetwear atelier — moody darkroom lighting, precision garment-spec typography, physical fabric craftsmanship, and crisp hardware-like controls.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-apparel-hoodie-print-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
