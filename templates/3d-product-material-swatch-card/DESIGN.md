---
name: "3D Product Material Swatch Card"
rounded: "full"
colors:
  warm_travertine_gallery: "#F3F0E9"
  matte_limestone_card: "#FAF8F4"
  recessed_plaster_alcove: "#EDE8DF"
  chiseled_stone_hairline: "#DDD6C8"
  obsidian_gallery_ink: "#1B1A18"
  warm_bronze_secondary: "#6B655C"
  brushed_titanium_swatch: "#C6C9CE"
  kiln_terracotta_swatch: "#B85D43"
  anodized_moss_swatch: "#4C5D4F"
  obsidian_ceramic_swatch: "#1D1F24"
  champagne_brass_swatch: "#C8AE7D"
typography:
  product_display_title_editorial_luxury_numerals: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  material_swatch_names_surface_craft_notes_cta_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  edition_tag_weight_420g_680g_price_readout_light_coordinates_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE luxury industrial material configurator card centered over generous #F3F0E9 travertine whitespace. Desktop card width clamp(460px, 38vw, 540px) with 22px card padding, 280px sculpted 3D studio canvas alcove height, 18px rhythm between viewport, 5-pill swatch selector, and tabular spec/CTA footer, and >=44px touch targets on every swatch pill and action trigger. Mobile 390x844 spans calc(100vw - 24px) with 228px canvas height, crisp wrapping swatch pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px matte limestone outer card shell with 1px chiseled hairline border and quiet gallery elevation shadow; 18px recessed plaster 3D studio alcove bay; 9999px tactile material finish pills, lit miniature swatch discs, primary Reserve Edition pill button, and bottom-right corner chrome capsule."
---

# 3D Product Material Swatch Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm travertine gallery solid canvas (#F3F0E9) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE luxury industrial e-commerce material swatch configurator card featuring an original sculpted architectural desk-monolith / acoustic orb rendered cleanly on an interactive high-DPI 2D Canvas with real pointer-reactive 3D specular lighting, Fresnel rim sheen, procedural micro-grain, and soft contact shadow. Clicking 5 physical material finish pills ('Brushed Titanium', 'Kiln Terracotta', 'Anodized Moss', 'Obsidian Ceramic', 'Champagne Brass') smoothly interpolates surface reflectance, metallic sheen, grain, tabular weight (420g–680g), and price readout, paired with material-calibrated gesture-gated Web Audio metallic tap acoustics. Mute toggle, Controls popover (Auto-Orbit Light toggle, Light Rig preset, Reset), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Luxury industrial brands, design engineers, and e-commerce product teams crafting tactile material swatch configurators in React and Tailwind CSS.
- Tone: Warm travertine gallery minimalism, quiet industrial luxury, physical material authenticity, and tactile precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Travertine Gallery** `#F3F0E9` — Default uniform 100dvh pure solid studio stage canvas
- **Matte Limestone Card** `#FAF8F4` — Centered luxury configurator card shell and corner chrome capsule
- **Recessed Plaster Alcove** `#EDE8DF` — 3D sculpted orb canvas stage bay and inactive swatch pill surface
- **Chiseled Stone Hairline** `#DDD6C8` — 1px outer card border, interior divider rules, and swatch borders
- **Obsidian Gallery Ink** `#1B1A18` — Product title, active swatch text, price figure, and primary CTA (>14:1 contrast)
- **Warm Bronze Secondary** `#6B655C` — Studio eyebrow, material spec notes, weight label, and metadata (>5.2:1 contrast)
- **Brushed Titanium Swatch** `#C6C9CE` — Default finish albedo for Grade-5 brushed titanium sheen
- **Kiln Terracotta Swatch** `#B85D43` — Slip-cast matte stoneware terracotta finish albedo
- **Anodized Moss Swatch** `#4C5D4F` — Bead-blasted matte moss anodized aluminum finish albedo
- **Obsidian Ceramic Swatch** `#1D1F24` — Vitrified clearcoat black ceramic finish albedo
- **Champagne Brass Swatch** `#C8AE7D` — Hand-burnished architectural champagne brass finish albedo and warm luxury accent

## Typography
- **Product display title & editorial luxury numerals** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Material swatch names, surface craft notes, CTA & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Edition tag, weight (420g-680g), price readout, light coordinates & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE luxury industrial material configurator card centered over generous #F3F0E9 travertine whitespace. Desktop card width clamp(460px, 38vw, 540px) with 22px card padding, 280px sculpted 3D studio canvas alcove height, 18px rhythm between viewport, 5-pill swatch selector, and tabular spec/CTA footer, and >=44px touch targets on every swatch pill and action trigger. Mobile 390x844 spans calc(100vw - 24px) with 228px canvas height, crisp wrapping swatch pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code high-DPI HTML5 2D Canvas procedural 3D studio lighting renderer (original sculpted desk-monolith & acoustic orb geometry, physical specular/Fresnel shading, procedural brushed & mineral micro-grain) plus Lucide vector icons — zero external images, HDRIs, 3D model URLs, or CDN fonts.

## Shapes
- Border radius: 24px matte limestone outer card shell with 1px chiseled hairline border and quiet gallery elevation shadow; 18px recessed plaster 3D studio alcove bay; 9999px tactile material finish pills, lit miniature swatch discs, primary Reserve Edition pill button, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Warm Travertine Gallery Studio Stage (min-h-[100dvh] w-full bg-[#F3F0E9] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Interactive Pointer-Lit 3D Sculpted Monolith Canvas Alcove (relative w-full h-[236px] sm:h-[280px] rounded-[18px] bg-[#EDE8DF] overflow-hidden border border-[#DDD6C8]/70 cursor-crosshair.)
- Editorial Identity & 5-Finish Physical Material Swatch Selector (mt-5 flex flex-col gap-3.5; swatch group flex flex-wrap gap-2.)
- Tabular Weight, Spec Telemetry & Reserve Edition Footer (mt-5 pt-4 border-t border-[#DDD6C8] flex items-center justify-between gap-3 flex-wrap.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, e-commerce storefront header, marketing hero copy, sidebar, or page footer outside the centered material swatch card.
- Don't: Do NOT paint viewport-wide radial gradients, textured noise edges, or dark vignettes touching the perimeter of the #F3F0E9 warm travertine stage; keep the outer viewport strictly uniform solid #F3F0E9.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT draw recognizable commercial hardware silhouettes (no smart speakers, phones, watches, headphones, or trademarked industrial appliances); sculpt an original architectural desk-monolith / acoustic orb.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in edition numbers, labels, or specs.
- Don't: Do NOT load external 3D models, HDRIs, audio files, CDN fonts, or external network requests; render 3D material shading locally on high-DPI 2D Canvas, synthesize material taps via gesture-gated Web Audio API, and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow blank canvas first-frame renders or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside MaterialSwatchCard.tsx or the exported Copy TSX snippet.

## Motion
- Pointer-reactive 3D studio lighting: damped 60fps requestAnimationFrame light vector tracking cursor coordinates across the sculpted orb and monolith plinth, smoothly shifting key specular lobe, Fresnel rim, and cast shadow.
- Material reflectance crossfade: 420ms cubic-bezier(0.22, 1, 0.36, 1) continuous interpolation across albedo, roughness, metalness, clearcoat glaze, and procedural surface grain when switching among the 5 physical finishes.
- Tabular spec transition: 280ms smooth animated numeric roll for weight (420g–680g) and price ($340–$490) with crisp tabular-nums alignment.
- Swatch pill tactile press: 140ms scale(0.97) press detent paired with material-specific Web Audio tap resonance.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, auto-orbit light pauses and finish changes update cleanly without continuous animation loops.

## Imagery
100% pure code high-DPI HTML5 2D Canvas procedural 3D studio lighting renderer (original sculpted desk-monolith & acoustic orb geometry, physical specular/Fresnel shading, procedural brushed & mineral micro-grain) plus Lucide vector icons — zero external images, HDRIs, 3D model URLs, or CDN fonts.

## Tone
Warm travertine gallery minimalism, quiet industrial luxury, physical material authenticity, and tactile precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-product-material-swatch-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
