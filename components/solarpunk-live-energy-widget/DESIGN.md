---
name: "Solarpunk Live Energy Widget"
rounded: "full"
colors:
  sunlit_parchment_canvas: "#F7F4EA"
  botanical_cream_card: "#FCFBF5"
  warm_sand_recessed_well: "#EFEAD9"
  parchment_hairline: "#DDD5BF"
  botanical_emerald_primary: "#15614C"
  deep_canopy_ink: "#142923"
  sage_moss_secondary: "#4A645B"
  solar_brass_accent: "#D99B26"
  warm_honey_glow: "#F4DFAD"
  mint_canopy_tint: "#E6F3EE"
typography:
  widget_title_calm_solarpunk_narrative_accents: { family: "Fraunces", weights: [500, 600, 700] }
  node_titles_weather_time_pills_controls_popover_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  live_kw_figures_4_8_kw_92_1_6_kw_carbon_saved_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE serene Solarpunk clean-energy widget over generous #F7F4EA sunlit parchment whitespace. Desktop widget width clamp(520px, 46vw, 620px) with 24px internal padding, balanced top bar (title + carbon-saved emerald pill), generous 220px tall framed SVG power-flow conduit stage connecting all 3 nodes with clear tabular kW metrics, concise 3-stat summary strip, and bottom 3-pill weather/time selector (`High Sun`, `Dappled Cloud`, `Evening Dusk`). Mobile 390x844 spans calc(100vw - 24px) with cleanly scaled SVG conduits, wrapping weather pills (>=44px tap targets), and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "26px organic cream card shell with subtle double-hairline botanical brass/parchment edge; 18px recessed energy-flow diagram frame; 9999px carbon-saved pill, weather/time condition pills, circular node emblems, and corner chrome capsule."
---

# Solarpunk Live Energy Widget — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure sunlit parchment solid canvas (#F7F4EA) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE serene Solarpunk ecological home clean-energy telemetry widget titled '[WIDGET_TITLE]' ('[BRAND] · [SITE_BADGE]') built in botanical emerald (`#15614C`) and sunlit solar brass (`#D99B26`) on warm cream stationery (`#FCFBF5`). Features an animated SVG power-flow arc diagram connecting three sculpted nodes — 'Solar Canopy' (`+4.8 kW`), 'Home Battery' (`92%` with animated circular emerald charge ring), and 'Living Load' (`1.6 kW`) — where flowing energy pulses and directional arrows dynamically rebalance live when clicking the 3 interactive weather/time pills ('High Sun', 'Dappled Cloud', 'Evening Dusk'): High Sun streams surplus brass-emerald energy from Solar Canopy into BOTH Home Battery (`+3.2 kW Charging`) and Living Load (`1.6 kW`); Dappled Cloud balances Solar (`+1.9 kW`) across Living Load (`1.6 kW`) with a soft `+0.3 kW` trickle to Battery (`84%`); Evening Dusk dims Solar (`0.2 kW`) and visibly REVERSES the animated SVG conduit flow from Home Battery (`-1.9 kW Discharging`, `71%`) directly into Living Load (`2.1 kW`). Includes a prominent botanical carbon-saved pill (`18.4 kg [CARBON_LABEL]`) and soft gesture-gated Web Audio organic marimba chime feedback. Mute toggle, Controls popover (Pulse Speed selector, Grid Export Surplus toggle, Reset to High Sun), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Clean-tech founders, smart-home sustainability apps, Solarpunk design-system enthusiasts, and frontend engineers building warm ecological data widgets in React and Tailwind CSS.
- Tone: Sunlit Solarpunk optimism, warm organic botanical craft, heirloom brass instrumentation, and calm readable clean-energy telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Parchment Canvas** `#F7F4EA` — Default uniform 100dvh pure solid studio stage canvas
- **Botanical Cream Card** `#FCFBF5` — Centered organic clean-energy widget card and corner chrome capsule
- **Warm Sand Recessed Well** `#EFEAD9` — Energy diagram subtle inner ground, inactive weather pills, and telemetry wells
- **Parchment Hairline** `#DDD5BF` — 1px architectural card border, inner flow frame border, and fine dividers
- **Botanical Emerald Primary** `#15614C` — Home Battery charge ring, active weather pill fill, carbon-saved ink, and emerald energy conduits (>7.2:1 on cream)
- **Deep Canopy Ink** `#142923` — Fraunces display title, kW tabular numerals, and primary node labels (>14:1 contrast)
- **Sage Moss Secondary** `#4A645B` — Node captions, inactive pill copy, and telemetry metadata (>5.8:1 contrast)
- **Solar Brass Accent** `#D99B26` — Solar Canopy node highlight, sunlit energy conduit strokes, and animated power orbs
- **Warm Honey Glow** `#F4DFAD` — Soft sunlit fill halo inside the Solar Canopy medallion and brass pulse accents
- **Mint Canopy Tint** `#E6F3EE` — Botanical carbon-saved pill background and Home Battery inner aura

## Typography
- **Widget title & calm Solarpunk narrative accents** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Node titles, weather/time pills & Controls popover UI** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Live kW figures (+4.8 kW, 92%, 1.6 kW), carbon saved & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE serene Solarpunk clean-energy widget over generous #F7F4EA sunlit parchment whitespace. Desktop widget width clamp(520px, 46vw, 620px) with 24px internal padding, balanced top bar (title + carbon-saved emerald pill), generous 220px tall framed SVG power-flow conduit stage connecting all 3 nodes with clear tabular kW metrics, concise 3-stat summary strip, and bottom 3-pill weather/time selector (`High Sun`, `Dappled Cloud`, `Evening Dusk`). Mobile 390x844 spans calc(100vw - 24px) with cleanly scaled SVG conduits, wrapping weather pills (>=44px tap targets), and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code Solarpunk botanical-brass animated SVG power-flow conduits, radial battery charge ring, custom minimal sun/leaf/home emblems, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Shapes
- Border radius: 26px organic cream card shell with subtle double-hairline botanical brass/parchment edge; 18px recessed energy-flow diagram frame; 9999px carbon-saved pill, weather/time condition pills, circular node emblems, and corner chrome capsule. (token: `full`)

## Components
- Sunlit Parchment Pure Studio Stage (min-h-[100dvh] w-full bg-[#F7F4EA] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Botanical Telemetry Header & Carbon-Saved Pill (flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#E8E1CE].)
- Animated SVG Power-Flow Conduit Diagram (my-4 rounded-[18px] bg-[#F3EFE2] border border-[#E3DBC5] px-3 py-4 sm:px-5 sm:py-5 overflow-hidden.)
- Interactive Weather & Time Condition Pills (mt-4 flex flex-wrap items-center justify-between gap-2.5 pt-3.5 border-t border-[#E8E1CE].)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, smart-home sidebar, marketing hero copy, or page footer outside the centered Solarpunk Live Energy Widget.
- Don't: Do NOT paint outer botanical frames or dark vignettes touching the viewport perimeter; keep the outer 100dvh studio canvas strictly uniform solid #F7F4EA.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the telemetry widget.
- Don't: Do NOT mention real solar or battery hardware trademarks (no Tesla, Powerwall, Enphase, Sunrun, Nest).
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize gentle organic chimes strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped SVG text or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside SolarpunkEnergyWidget.tsx or the exported Copy TSX snippet.

## Motion
- Continuous SVG energy conduit flow: smooth looping brass (`#D99B26`) and emerald (`#15614C`) power pulses glide along Bezier arcs at velocity proportional to live kW load, reversing physical direction from Battery -> Load under Evening Dusk.
- Live battery ring & tabular morph: switching between High Sun, Dappled Cloud, and Evening Dusk smoothly animates the circular SVG battery arc (92% -> 84% -> 71%) and interpolates kW readouts over 420ms cubic-bezier(0.22, 1, 0.36, 1).
- Weather pill switch chime: 200ms botanical emerald fill transition paired with a soft gesture-gated Web Audio organic marimba tone.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, moving conduit orbs rest as crisp directional arrowheads while live numbers and battery arcs still update cleanly.

## Imagery
100% pure code Solarpunk botanical-brass animated SVG power-flow conduits, radial battery charge ring, custom minimal sun/leaf/home emblems, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Tone
Sunlit Solarpunk optimism, warm organic botanical craft, heirloom brass instrumentation, and calm readable clean-energy telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/solarpunk-live-energy-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
