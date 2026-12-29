---
name: "Bauhaus Modular Switch & Meter"
rounded: "none"
colors:
  warm_drafting_ivory: "#F5F2EA"
  drafting_plate_white: "#FCFBF7"
  pitch_bauhaus_ink: "#111111"
  graphite_technical_gray: "#4B4842"
  warm_stone_slot: "#E4DFD3"
  bauhaus_primary_crimson: "#D62828"
  bauhaus_primary_cobalt: "#1D4ED8"
  bauhaus_primary_ochre: "#EAB308"
  crimson_tint_plate: "#FDECEC"
  cobalt_tint_plate: "#EDF2FE"
typography:
  module_heading_channel_titles_bold_uppercase_display_geometry: { family: "Space Grotesk", weights: [500, 600, 700] }
  dbfs_telemetry_channel_indices_trim_controls_tsx_code_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE Bauhaus switchboard card over abundant #F5F2EA warm drafting paper whitespace. Desktop card width clamp(500px, 44vw, 590px) with 2px solid #111111 internal grid rules, 20px header cell padding, 3 equal vertical switch columns (min-height 210px) with 16px internal padding, 16-segment horizontal output meter band (padding 20px), and >=44px touch targets on every lever and trim trigger. Mobile 390x844 spans calc(100vw - 24px) with compact 3-column switch cells (0px horizontal overflow). Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "Strict 0px border radius on outer switchboard plate, internal grid cells, vertical lever tracks, square/triangle caps, meter segments, trim keys, and corner chrome bar; pure 9999px circle reserved exclusively for Channel 01's Bauhaus geometric disc cap and miniature signal status dots."
---

# Bauhaus Modular Switch & Meter — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm drafting ivory solid canvas (#F5F2EA) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sharp 0px-radius Bauhaus functionalist modular audio/signal switchboard card divided by bold 2px pitch-black (#111111) rules and grounded by a hard 6px offset black print shadow. Features three primary-color mechanical lever switch channels — Crimson (#D62828) with a Circle cap ([CH_A_LABEL], ON by default), Cobalt (#1D4ED8) with a Square cap ([CH_B_LABEL], ON by default), and Ochre (#EAB308) with an Equilateral Triangle cap ([CH_C_LABEL], OFF by default) — wired to a live 60fps 16-segment geometric output meter with peak-hold indicator, live dBFS readout, Master Trim selector (-6 dB / 0 dB / +3 dB), and crisp gesture-gated Web Audio mechanical snap ticks. Mute toggle, Controls popover (signal waveform mode, meter ballistics, reset), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, audio web developers, and creative technologists building tactile Bauhaus-inspired controls, modular panels, and expressive interactive UI components.
- Tone: Bauhaus geometric functionalism, sharp 0px print precision, bold primary-color discipline, and crisp analog relay tactility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Drafting Ivory** `#F5F2EA` — Default uniform 100dvh pure solid studio stage canvas
- **Drafting Plate White** `#FCFBF7` — Switchboard interior cells, inactive lever tracks, and corner chrome pill surface
- **Pitch Bauhaus Ink** `#111111` — 2px structural grid rules, hard 6px offset shadow, primary headings, and nominal meter bars (>16:1 contrast)
- **Graphite Technical Gray** `#4B4842` — Secondary channel subtitles, scale markings, and inactive trim labels (>7.5:1 contrast)
- **Warm Stone Slot** `#E4DFD3` — Recessed vertical lever track wells and unlit meter segments
- **Bauhaus Primary Crimson** `#D62828` — Channel 01 circle lever cap, active crimson signal lamp, and peak-overload meter segments
- **Bauhaus Primary Cobalt** `#1D4ED8` — Channel 02 square lever cap, active cobalt status indicator, and mid-band meter segments
- **Bauhaus Primary Ochre** `#EAB308` — Channel 03 triangle lever cap, high-headroom meter segments, and active trim highlight
- **Crimson Tint Plate** `#FDECEC` — Subtle flat cell fill when Channel 01 crimson bus is engaged
- **Cobalt Tint Plate** `#EDF2FE` — Subtle flat cell fill when Channel 02 cobalt bus is engaged

## Typography
- **Module heading, channel titles & bold uppercase display geometry** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **dBFS telemetry, channel indices, trim controls & TSX code drawer** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE Bauhaus switchboard card over abundant #F5F2EA warm drafting paper whitespace. Desktop card width clamp(500px, 44vw, 590px) with 2px solid #111111 internal grid rules, 20px header cell padding, 3 equal vertical switch columns (min-height 210px) with 16px internal padding, 16-segment horizontal output meter band (padding 20px), and >=44px touch targets on every lever and trim trigger. Mobile 390x844 spans calc(100vw - 24px) with compact 3-column switch cells (0px horizontal overflow). Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code Bauhaus geometric primitives (CSS circle/square, crisp SVG equilateral triangle cap, sharp segmented meter bars) and Lucide vector icons for corner chrome — zero raster photos or external URLs.

## Shapes
- Border radius: Strict 0px border radius on outer switchboard plate, internal grid cells, vertical lever tracks, square/triangle caps, meter segments, trim keys, and corner chrome bar; pure 9999px circle reserved exclusively for Channel 01's Bauhaus geometric disc cap and miniature signal status dots. (token: `none`)

## Components
- Warm Drafting Ivory Studio Stage (min-h-[100dvh] w-full bg-[#F5F2EA] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Asymmetric Bauhaus Header & Live Bus Counter (grid grid-cols-[1fr_auto] border-b-2 border-[#111111] bg-[#FCFBF7].)
- Three Primary Geometric Lever Switch Channels (grid grid-cols-3 divide-x-2 divide-[#111111] border-b-2 border-[#111111].)
- Real-Time Segmented Geometric Output Meter & Trim Bar (p-4 sm:p-5 bg-[#FCFBF7] flex flex-col gap-3.5.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered Bauhaus switchboard card.
- Don't: Do NOT paint viewport-wide radial gradients, textured noise edges, or dark vignettes touching the perimeter of the #F5F2EA warm drafting ivory stage; keep the outer viewport strictly uniform solid #F5F2EA.
- Don't: Do NOT round the card frame, channel dividers, or meter bars (strict 0px Bauhaus corners; circular shape is reserved strictly for Channel 01's geometric cap and tiny indicator dots).
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy or code comments.
- Don't: Do NOT use real audio hardware trademarks, synthesizer brand names, or recognizable commercial chassis silhouettes.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize mechanical snaps purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped controls or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside BauhausModularSwitchMeter.tsx or the exported Copy TSX snippet.

## Motion
- Mechanical lever travel: 180ms cubic-bezier(0.22, 1, 0.36, 1) vertical snap along calibrated track with crisp tactile detent and instant 2px border contrast flip.
- Live segmented output meter: 60fps requestAnimationFrame multi-oscillator envelope summing engaged channel harmonics with smooth exponential release and trailing peak-hold block.
- Master trim & mute response: immediate 140ms gain scaling with crisp flat color inversion on active trim key.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, lever positions update instantly and the meter displays deterministic static nominal bar height for the currently engaged channels.

## Imagery
100% pure code Bauhaus geometric primitives (CSS circle/square, crisp SVG equilateral triangle cap, sharp segmented meter bars) and Lucide vector icons for corner chrome — zero raster photos or external URLs.

## Tone
Bauhaus geometric functionalism, sharp 0px print precision, bold primary-color discipline, and crisp analog relay tactility.

---
— Prompt by VibeFather · https://vibefather.ai/t/bauhaus-modular-switch-meter · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
