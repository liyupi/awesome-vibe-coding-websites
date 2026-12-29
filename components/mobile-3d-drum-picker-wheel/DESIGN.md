---
name: "Mobile 3D Drum Picker Wheel"
rounded: "full"
colors:
  studio_daylight_backdrop: "#F5F6F8"
  frosted_chassis_surface: "#FFFFFF"
  recessed_drum_bay: "#F1F3F7"
  anodized_slate_chassis: "#151922"
  machined_lens_highlight: "#E8ECF2"
  signal_terracotta_orange: "#EA580C"
  electric_cobalt: "#2563EB"
  emerald_latch: "#10B981"
  graphite_ink: "#0F172A"
  brushed_pewter: "#64748B"
typography:
  ui_labels_day_column: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  tabular_drum_numerals_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[366px] picker chassis fits 390px mobile with 0px overflow. Chassis internal padding 16px, compact top readout bar 48px, column-label micro strip 24px, 3D cylindrical wheel bay height 236px with centered 44px machined selection lens bar and 3 balanced columns (grid-cols-[1.35fr_0.9fr_0.9fr])."
radius: "Outer picker chassis 28px (rounded-[28px]), recessed wheel bay 20px (rounded-[20px]), machined center lens bar 14px (rounded-[14px]), Confirm action pill 9999px, floating Controls & Code bar 9999px, collapsible drawer cards 20px."
---

# Mobile 3D Drum Picker Wheel — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile 3D Drum Picker Wheel centered on a solid frosted-daylight studio backdrop (#F5F6F8). Three synchronized inertial scroll-wheel columns (Day / Hour / Minute, plus an optional Hr / Min / Sec timer dial mode) curve convincingly in real CSS 3D cylindrical rotateX space behind soft edge-fade masks and a precision-machined center selection lens bar with crisp tabular numerals, pointer drag + mouse wheel + keyboard navigation, and authentic Web Audio mechanical detent ticks. All playground controls, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile web developers, and tactile interface builders crafting precision scheduling and numerical picker controls.
- Tone: Industrial precision, frosted daylight clarity, tactile machined restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Daylight Backdrop** `#F5F6F8` — Pure uniform zero-chrome studio stage background across the full viewport
- **Frosted Chassis Surface** `#FFFFFF` — Machined frosted daylight outer picker housing (rgba(255,255,255,0.92)) with crisp top specular rim
- **Recessed Drum Bay** `#F1F3F7` — Slightly recessed inner wheel chamber providing physical depth behind the rotating 3D cylinders
- **Anodized Slate Chassis** `#151922` — Optional dark anodized housing finish selectable from the Controls drawer
- **Machined Lens Highlight** `#E8ECF2` — Centered 44px translucent selection lens band with metallic hairline rules framing the active row
- **Signal Terracotta Orange** `#EA580C` — Industrial indicator accent ([ACCENT_HEX]) for left/right lens hairline pips, focused column cue, and tactile dot details
- **Electric Cobalt** `#2563EB` — Secondary accent option for Confirm hover highlight and alternate indicator swatch
- **Emerald Latch** `#10B981` — Confirmed-state pulse badge and checkmark feedback when the user clicks [CONFIRM_LABEL]
- **Graphite Ink** `#0F172A` — Crisp high-contrast centered active drum numerals and primary header readout
- **Brushed Pewter** `#64748B` — Secondary off-axis curved drum items, column headers (DAY / HR / MIN), and side tick marks

## Typography
- **UI Labels & Day Column** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Tabular Drum Numerals & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[366px] picker chassis fits 390px mobile with 0px overflow. Chassis internal padding 16px, compact top readout bar 48px, column-label micro strip 24px, 3D cylindrical wheel bay height 236px with centered 44px machined selection lens bar and 3 balanced columns (grid-cols-[1.35fr_0.9fr_0.9fr]).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-crafted industrial surfaces: layered translucent glass lens highlights, subtle SVG side calibration ruler ticks, crisp hairline specular dividers, and razor-sharp tabular typography. Zero photographs, zero remote assets, zero fake smartphone frames.

## Shapes
- Border radius: Outer picker chassis 28px (rounded-[28px]), recessed wheel bay 20px (rounded-[20px]), machined center lens bar 14px (rounded-[14px]), Confirm action pill 9999px, floating Controls & Code bar 9999px, collapsible drawer cards 20px. (token: `full`)

## Components
- Pure Studio Stage & 3D Cylindrical Drum Picker Wheel (Full-viewport min-h-screen w-full bg-[#F5F6F8] flex items-center justify-center px-3 sm:px-6 py-6 overflow-x-hidden. Centered picker chassis w-full max-w-[366px] rounded-[28px] p-4 border border-slate-900/[0.08] shadow-[0_24px_56px_-14px_rgba(15,23,42,0.12),0_4px_12px_-2px_rgba(15,23,42,0.05)] select-none. Inner recessed wheel bay h-[236px] rounded-[20px] relative overflow-hidden grid grid-cols-[1.35fr_0.9fr_0.9fr] items-center px-3, overlaid with pointer-events-none top/bottom cylindrical gradient fade masks and the centered 44px machined selection lens bar. Guarantees 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed wrapper div at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full frosted pill; collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(328px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px horizontal overflow on 390px mobile. Clicking outside or pressing Escape closes the active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero headlines, descriptive copy blocks, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone hardware frame, device bezel, dynamic island, status bar clock, or proprietary mobile OS branding.
- Don't: Never include calendar dates, month names, day-of-month numbers, or calendar years anywhere in drum wheel rows, live readout, or UI copy; stick strictly to timeless weekday/relative slots (Today, Tomorrow, Mon..Sun) and hours/minutes/seconds.
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the studio canvas.
- Don't: No backend, no external APIs, no CDN scripts or stylesheets, no remote fonts, and no external audio files; synthesize all mechanical detent ticks locally via Web Audio API only after first user gesture.
- Don't: No competitor names or third-party commercial brand names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the 3D drum picker renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion by disabling inertial coasting and spin animations while maintaining crisp instant stepping and full cylindrical readability.

## Motion
- True CSS 3D cylindrical geometry: each wheel column uses perspective: 960px and transform-style: preserve-3d; every visible item within +/-4 steps of the continuous fractional scroll offset renders at rotateX(delta * -22deg) translateZ(108px) with smooth cosine-weighted opacity (1.0 at center -> 0.16 at edges) and subtle scale attenuation, plus backface-visibility: hidden.
- Inertial flywheel physics: pointer drag tracks instantaneous pixel velocity, launches into exponential momentum coasting on release (friction tunable via Crisp Click / Heavy Flywheel / Silk Glide), applies elastic rubber-band resistance past min/max bounds, and locks onto exact integer detents via a damped spring solver.
- Every integer index boundary crossing fires a subtle precision mechanical detent tick via Web Audio API and gently pulses the side industrial indicator pip.
- Clicking Confirm ([CONFIRM_LABEL]) triggers a crisp 180ms press detent and morphs the button label to an emerald '#10B981' check pill ('Confirmed') with a subtle double-click latch chime for 1.6s before cleanly resetting.
- Under prefers-reduced-motion: reduce, inertial coasting and spin-demo animations snap cleanly to exact integer detents while preserving full 3D curvature and full drag/wheel/keyboard usability.

## Imagery
100% precision code-crafted industrial surfaces: layered translucent glass lens highlights, subtle SVG side calibration ruler ticks, crisp hairline specular dividers, and razor-sharp tabular typography. Zero photographs, zero remote assets, zero fake smartphone frames.

## Tone
Industrial precision, frosted daylight clarity, tactile machined restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-3d-drum-picker-wheel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
