---
name: "Neumorphism Smart Thermostat"
rounded: "full"
colors:
  matte_porcelain_aluminum: "#E8ECF2"
  porcelain_highlight_light: "#FFFFFF"
  cool_architectural_shadow: "#C5CDD9"
  recessed_groove_tint: "#DFE5EE"
  machined_graphite_ink: "#1E293B"
  cool_pewter_secondary: "#526075"
  glacier_cyan_cold: "#06B6D4"
  botanical_emerald_comfort: "#10B981"
  warm_solar_amber: "#F59E0B"
  porcelain_rim_stroke: "#D2DAE6"
typography:
  room_title_climate_mode_labels_large_temperature_readout: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  status_captions_humidity_label_controls_popover_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_temperature_digits_humidity_zone_tag_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE sculptural Neumorphism smart thermostat unit over generous #E8ECF2 matte porcelain aluminum whitespace. Desktop console width clamp(360px, 32vw, 412px) with 28px internal padding, clean top room + indoor humidity telemetry header, centered 256px diameter soft-UI rotary dial with flanking `-` / `+` buttons, and bottom 4-pill mode bar (10px gap, >=44px touch height). Mobile 390x844 spans calc(100vw - 24px) with crisp 232px rotary dial, 4 accessible mode pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "36px extruded porcelain outer chassis with dual light/shadow depth; 9999px circular rotary dial trough, center puck, draggable thumb, `-`/`+` buttons, and bottom-right corner chrome capsule; 16px recessed/extruded mode pills."
---

# Neumorphism Smart Thermostat — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure matte porcelain aluminum solid canvas (#E8ECF2) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE extruded Neumorphism soft-UI smart-home rotary thermostat console for '[ROOM_NAME]' ('[BRAND] · [SENSOR_TAG]') sculpted purely from dual-directional lighting (`#FFFFFF` top-left highlight + `#C5CDD9` bottom-right shadow) with a smooth pointer-draggable 270-degree radial arc (`16.0°C` to `28.0°C` in 0.5°C detents), an ambient luminous color ring shifting smoothly and continuously from glacier cyan (`#06B6D4` at 16°C) through botanical emerald (`#10B981` at 21°C) to warm solar amber (`#F59E0B` at 28°C), an extruded porcelain center dial reading crisp tabular temperature (`21.5°C` default in 'Comfort' mode) + subtle current ambient readout, 4 soft-UI mode pills ('Eco', 'Comfort', 'Cool', 'Boost') that depress into authentic recessed inset wells when active, a crisp '[HUMIDITY_LABEL]' readout (`46% RH`), fine `-` / `+` tactile step buttons, and subtle gesture-gated Web Audio mechanical rotary detent ticks on every 0.5°C increment. Mute toggle, Controls popover (°C / °F Unit toggle, Room Zone switcher, Reset 21.5°C), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Product designers, smart-home UI engineers, tactile hardware-inspired web builders, and design-system craftsmen exploring authentic Neumorphism in React and Tailwind CSS.
- Tone: Matte porcelain aluminum soft-UI craft, quiet architectural minimalism, smooth continuous thermal color illumination, and precision mechanical tactility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Porcelain Aluminum** `#E8ECF2` — Default uniform 100dvh studio canvas and base soft-UI chassis material
- **Porcelain Highlight Light** `#FFFFFF` — Top-left soft-UI extruded specular highlight and crisp inner bevel catchlight
- **Cool Architectural Shadow** `#C5CDD9` — Bottom-right soft-UI ambient drop shadow and recessed inset trough depth
- **Recessed Groove Tint** `#DFE5EE` — Subtle inner dial track fill and depressed active mode pill surface
- **Machined Graphite Ink** `#1E293B` — Primary temperature digits, room heading, and active mode copy (>11.5:1 contrast)
- **Cool Pewter Secondary** `#526075` — Humidity caption, inactive mode labels, scale ticks, and ambient temp (>5.2:1 contrast)
- **Glacier Cyan Cold** `#06B6D4` — Ambient radial thermal ring & LED accent at 16°C–18.5°C cool range
- **Botanical Emerald Comfort** `#10B981` — Ambient radial thermal ring & LED accent at 20°C–22.5°C balanced comfort range
- **Warm Solar Amber** `#F59E0B` — Ambient radial thermal ring & LED accent at 25°C–28°C boost heating range
- **Porcelain Rim Stroke** `#D2DAE6` — Crisp 1px structural edge definition ensuring clean contrast on matte aluminum

## Typography
- **Room title, climate mode labels & large temperature readout** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Status captions, humidity label & Controls popover UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular temperature digits, humidity %, zone tag & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE sculptural Neumorphism smart thermostat unit over generous #E8ECF2 matte porcelain aluminum whitespace. Desktop console width clamp(360px, 32vw, 412px) with 28px internal padding, clean top room + indoor humidity telemetry header, centered 256px diameter soft-UI rotary dial with flanking `-` / `+` buttons, and bottom 4-pill mode bar (10px gap, >=44px touch height). Mobile 390x844 spans calc(100vw - 24px) with crisp 232px rotary dial, 4 accessible mode pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code Neumorphism CSS shadows, precision inline SVG radial calibration ticks and thermal glow arc, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Shapes
- Border radius: 36px extruded porcelain outer chassis with dual light/shadow depth; 9999px circular rotary dial trough, center puck, draggable thumb, `-`/`+` buttons, and bottom-right corner chrome capsule; 16px recessed/extruded mode pills. (token: `full`)

## Components
- Matte Porcelain Aluminum Studio Stage (min-h-[100dvh] w-full bg-[#E8ECF2] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Room Header & Indoor Humidity Telemetry Bar (flex items-center justify-between gap-3 pb-4.)
- Extruded Rotary Thermostat Dial & Thermal Color Ring (relative my-2 flex flex-col items-center justify-center select-none touch-none.)
- Recessed Smart-Home Mode Pill Bank (mt-5 grid grid-cols-4 gap-2.5.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, smart-home sidebar, marketing hero copy, or page footer outside the centered Neumorphism Smart Thermostat.
- Don't: Do NOT paint background gradients or dark vignettes touching the perimeter of the #E8ECF2 canvas; keep the outer 100dvh studio canvas strictly uniform solid #E8ECF2.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the thermostat.
- Don't: Do NOT copy or reference real thermostat hardware trademarks or silhouettes (no Nest, Ecobee, Honeywell, Tado, Apple Home).
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize mechanical detent ticks strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow low-contrast illegible white-on-gray text; keep all temperature digits, mode labels, and humidity telemetry >=4.5:1 contrast against #E8ECF2.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and do NOT import demo chrome inside NeumorphismThermostat.tsx or the exported Copy TSX snippet.

## Motion
- Pointer rotary drag: direct 1:1 60fps angular tracking around the 270-degree dial arc with smooth continuous RGB color interpolation (glacier cyan -> emerald -> warm amber) and crisp Web Audio mechanical detent ticks on every 0.5°C step.
- Mode pill preset glide: clicking 'Eco', 'Comfort', 'Cool', or 'Boost' smoothly depresses the pill into a recessed soft-UI inset well (200ms) while smoothly animating the dial needle and thermal ring color toward the preset temperature.
- Subtle tactile press detent: pressing `-` / `+` or mode pills softly shifts shadow elevation from extruded to inset.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, mode presets jump directly to target temperature and color without needle glide animation.

## Imagery
100% pure code Neumorphism CSS shadows, precision inline SVG radial calibration ticks and thermal glow arc, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Tone
Matte porcelain aluminum soft-UI craft, quiet architectural minimalism, smooth continuous thermal color illumination, and precision mechanical tactility.

---
— Prompt by VibeFather · https://vibefather.ai/t/neumorphism-smart-thermostat · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
