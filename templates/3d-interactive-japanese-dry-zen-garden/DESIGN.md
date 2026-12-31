---
name: "3D Interactive Japanese Dry Zen Garden"
rounded: "none"
colors:
  washi_handmade_paper: "#F5F0E6"
  shirakawa_sand_stone: "#E3DCD0"
  sumi_charcoal_ink: "#1F1D1A"
  weathered_cedar_wood: "#7B6148"
  kyoto_velvet_moss: "#4E6846"
  vermilion_hanko_seal: "#B83B2B"
  warm_lantern_amber: "#D9944A"
  mist_slate: "#6E6A63"
typography:
  studio_wordmark_poetic_haiku_verses_and_modal_headers: { family: "Shippori Mincho", weights: [400, 500, 600] }
  tool_labels_atmosphere_pills_and_serene_interface_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  rake_width_readouts_stroke_counts_rotation_degrees_and_export_dimensions: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100vh desktop courtyard stage with minimal floating translucent washi-paper chrome inset 16px from viewport margins: a slim 52px top bar and a compact centered bottom dock (max-width 860px, height 60px), keeping over 80% of the viewport completely open for direct tactile sand raking. Below 768px mobile, the top bar compacts to 48px and the bottom dock wraps smoothly into a clean 2-row thumb toolbar with 44px minimum touch targets and zero horizontal overflow."
radius: "Soft organic architectural craft: 14px for floating washi tool docks and postcard modal, 10px for tool cards and preset buttons, 999px pill radius for atmosphere switches and mode toggles, and crisp 2px square corners for the traditional vermilion hanko seal emblem."
---

# 3D Interactive Japanese Dry Zen Garden — Design System

## Overview
A meditative, tactile Three.js 3D Japanese karesansui dry rock-and-sand Zen garden studio for [BRAND], presenting the [GARDEN_NAME]. Visitors rake real-time 3D multi-tine grooves and concentric rock ripples directly into a dynamic heightmap gravel bed, arrange and rotate procedural weathered basalt boulders, velvet moss islands, and a Yukimi stone lantern, switch four seasonal atmospheres, toggle a procedural Web Audio bamboo shishi-odoshi and gravel soundscape, and export 2x high-DPI washi-framed PNG Zen postcards offline.

- Audience: Designers, creative technologists, mindfulness seekers, and architectural enthusiasts looking for a calm, tactile 3D interactive sanctuary and visual postcard studio.
- Tone: Contemplative, hushed, wabi-sabi tactile craftsmanship — warm handmade washi paper, charred cedar and stone ink contrast, understated moss and vermilion seal accents, generous quiet space.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Washi Handmade Paper** `#F5F0E6` — Primary floating panel canvas, postcard paper frame, and bright Shirakawa gravel highlight tone
- **Shirakawa Sand Stone** `#E3DCD0` — Base raked granite gravel albedo, subtle control wells, and warm stone border hairlines
- **Sumi Charcoal Ink** `#1F1D1A` — Primary serif typography, dark basalt rock core, kawara roof tiles, and active control pills
- **Weathered Cedar Wood** `#7B6148` — Hinoki engawa deck timber, wooden rake head and tines, and warm tactile accents
- **Kyoto Velvet Moss** `#4E6846` — Primary botanical accent for 3D moss islands, active rake-mode confirmation dot, and calm nature highlights
- **Vermilion Hanko Seal** `#B83B2B` — Signature traditional Japanese seal accent for brand emblem, overhanging maple accents, and primary 2x PNG postcard CTA
- **Warm Lantern Amber** `#D9944A` — Candlelight glow inside the Yukimi stone lantern, Golden Dusk rim lighting, and selection ring highlight
- **Mist Slate** `#6E6A63` — Secondary labels, subtle metric readouts, furrow shadow coolness, and quiet metadata

## Typography
- **Studio wordmark, poetic haiku verses, and modal headers** — Shippori Mincho (OFL), weights 400/500/600. Self-host the font files.
- **Tool labels, atmosphere pills, and serene interface copy** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Rake width readouts, stroke counts, rotation degrees, and export dimensions** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh desktop courtyard stage with minimal floating translucent washi-paper chrome inset 16px from viewport margins: a slim 52px top bar and a compact centered bottom dock (max-width 860px, height 60px), keeping over 80% of the viewport completely open for direct tactile sand raking. Below 768px mobile, the top bar compacts to 48px and the bottom dock wraps smoothly into a clean 2-row thumb toolbar with 44px minimum touch targets and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D karesansui Zen courtyard and locally synthesized HTML5 Canvas textures (speckled pale Shirakawa granite gravel micro-grain, weathered hinoki cedar wood planks, porous shikkui lime plaster, mossy volcanic basalt rock grain, and handmade washi paper fiber). Opens directly on a museum-grade pre-raked Dawn Mist composition: crisp sweeping Seigaiha sand waves curving harmoniously around a classic triad of weathered basalt boulders, lush velvet moss cushions, and a softly glowing Yukimi stone lantern, bathed in low-angle raking light that highlights every carved ridge and valley.

## Shapes
- Border radius: Soft organic architectural craft: 14px for floating washi tool docks and postcard modal, 10px for tool cards and preset buttons, 999px pill radius for atmosphere switches and mode toggles, and crisp 2px square corners for the traditional vermilion hanko seal emblem. (token: `none`)

## Components
- Top Floating Washi Zen Bar (Fixed floating top bar inset 14px from edges on desktop (height 52px, translucent handmade washi paper rgba(245, 240, 230, 0.85) with backdrop-blur-md and 1px #DDD4C5 hairline border). On mobile (< 768px), displays compact brand + sound + postcard header on row 1 and scrollable atmosphere/mode pills on row 2 with zero horizontal overflow.)
- Full-Bleed Interactive 3D Karesansui Sand-Raking Courtyard (Full-viewport WebGL canvas (position fixed/absolute inset-0, width 100%, height 100%, touch-action none) with damped OrbitControls (active in Orbit mode, on right-click drag, scroll-wheel zoom, or two-finger pinch; polar angle clamped 16° to 80° above gravel, distance 4.8 m to 16.5 m) and graceful WebGL fallback notice if WebGL is unavailable.)
- Bottom Floating Tactile Rake & Garden Sculpting Dock (Fixed bottom-center floating dock (bottom 16px, padding 8px 12px, translucent washi rgba(245, 240, 230, 0.90) with soft drop shadow and 1px #DDD4C5 border). On mobile (< 768px), collapses cleanly into a compact bottom bar with a toggleable tool drawer so touch raking remains unobstructed.)
- Offline 2x High-DPI PNG Zen Postcard Studio Modal (Centered 820px serene modal card over soft warm-sumi backdrop (rgba(31, 29, 26, 0.48)), split into a live 3:2 postcard canvas preview on the left/top and clean minimal inscription + frame controls on the right/bottom; full single-column layout on mobile.)

## Do's and Don'ts
- Don't: Do not include any calendar years, dates, timestamps, or seasonal year numbers (such as 2024, 2025, 2026, 2027, or copyright years) anywhere in the UI, haiku copy, or exported 2x PNG Zen postcards.
- Don't: Do not use real historic Japanese temple names, copyrighted brand names, or competitor names anywhere in code, copy, or variable defaults.
- Don't: Do not use THREE.HalfFloatType, PMREMGenerator, RoomEnvironment, RGBELoader, or external HDRI/GLTF/texture/audio URLs — build a deterministic multi-light Three.js studio rig (low-angle shadow-casting DirectionalLight with PCFSoftShadowMap + HemisphereLight + soft Fill DirectionalLight + Yukimi lantern PointLight) so headless Chromium and every GPU render bright, crisp, sculpted sand grooves with zero black-screen failures.
- Don't: Do not fake sand raking with a flat 2D paint overlay — deform actual 3D gravel mesh vertex heights in real time and recompute localized analytic surface normals + furrow crevice shading so directional sunlight casts genuine 3D relief across every carved tine ridge.
- Don't: Do not load external .mp3/.wav audio files or play Web Audio before a user interaction gesture; synthesize both the velocity-responsive gravel rake friction and hollow bamboo shishi-odoshi clack purely in code via Web Audio API behind a clear mute/unmute toggle.
- Don't: Do not open on a blank flat sand rectangle — pre-rake the courtyard on load into a museum-grade ceremonial Seigaiha wave and concentric stone-ripple composition surrounded by the full cedar engawa, plaster wall, maple branch, and animated bamboo fountain.
- Don't: Do not load external fonts, scripts, CDN assets, or third-party APIs; build static output in dist/ with Vite base: './' and build.sourcemap: false.
- Don't: Do not hide elements with clip-path inset or opacity: 0 waiting for IntersectionObserver triggers; render the complete studio immediately visible on initial load with zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Do not mention VibeFather anywhere inside the site or exported postcards except the optional [CREDIT] studio link.

## Motion
- Real-time sand-raking heightmap physics updates vertex elevation, analytic surface normals, and crevice micro-AO shading at 60fps directly under the pointer or finger with zero lag, accompanied by the 3D wooden rake head gliding and dipping smoothly along the drag vector.
- Switching atmospheres (Dawn Mist, Crisp Noon, Golden Dusk, Quiet Snow) cross-fades sky backdrop, exponential fog density, sun elevation/azimuth, directional shadow tint, lantern candle intensity, and ambient seasonal particles smoothly over 700ms.
- The courtyard bamboo shishi-odoshi fountain animates on a serene 10-second physical fill-tip-clack-reset cycle with subtle expanding water-surface ripple rings in its stone basin, synchronized precisely with the procedural Web Audio hollow bamboo knock when sound is enabled.
- Selecting or placing a basalt rock, moss island, or stone lantern triggers a gentle 280ms soft settle into the gravel bed and optionally radiates an expanding concentric ripple wave across surrounding sand vertices.
- Camera viewpoint buttons glide OrbitControls along a calm 650ms eased arc; all ambient motion and camera tweens honor prefers-reduced-motion cleanly.

## Imagery
100% procedural Three.js 3D karesansui Zen courtyard and locally synthesized HTML5 Canvas textures (speckled pale Shirakawa granite gravel micro-grain, weathered hinoki cedar wood planks, porous shikkui lime plaster, mossy volcanic basalt rock grain, and handmade washi paper fiber). Opens directly on a museum-grade pre-raked Dawn Mist composition: crisp sweeping Seigaiha sand waves curving harmoniously around a classic triad of weathered basalt boulders, lush velvet moss cushions, and a softly glowing Yukimi stone lantern, bathed in low-angle raking light that highlights every carved ridge and valley.

## Tone
Contemplative, hushed, wabi-sabi tactile craftsmanship — warm handmade washi paper, charred cedar and stone ink contrast, understated moss and vermilion seal accents, generous quiet space.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-interactive-japanese-dry-zen-garden · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
