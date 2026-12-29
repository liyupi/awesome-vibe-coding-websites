---
name: "Mobile Circular Workout Activity Rings"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  telemetry_carbon: "#11131A"
  recessed_track_well: "#1A1E2B"
  hairline_graphite: "#262B3B"
  crimson_kinetic: "#FF3B6B"
  volt_lime: "#C8FF2E"
  electric_cyan: "#22D3EE"
  glacier_white: "#F8FAFC"
  telemetry_slate: "#8A94A8"
typography:
  card_header_ring_labels_central_readout: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  tabular_ring_ratios_percentages_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Component card max-w-[408px] w-full, internal padding 20px, 232px SVG ring centerpiece centered above 3 stacked 10px-gapped metric scrub rows."
radius: "Card chassis 28px (rounded-[28px]), metric breakdown rows 16px, slider thumbs and tracks full pill (9999px), status and boost pills full pill (9999px), corner Controls/Code pill full pill (9999px)."
---

# Mobile Circular Workout Activity Rings — Design System

## Overview
A standalone, zero-chrome dark mobile triple concentric workout activity rings component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features three luminous gradient SVG rings ([OUTER_METRIC], [MIDDLE_METRIC], [INNER_METRIC]) with glowing rounded endcaps and overdrive overlap depth, spring sweep entrance animation, interactive ring focus inspection, live metric breakdown rows with smooth scrub sliders and +15% quick boost pills, optional Web Audio closure chimes, and a floating bottom-right Controls & Code corner pill.

- Audience: Health-tech product designers, fitness app engineers, and data-visualization builders creating tactile dark-mode mobile progress rings.
- Tone: Athletic, luminous, engineered, precision-focused, and energizing.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090A0E` — Pure zero-chrome dark studio stage backdrop
- **Telemetry Carbon** `#11131A` — Standalone activity rings card chassis with subtle machined border
- **Recessed Track Well** `#1A1E2B` — Inactive concentric ring backdrop rails and interactive metric row cards
- **Hairline Graphite** `#262B3B` — 1px precision card dividers, slider rails, and badge borders
- **Crimson Kinetic** `#FF3B6B` — Outer ring gradient primary stroke, glowing endcap, and Burn metric accent
- **Volt Lime** `#C8FF2E` — Middle ring gradient primary stroke, Tempo metric accent, and goal-closed glow
- **Electric Cyan** `#22D3EE` — Inner ring gradient primary stroke, Stride metric accent, and active highlight
- **Glacier White** `#F8FAFC` — Central composite percentage readout and crisp tabular numerals
- **Telemetry Slate** `#8A94A8` — Target denominators, ring captions, and subtle control hints

## Typography
- **Card header, ring labels & central readout** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Tabular ring ratios, percentages & code drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Component card max-w-[408px] w-full, internal padding 20px, 232px SVG ring centerpiece centered above 3 stacked 10px-gapped metric scrub rows.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn multi-layer SVG concentric gradient rings with luminous filter glow, directional start markers, shadowed multi-lap endcaps for 100%+ overdrive, crisp Lucide icons, and zero raster images or external files.

## Shapes
- Border radius: Card chassis 28px (rounded-[28px]), metric breakdown rows 16px, slider thumbs and tracks full pill (9999px), status and boost pills full pill (9999px), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the standalone workout rings card (max-w-[408px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Triple Concentric Luminous SVG Rings Hub (Square 232px centered SVG stage with generous breathing space inside the upper card half, interactive pointer hit-areas on each ring, and centered tabular readout overlay.)
- Interactive Metric Breakdown & Ring Scrub Sliders (3 vertically stacked compact rows (gap 10px, rounded-2xl, padding 12px 14px) with >= 36px touch-friendly slider tracks and clean alignment on 390px mobile.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark glass popover drawers (w-[336px] Controls, w-[460px] Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, dashboard sidebar, top navigation bar, marketing paragraph, or visible page footer outside the centered activity rings card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the obsidian canvas; place the optional [CREDIT] link exclusively inside the Controls drawer footer.
- Don't: Do NOT draw a smartwatch bezel, watch crown, wrist strap, or phone hardware frame around the component.
- Don't: Do NOT mention any real wearable, smartphone, OS, or fitness brand names or competitor names anywhere in copy or code.
- Don't: Do NOT display any calendar dates, weekday calendars, or years anywhere on the frontend UI.
- Don't: Do NOT load external fonts, remote scripts, remote audio files, or external network requests — synthesize sounds locally with the Web Audio API and bundle fonts via Fontsource.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- On mount and Replay Sweep, all three concentric SVG ring strokes sweep smoothly clockwise from 0% to their active values (88%, 74%, 92%) staggered by 90ms using Motion spring physics (stiffness 120, damping 20, mass 0.9)
- Dragging any ring scrub slider updates the corresponding SVG arc angle, glowing rounded endcap coordinates, and central percentage at 60fps with crisp spring damping
- Hovering or clicking any ring arc or metric breakdown row smoothly highlights that ring (opacity 1.0, subtle outer glow intensify) while softening sibling rings to 0.38 opacity and crossfading the central hub to that ring's exact readout
- Crossing the 100% goal threshold on any ring triggers a 420ms radial glow pulse around that ring's endcap, swaps its percentage chip to a glowing check state, and plays a soft ascending Web Audio chime when sound is enabled
- All motion respects prefers-reduced-motion by rendering ring arcs immediately at target values without entrance sweeps or pulse bursts

## Imagery
100% pure code-drawn multi-layer SVG concentric gradient rings with luminous filter glow, directional start markers, shadowed multi-lap endcaps for 100%+ overdrive, crisp Lucide icons, and zero raster images or external files.

## Tone
Athletic, luminous, engineered, precision-focused, and energizing.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-circular-workout-activity-rings · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
