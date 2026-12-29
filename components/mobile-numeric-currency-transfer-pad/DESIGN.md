---
name: "Mobile Numeric Currency Transfer Pad"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  machined_carbon: "#111319"
  graphite_keycap: "#191C26"
  hairline_steel: "#272C3B"
  volt_lime: "#C8FF2E"
  signal_cyan: "#38BDF8"
  crimson_overlimit: "#FF4D6D"
  glacier_white: "#F8FAFC"
  muted_pewter: "#8B94A7"
typography:
  oversized_rolling_currency_display_ui_labels: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  tabular_keycaps_balances_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Transfer pad container max-w-[396px] w-full, internal padding 20px, keypad grid 3 columns with 10px gap and >= 54px touch-friendly keycap height."
radius: "Transfer pad chassis 30px (rounded-[30px]), numeric keycaps 18px, quick preset chips full pill (9999px), slide-to-send rail and draggable thumb full pill (9999px), corner Controls/Code pill full pill (9999px)."
---

# Mobile Numeric Currency Transfer Pad — Design System

## Overview
A standalone, zero-chrome dark fintech mobile currency transfer numeric keypad component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features massive auto-scaling rolling currency digits with spring character entry, additive quick-amount chips (+25, +100, Max), a tactile 3x4 numeric keypad with radial ripples and Web Audio ticks, real-time balance overflow validation shake, and a draggable volt-lime slide-to-send confirmation pill.

- Audience: Fintech product designers, mobile web engineers, and design-system teams building high-trust payment entry flows.
- Tone: High-precision, kinetic, tactile, confident, and distraction-free.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090A0E` — Pure zero-chrome dark studio stage backdrop
- **Machined Carbon** `#111319` — Standalone transfer pad card body with subtle inner rim lighting
- **Graphite Keycap** `#191C26` — Elevated keypad button and preset chip rest surface
- **Hairline Steel** `#272C3B` — 1px precision borders separating keycaps, balance pill, and slider well
- **Volt Lime** `#C8FF2E` — Primary fintech action accent for slide-to-send thumb, fill trail, and confirmed badge
- **Signal Cyan** `#38BDF8` — Secondary precision telemetry accent for recipient badge and live balance indicator
- **Crimson Overlimit** `#FF4D6D` — Balance-exceeded error highlight, shake ring, and insufficient-funds indicator
- **Glacier White** `#F8FAFC` — Oversized currency digits and high-contrast keycap numerals
- **Muted Pewter** `#8B94A7` — Secondary handle copy, balance label, and disabled hints

## Typography
- **Oversized rolling currency display & UI labels** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Tabular keycaps, balances & code drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Transfer pad container max-w-[396px] w-full, internal padding 20px, keypad grid 3 columns with 10px gap and >= 54px touch-friendly keycap height.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn dark fintech UI craft with precision inner specular gradients, subtle radial glow behind active slider, crisp Lucide vector icons, and animated SVG confirmation checkmark. Zero raster images or external files.

## Shapes
- Border radius: Transfer pad chassis 30px (rounded-[30px]), numeric keycaps 18px, quick preset chips full pill (9999px), slide-to-send rail and draggable thumb full pill (9999px), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) holding ONLY the standalone transfer pad centered at realistic mobile scale (max-w-[396px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Recipient Strip & Rolling Currency Readout (Vertical stack inside the upper chassis with fixed min-height (96px) for the rolling readout so font-size auto-scaling across 1 to 9 characters causes zero vertical reflow.)
- Quick Presets, Tactile Keypad & Slide-to-Send Pill (Presets in a 4-column flex/grid strip (36px pill height), 3x4 keypad with 10px gap and 54px button height (58px on desktop), and 58px-tall slide-to-send pill at the chassis base.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark glass popover drawers (w-[336px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered transfer pad.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the obsidian canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, or status bar around the component.
- Don't: Do NOT mention any real fintech, payment, banking, OS, or competitor brand names anywhere in copy, comments, or code.
- Don't: Do NOT show any calendar dates or years anywhere on the frontend UI.
- Don't: Do NOT load external fonts, remote scripts, remote audio files, or network APIs — synthesize all sounds locally with the Web Audio API and bundle all fonts via Fontsource.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Each currency digit enters from +18px Y with opacity 0 -> 1 and exits to -14px Y via Motion spring (stiffness 520, damping 34, mass 0.65) while container font size smoothly scales between 62px and 38px based on string length
- Keypad buttons compress on pointer down (scale 0.94, 90ms) and radiate a crisp 320ms circular Volt Lime / translucent ripple from the exact tap point
- Exceeding [AVAILABLE_BALANCE] triggers a 360ms damped horizontal spring shake (keyframes 0, -10, 10, -7, 7, -3, 0 px) on the currency readout paired with a Crimson Overlimit (#FF4D6D) border pulse
- Slide-to-send thumb glides along the pill rail with progressive Volt Lime trail fill, magnetically snaps back with spring rebound if released below 82%, or morphs seamlessly (280ms spring) into a confirmed check receipt banner upon crossing threshold
- All animations honor prefers-reduced-motion by disabling shakes/slides in favor of crisp instant opacity and color states

## Imagery
100% pure code-drawn dark fintech UI craft with precision inner specular gradients, subtle radial glow behind active slider, crisp Lucide vector icons, and animated SVG confirmation checkmark. Zero raster images or external files.

## Tone
High-precision, kinetic, tactile, confident, and distraction-free.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-numeric-currency-transfer-pad · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
