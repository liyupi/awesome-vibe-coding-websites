---
name: "3D Modular Tiny Sauna Barrel Studio"
rounded: "full"
colors:
  warm_birch_paper: "#F4EFE7"
  linen_drafting_card: "#FCF9F4"
  blackened_forge_steel: "#1C1E21"
  hearth_ember_clay: "#C2582C"
  oiled_red_cedar: "#B87A4B"
  nordic_pine_spruce: "#2E473D"
  limestone_hairline: "#DCD4C6"
  weathered_stone_ink: "#655F56"
typography:
  storefront_section_architectural_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_descriptions_controls_quote_drawer: { family: "Inter", weights: [400, 500, 600] }
  thermal_telemetry_dimensions_kw_ratings_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Spacious Nordic-spa architectural layout constrained to max-w-[1380px], 24px–32px desktop gutters, crisp 1px limestone borders (`#DCD4C6`), generous vertical section spacing (72px–96px desktop, 48px mobile), and a clean 60%/40% split hero configurator on desktop that stacks cleanly (interactive 3D sauna viewport on top at ~370px height, controls below) on 390x844 mobile with zero horizontal overflow."
radius: "14px 3D outdoor sauna stage frame and architectural cards, 10px option tiles and timber swatches, 9999px mood pills, camera view pills, and quote bag badge."
---

# 3D Modular Tiny Sauna Barrel Studio — Design System

## Overview
A high-conversion Three.js 3D Nordic backyard cedar barrel and panoramic cube sauna configurator storefront for [BRAND] ('HearthWood Sauna' — fictional). Shoppers switch silhouettes in real time (Classic Barrel vs. Panoramic Cube), customize procedural cedar wood stains, panoramic tinted glass backwalls, electric vs. wood-burning stove glow with insulated flue chimney, snow clearing vs. pine forest ground moods, capacity lengths, live thermal heat-up telemetry curves, architectural engineering schematics, and a turnkey delivery quote drawer.

- Audience: Outdoor wellness DTC founders, Nordic timber cabin makers, backyard architecture studios, and luxury hospitality operators selling customizable modular saunas.
- Tone: Serene Nordic-spa warm paper editorial calm fused with precision blackened-steel architectural joinery: warm linen stone, oiled cedar grain, ember-hearth glow, and crisp millimeter technical rigor.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Birch Paper** `#F4EFE7` — Primary warm-paper Nordic spa page background with subtle mineral parchment warmth
- **Linen Drafting Card** `#FCF9F4` — Elevated configurator sidebar, thermal lab workbench, material cards, and slide-over quote drawer
- **Blackened Forge Steel** `#1C1E21` — Primary display typography, steel cinch-hoop industrial accents, primary buttons, and drafting ink
- **Hearth Ember Clay** `#C2582C` — Signature warm hearth-ember accent for glowing stove indicators, thermal curve stroke, and active badges
- **Oiled Red Cedar** `#B87A4B` — Western Red Cedar wood swatch tone and warm interior glow highlight
- **Nordic Pine Spruce** `#2E473D` — Calm Nordic spa spruce accent for verified efficiency stats, forest mood pill, and warranty checkmarks
- **Limestone Hairline** `#DCD4C6` — Crisp 1px industrial drafting rules, configurator option dividers, and schematic borders
- **Weathered Stone Ink** `#655F56` — Secondary architectural specifications, telemetry units, and subtle caption copy

## Typography
- **Storefront & Section Architectural Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Editorial Descriptions, Controls & Quote Drawer** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Thermal Telemetry, Dimensions, kW Ratings & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Spacious Nordic-spa architectural layout constrained to max-w-[1380px], 24px–32px desktop gutters, crisp 1px limestone borders (`#DCD4C6`), generous vertical section spacing (72px–96px desktop, 48px mobile), and a clean 60%/40% split hero configurator on desktop that stacks cleanly (interactive 3D sauna viewport on top at ~370px height, controls below) on 390x844 mobile with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js WebGL PBR outdoor cedar sauna rendering + procedural HTML5 Canvas macro timber-grain swatches + crisp architectural SVG cross-section blueprints and live thermal heat-up curves. Zero external photos, zero stock hotlinks, zero external HDRI/GLTF files.

## Shapes
- Border radius: 14px 3D outdoor sauna stage frame and architectural cards, 10px option tiles and timber swatches, 9999px mood pills, camera view pills, and quote bag badge. (token: `full`)

## Components
- Sticky Nordic Architectural Header (Sticky `top-0 z-40 h-16` bar inside `max-w-[1380px] mx-auto px-4 sm:px-6 flex items-center justify-between`.)
- Interactive Three.js 3D Cedar Sauna Hero Configurator (`#configure`) (Two-column responsive grid (`grid-cols-1 lg:grid-cols-12 gap-6`) inside `max-w-[1380px] mx-auto px-4 sm:px-6 pt-5 pb-12`. Left 3D stage spans `lg:col-span-7` (`h-[380px] sm:h-[520px] lg:h-[650px]`); right configurator spans `lg:col-span-5`.)
- Interactive Thermal & Heat-Up Telemetry Lab (`#telemetry`) (Bordered `#FCF9F4` studio panel (`rounded-[14px] border border-[#DCD4C6] p-6 sm:p-10`) split `grid-cols-1 lg:grid-cols-12 gap-8` inside `max-w-[1380px]`.)
- Architectural Joinery & Cross-Section Engineering (`#engineering`) (Top 4-up metric grid (`grid-cols-2 lg:grid-cols-4 gap-4`) above a `grid-cols-1 lg:grid-cols-12` blueprint module with crisp `#DCD4C6` rules.)
- Procedural Timber & Hardware Craft Gallery (`#materials`) (4-column card grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5`) with uniform heights and 1px `#DCD4C6` hairline borders.)
- Backyard Installations & Site-Prep FAQ (`#faq`) (3-column review cards (`grid-cols-1 md:grid-cols-3 gap-5`) above a centered `max-w-3xl` single-column accordion with hairline rules.)

## Do's and Don'ts
- Don't: Do not include any backend, server routes, external API calls, CDN fonts, CDN scripts, external GLTF/HDRI files, or external stock photos.
- Don't: Do not mention, imitate, or display any real sauna brands, stove heater manufacturers, lumber trademarks, or wellness chains anywhere in copy, code, or reviews.
- Don't: Do not display any calendar dates, copyright years (e.g. 2024–2027), or dated timestamps anywhere on the storefront.
- Don't: Do not hide above-the-fold or below-the-fold sections with opacity-0 / clip-path waiting on IntersectionObserver; keep all content visible by default.
- Don't: Do not fake the 3D configurator with static images; switching Classic Barrel vs. Panoramic Cube, timber stains, glass backwall, stove glow, capacity, and Snow vs. Forest ground mood must visibly mutate the live Three.js 3D scene immediately.
- Don't: Do not auto-play Web Audio hearth/steam foley before a user gesture; start muted by default with a clear header toggle.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cramped 3D overlays, or clipped quote drawer actions on 390x844 mobile or 1440x900 desktop.

## Motion
- Real-time 60fps Three.js outdoor sauna scene with warm animated stove-ember point light breathing gently inside the cedar cabin, glowing heated stones, subtle rising heat-shimmer particles over the stove or chimney, and responsive silhouette/stain/glass/ground-mood swaps with zero flicker.
- Smooth 520ms cubic-eased camera transitions across 4 curated inspection angles (`3/4 Exterior`, `Panoramic Glass`, `Interior Hearth`, `Top Footprint`), yielding effortlessly to damped OrbitControls on drag.
- Live SVG Heat-Up Curve interpolation inside the Thermal Telemetry Lab: sliding outdoor ambient temperature (`-20°C` to `+25°C`) or swapping Electric vs. Wood stove recalculates and animates the 45-minute temperature ramp curve and target 90°C marker in real time.
- Crisp 180ms pill & swatch feedback (`scale-[0.98]` press detent) with optional Web Audio gentle timber clicks and ambient hearth warmth strictly when unmuted.
- Respect prefers-reduced-motion by pausing subtle ember/steam particle drift and snapping camera angle changes while keeping full interactive 3D orbit and configuration.

## Imagery
100% procedural Three.js WebGL PBR outdoor cedar sauna rendering + procedural HTML5 Canvas macro timber-grain swatches + crisp architectural SVG cross-section blueprints and live thermal heat-up curves. Zero external photos, zero stock hotlinks, zero external HDRI/GLTF files.

## Tone
Serene Nordic-spa warm paper editorial calm fused with precision blackened-steel architectural joinery: warm linen stone, oiled cedar grain, ember-hearth glow, and crisp millimeter technical rigor.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-tiny-sauna-barrel-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
