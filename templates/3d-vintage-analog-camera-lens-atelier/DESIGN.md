---
name: "3D Vintage Analog Camera Lens Atelier"
rounded: "full"
colors:
  obsidian_stage: "#0A0908"
  machined_slate: "#141210"
  raw_machined_brass: "#D4A853"
  burnished_copper: "#B86B35"
  optical_coating_teal: "#2DD4BF"
  warm_alabaster: "#F4EFE6"
  muted_parchment: "#A89F91"
  anodized_hairline: "#2B251E"
typography:
  display_serif_headlines_engraving_preview_and_chapter_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_copy_optical_notes_and_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  engraved_aperture_scales_shutter_speeds_tolerances_and_serial_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100% viewport workbench hero with 12px/16px precision instrument panel density, transitioning into spacious 96px vertical chapter rhythm across max-w-[1380px] centered editorial sections on desktop and 20px horizontal gutters on 390px mobile."
radius: "Precision machined chamfered geometry: 2px–4px crisp corners on instrument controls and engraved brass plates, 8px on atelier cards and canvas frames, 9999px only for physical circular dial knobs and floating camera angle pills."
---

# 3D Vintage Analog Camera Lens Atelier — Design System

## Overview
Build a museum-grade, zero-backend interactive 3D analog rangefinder camera and exploded optical-lens atelier for [BRAND] showcasing the [CAMERA_MODEL] and [LENS_LINE] prime lenses. The centerpiece is a fully procedural Three.js 3D camera stage with machined brass top plate, vulcanite leatherette wrap, rotating shutter-speed and ISO dials, interchangeable prime lens barrels (28mm, 35mm, 50mm, 90mm), an interactive exploded optical-element cutaway with live ray paths, and a working 9-blade mechanical aperture iris diaphragm. Pair the 3D workbench with a real-time depth-of-field bokeh optical viewfinder simulator, interactive glass-element optical blueprint with MTF curves, Web Audio mechanical cloth shutter release and dial detents, and a bespoke brass top-plate engraving customizer with genuine offline high-DPI PNG specification sheet export.

- Audience: Fine-art analog photographers, industrial designers, luxury hardware collectors, optical engineers, and design-led studios seeking a tactile interactive 3D product configurator and optical showcase.
- Tone: Architectural, unhurried, museum-curated optical craft: concrete micrometer tolerances, crisp instrument typography, restrained luxury warmth on deep obsidian surfaces, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#0A0908` — Primary full-bleed studio canvas background and deep darkroom backdrop
- **Machined Slate** `#141210` — Elevated instrument deck panels, optical spec cards, and viewfinder housing
- **Raw Machined Brass** `#D4A853` — Primary metallic accent, active detent rings, primary CTA buttons, and engraved highlights
- **Burnished Copper** `#B86B35` — Secondary warm patina accent, shutter release collar highlight, and warm bokeh glow
- **Optical Coating Teal** `#2DD4BF` — Multi-layer lens coating glint, ray-trace focal paths, focus coincidence indicator, and MTF highlight
- **Warm Alabaster** `#F4EFE6` — Primary high-contrast display headlines and active telemetry readouts
- **Muted Parchment** `#A89F91` — Secondary technical descriptions, axis ticks, and sub-labels (WCAG AA contrast on dark surfaces)
- **Anodized Hairline** `#2B251E` — Precision 1px mechanical borders, scale ticks, and dial separators

## Typography
- **Display serif headlines, engraving preview, and chapter titles** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Body copy, optical notes, and UI controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Engraved aperture scales, shutter speeds, tolerances, and serial numbers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100% viewport workbench hero with 12px/16px precision instrument panel density, transitioning into spacious 96px vertical chapter rhythm across max-w-[1380px] centered editorial sections on desktop and 20px horizontal gutters on 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-crafted museum visuals: custom Three.js procedural geometry for the original [CAMERA_MODEL] rangefinder chassis (distinct faceted octagonal shoulder chamfers, recessed rangefinder optical bay, knurled brass dials, vulcanite leatherette wrap, bayonet collar, and multi-element glass lens barrel with 9-blade working aperture iris), procedural CanvasTexture micro-grain bump maps and live brass engraving plates, live 2D HTML Canvas atmospheric rangefinder bokeh viewfinder simulator, and crisp vector SVG optical lens cross-section and MTF performance charts. Zero external bitmaps, zero remote HDRIs, and zero stock photographs.

## Shapes
- Border radius: Precision machined chamfered geometry: 2px–4px crisp corners on instrument controls and engraved brass plates, 8px on atelier cards and canvas frames, 9999px only for physical circular dial knobs and floating camera angle pills. (token: `full`)

## Components
- Precision Atelier Navigation Bar (Sticky 64px top bar (`bg-[#0A0908]/90 backdrop-blur-md border-b border-[#2B251E]`) with 3-zone flex alignment; on 390px mobile collapses anchor links into a compact horizontal scroll bar or crisp toggle drawer while keeping brand, sound toggle, and Fire Shutter always reachable with >=44px touch targets.)
- Hero 3D Brass Rangefinder & Exploded Lens Workbench (Full-viewport desktop split grid (`lg:grid-cols-[minmax(0,1fr)_400px]`, `min-h-[calc(100vh-64px)]`) with zero clipping and generous headroom so the entire 3D camera sits framed in obsidian light with warm brass rim highlights on the left and a scrollable, crisply sectioned dark machined instrument console on the right. On mobile (`< 1024px`), stacks cleanly with a tall interactive `440px` 3D canvas above the tactile control deck.)
- Live Optical Rangefinder Viewfinder & Bokeh Depth-of-Field Lab (Two-column asymmetric optical lab (`lg:grid-cols-[minmax(0,1.45fr)_minmax(320px,0.85fr)] gap-6`) inside `max-w-[1380px] mx-auto px-5 py-20 border-t border-[#2B251E]`, followed by the full-width 6-slot analog contact-sheet strip with dark film sprocket accents.)
- Exploded Optical Formula & MTF Performance Blueprint (Balanced 12-column engineering dossier grid (`lg:col-span-7` interactive SVG cross-section + element selector pills, `lg:col-span-5` selected glass specimen dossier + live MTF curve chart) inside `max-w-[1380px] mx-auto px-5 py-20 border-t border-[#2B251E]`.)
- Bespoke Brass Top-Plate Engraving & Printable Specification Sheet (Two-column commissioning studio (`lg:grid-cols-[420px_minmax(0,1fr)] gap-8`) inside `max-w-[1380px] mx-auto px-5 py-20 border-t border-[#2B251E]`; on mobile stacks inputs above the live specification card preview with full-width export buttons.)
- Mechanical Craftsmanship Dossier & Quiet Colophon Footer (3-column architectural spec band (`grid-cols-1 md:grid-cols-3 gap-6`) with brass top hairlines followed by a compact single-row footer (`border-t border-[#2B251E] py-10`) inside `max-w-[1380px] mx-auto px-5`.)

## Do's and Don'ts
- Don't: Do NOT mention or imitate any real-world camera, lens, or film manufacturer brand names, red dot badges, trademarked lens formulas, or patented commercial rangefinder housing silhouettes.
- Don't: Do NOT display any calendar years, copyright years, founding dates, or edition years anywhere in the UI, serial numbers, engraving defaults, or exported spec sheet.
- Don't: Do NOT use THREE.PMREMGenerator, THREE.HalfFloatType, EffectComposer, remote HDRI/EXR/GLTF downloads, or MeshPhysicalMaterial.transmission > 0 that can cause black-screen WebGL failures on software or headless GPUs.
- Don't: Do NOT load any external CDN scripts, remote fonts, remote images, or external audio files; all fonts, textures, sounds, and graphics must run 100% locally offline.
- Don't: Do NOT include any backend endpoints, form submissions to servers, or source maps in the production build (build.sourcemap must be false, base must be './').
- Don't: Do NOT hide any page sections with clip-path: inset(0 0 100% 0) or opacity: 0 waiting for IntersectionObserver; every section must remain visible by default and respect prefers-reduced-motion.
- Don't: Do NOT mention VibeFather anywhere inside the built website copy except the optional [CREDIT] footer link, and never mention any competitor names.
- Don't: Do NOT scatter editable copy across components; keep all default brand strings, lens specs, optical prescriptions, film emulsions, and labels centralized in src/content.ts.

## Motion
- Continuous damped Three.js camera orbit interpolation when switching studio angles (3/4 Studio, Front Iris, Top Dials, Optical Cutaway) with subtle breathing ambient rim glint and gentle manual drag inertia.
- Smooth spring-eased axial explosion (0% to 100%) translating all 7 coated optical lens elements, helicoid focusing ring, retaining rings, and 9-blade iris collar along the lens optical axis while progressively fading in converging optical ray-trace paths.
- Real-time synchronized mechanical linkages: changing f-stop smoothly pivots all 9 overlapping iris blades to the exact physical clear aperture diameter; changing shutter speed or ISO physically rotates the top-plate brass dials with crisp detent overshoot; clicking Fire Shutter depresses the threaded brass shutter release button, flicks the frame advance lever, triggers a brief darkroom viewfinder blackout pulse, and advances the frame counter.
- Full prefers-reduced-motion support that disables idle float and transitions dials/cutaway states cleanly without dizzying camera sweeps.

## Imagery
100% procedural code-crafted museum visuals: custom Three.js procedural geometry for the original [CAMERA_MODEL] rangefinder chassis (distinct faceted octagonal shoulder chamfers, recessed rangefinder optical bay, knurled brass dials, vulcanite leatherette wrap, bayonet collar, and multi-element glass lens barrel with 9-blade working aperture iris), procedural CanvasTexture micro-grain bump maps and live brass engraving plates, live 2D HTML Canvas atmospheric rangefinder bokeh viewfinder simulator, and crisp vector SVG optical lens cross-section and MTF performance charts. Zero external bitmaps, zero remote HDRIs, and zero stock photographs.

## Tone
Architectural, unhurried, museum-curated optical craft: concrete micrometer tolerances, crisp instrument typography, restrained luxury warmth on deep obsidian surfaces, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-vintage-analog-camera-lens-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
