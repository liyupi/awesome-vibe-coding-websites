---
name: "3D Bespoke Ceramic Lamp Lighting Store"
rounded: "full"
colors:
  warm_alabaster_paper: "#F6F1E9"
  limewash_linen: "#FCF9F3"
  kiln_charcoal_ink: "#211D1A"
  smoked_terracotta: "#A65B3E"
  burnished_brass_glow: "#C49A52"
  raw_travertine_sand: "#D6C9B5"
  plaster_hairline_rule: "#E2D9CB"
  warm_umber_muted: "#6F665D"
typography:
  editorial_display_headlines_monograph_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  configurator_controls_craft_copy_collector_drawer: { family: "Inter", weights: [400, 500, 600] }
  kelvin_temperature_lumens_dimensions_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Quiet gallery-monograph layout constrained to max-w-[1380px], 24px–32px desktop gutters, delicate 1px plaster hairlines (`#E2D9CB`), generous editorial vertical rhythm (80px–104px desktop, 52px mobile), and a balanced 60%/40% split 3D lamp hero on desktop stacking cleanly (interactive 3D sculptural lamp stage on top at ~390px height, controls below) on 390x844 mobile with zero horizontal overflow."
radius: "14px 3D gallery stage frame and editorial surfaces, 10px glaze swatches and shade pickers, 9999px Kelvin mood pills, camera presets, and collector bag badge."
---

# 3D Bespoke Ceramic Lamp Lighting Store — Design System

## Overview
A wabi-sabi warm-paper editorial luxury Three.js 3D sculptural ceramic and frosted-glass table lamp configurator and design gallery for [BRAND] ('Lumiere Terre' — fictional). Features an interactive 3D table lamp with real-time dimmable warm-to-cool Kelvin bulb and brightness sliders casting soft room lighting shifts onto a curved limewash plaster wall, live swaps across procedural kiln glazes (Raw Travertine, Smoked Terracotta, Matte Bone), sculpted shade silhouettes, solid brass/bronze/pewter rotary dimmer hardware, photometric mood presets, and a slide-over collector bag drawer.

- Audience: Luxury architectural lighting brands, ceramic atelier founders, interior architects, and collectible design-object DTC studios.
- Tone: Quiet wabi-sabi warmth, tactile raw stoneware honesty, refined French-Japanese editorial serif restraint, luminous candlelight atmosphere, and gallery-monograph composure.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Paper** `#F6F1E9` — Primary wabi-sabi warm-paper gallery canvas with soft mineral paper poise
- **Limewash Linen** `#FCF9F3` — Elevated configurator sidebar, photometric lab surface, glaze study cards, and slide-over bag drawer
- **Kiln Charcoal Ink** `#211D1A` — Primary editorial serif display typography, deep gallery ink, and high-contrast primary CTAs
- **Smoked Terracotta** `#A65B3E` — Signature wabi-sabi kiln clay accent for active dimmer markers, terracotta glaze swatch, and subtle editorial accents
- **Burnished Brass Glow** `#C49A52` — Unlacquered brass dimmer hardware tone and warm 2200K–2700K candlelight indicator highlight
- **Raw Travertine Sand** `#D6C9B5` — Natural stone plinth accent, subtle warm card highlights, and travertine glaze tone
- **Plaster Hairline Rule** `#E2D9CB` — Delicate 1px editorial dividers, gallery borders, and schematic drafting rules
- **Warm Umber Muted** `#6F665D` — Secondary gallery captions, Kelvin telemetry units, and subtle craft annotations

## Typography
- **Editorial Display Headlines & Monograph Titles** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Configurator Controls, Craft Copy & Collector Drawer** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Kelvin Temperature, Lumens, Dimensions & Pricing** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Quiet gallery-monograph layout constrained to max-w-[1380px], 24px–32px desktop gutters, delicate 1px plaster hairlines (`#E2D9CB`), generous editorial vertical rhythm (80px–104px desktop, 52px mobile), and a balanced 60%/40% split 3D lamp hero on desktop stacking cleanly (interactive 3D sculptural lamp stage on top at ~390px height, controls below) on 390x844 mobile with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js WebGL PBR sculptural ceramic vessel & glowing frosted-glass lamp rendering + procedural HTML5 Canvas macro stoneware glaze swatches + crisp architectural SVG photometric room vignettes and lamp cross-section schematics. Zero external photographs, zero stock hotlinks, zero external HDRI/GLTF files.

## Shapes
- Border radius: 14px 3D gallery stage frame and editorial surfaces, 10px glaze swatches and shade pickers, 9999px Kelvin mood pills, camera presets, and collector bag badge. (token: `full`)

## Components
- Sticky Quiet Editorial Gallery Header (Sticky `top-0 z-40 h-16` bar inside `max-w-[1380px] mx-auto px-4 sm:px-6 flex items-center justify-between`.)
- Interactive Three.js 3D Sculptural Ceramic Lamp Hero (`#configure`) (Two-column responsive grid (`grid-cols-1 lg:grid-cols-12 gap-6`) inside `max-w-[1380px] mx-auto px-4 sm:px-6 pt-5 pb-12`. Left 3D lamp stage spans `lg:col-span-7` (`h-[400px] sm:h-[540px] lg:h-[660px]`); right configurator spans `lg:col-span-5`.)
- Interactive Photometric & Room Mood Lab (`#photometrics`) (Bordered `#FCF9F3` editorial module (`rounded-[14px] border border-[#E2D9CB] p-6 sm:p-10`) split `grid-cols-1 lg:grid-cols-12 gap-8` inside `max-w-[1380px]`.)
- Kiln Craft & Procedural Ceramic Glaze Study (`#glazes`) (3-column monograph card grid (`grid-cols-1 md:grid-cols-3 gap-6`) with generous padding and 1px `#E2D9CB` editorial rules.)
- Atelier Engineering & Optical Schematics (`#craft`) (Top 4-up metric grid (`grid-cols-2 lg:grid-cols-4 gap-4`) above a `grid-cols-1 lg:grid-cols-12` blueprint block with `#E2D9CB` hairlines.)
- Interior Studio Stories & Collector FAQ (`#faq`) (3-column editorial quote cards (`grid-cols-1 md:grid-cols-3 gap-5`) above centered `max-w-3xl` single-column accordion with hairline dividers.)

## Do's and Don'ts
- Don't: Do not include any backend, server routes, external API calls, CDN fonts, CDN scripts, external GLTF/HDRI files, or external stock photography.
- Don't: Do not mention, imitate, or display any real luxury lighting brands, patented designer lamp names/silhouettes, or commercial ceramic studios anywhere in copy, code, or reviews.
- Don't: Do not display any calendar dates, copyright years (e.g. 2024–2027), or dated exhibition seasons anywhere on the storefront.
- Don't: Do not hide above-the-fold or below-the-fold sections with opacity-0 / clip-path waiting on IntersectionObserver; keep all content visible by default.
- Don't: Do not make the Kelvin/Dimmer sliders cosmetic; dragging Kelvin (2200K–4000K) and Dimmer (0%–100%) must visibly shift the 3D frosted-glass glow, internal light color, and surrounding plaster wall illumination in real time.
- Don't: Do not auto-play Web Audio rotary-dimmer clicks before a user gesture; start muted by default with a clear header toggle.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cramped 3D lighting overlays, or clipped bag drawer controls on 390x844 mobile or 1440x900 desktop.

## Motion
- Continuous 60fps real-time Three.js lighting interpolation: dragging the Kelvin slider (`2200K` to `4000K`) or Dimmer slider (`0%` to `100%`) smoothly shifts internal PointLight warmth, downward tabletop SpotLight pool, translucent frosted-glass emissive glow, and soft plaster backdrop bounce with zero frame stutter.
- Smooth 540ms cubic-eased camera transitions between 4 curated gallery inspection angles (`3/4 Atelier`, `Glaze Macro`, `Brass Dimmer`, `Top Shade Glow`), seamlessly yielding to damped OrbitControls on pointer drag.
- Live knurled rotary-dimmer dial rotation on the 3D ceramic vessel shoulder synchronized directly to the Dimmer percentage slider, paired with crisp optional Web Audio brass micro-detent ticks when unmuted.
- Two-way synced Photometric Room Vignette SVG: adjusting Kelvin or Dimmer dynamically re-colors and expands/softens the warm ambient illumination cone across the stylized room elevation.
- Respect prefers-reduced-motion by disabling idle camera breathing and snapping camera angle changes while retaining full live Kelvin dimming and 3D orbit interactivity.

## Imagery
100% procedural Three.js WebGL PBR sculptural ceramic vessel & glowing frosted-glass lamp rendering + procedural HTML5 Canvas macro stoneware glaze swatches + crisp architectural SVG photometric room vignettes and lamp cross-section schematics. Zero external photographs, zero stock hotlinks, zero external HDRI/GLTF files.

## Tone
Quiet wabi-sabi warmth, tactile raw stoneware honesty, refined French-Japanese editorial serif restraint, luminous candlelight atmosphere, and gallery-monograph composure.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-ceramic-lamp-lighting-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
