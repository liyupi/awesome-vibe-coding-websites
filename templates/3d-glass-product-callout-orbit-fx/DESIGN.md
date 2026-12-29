---
name: "3D Glass Product Callout Orbit FX"
rounded: "full"
colors:
  warm_drafting_paper: "#F4F1E8"
  drafting_hairline: "#DCD6C6"
  blueprint_ink: "#161614"
  frosted_vellum_glass: "#FAF8F2"
  brushed_titanium: "#9CA4B0"
  signal_vermilion: "#D94E28"
  optical_sapphire: "#2E68C8"
  warm_brass: "#C59B52"
typography:
  editorial_display: { family: "Instrument Serif", weights: [400] }
  technical_ui_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_timecode_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100svh motion studio where the live deterministic stage occupies 90%+ of viewport area with zero surrounding marketing chrome; responsive safe framing insets (6% desktop, 16px horizontal minimum on 390px mobile) guarantee all orbiting callout cards and leader lines remain completely uncropped across 1440x900 desktop and 390x844 mobile."
radius: "14px chamfered frosted-glass callout cards, 999px lock-on reticle rings and compact bottom-right floating studio transport/action pills, 18px collapsible Controls/Export/Code popovers."
---

# 3D Glass Product Callout Orbit FX — Design System

## Overview
A full-viewport 60fps deterministic motion studio occupying 85%+ of the viewport, staging an original 3D floating sculptural product core with three orbiting translucent glass technical callout pins, animated elbow leader lines, glowing pointer beams, and tabular telemetry counters over an editorial warm-paper stark drafting grid (#F4F1E8) with true alpha-transparent toggle. Includes Play/Pause, interactive timeline scrubber, synthesized Web Audio synth sweeps, live copy and accent customization, watermark-free 60fps WebM and 2x PNG export, and tabbed Web / HyperFrames / Remotion code export tucked into a compact floating bottom-right control bar.

- Audience: Motion designers, industrial product studios, hardware founders, and creative developers producing sharp technical callout product reels.
- Tone: Editorial Swiss industrial specification, warm architectural paper precision, crisp kinetic clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Drafting Paper** `#F4F1E8` — Primary solid editorial studio background behind the stark technical grid.
- **Drafting Hairline** `#DCD6C6` — 1px architectural coordinate grid, perimeter metric ticks, and crosshair registration marks.
- **Blueprint Ink** `#161614` — High-contrast editorial serif title, crisp callout borders, leader strokes, and primary telemetry numerals.
- **Frosted Vellum Glass** `#FAF8F2` — Translucent frosted glass surface for orbiting technical callout cards with subtle specular top bevel.
- **Brushed Titanium** `#9CA4B0` — Metallic 3D shading base for the floating chamfered outer gimbal ring and machined core housing.
- **Signal Vermilion** `#D94E28` — Signature active lock-on target reticle, glowing leader pointer beam pulse, and live telemetry accent.
- **Optical Sapphire** `#2E68C8` — Deep refractive blue center prism sphere, inner caustic glow, and optical lens reflection edge.
- **Warm Brass** `#C59B52` — Precision micro-index calibration pins, equatorial caliper ring, and subtle specular glint.

## Typography
- **Editorial Display** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Technical UI Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry & Timecode Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100svh motion studio where the live deterministic stage occupies 90%+ of viewport area with zero surrounding marketing chrome; responsive safe framing insets (6% desktop, 16px horizontal minimum on 390px mobile) guarantee all orbiting callout cards and leader lines remain completely uncropped across 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic code-drawn 3D-projected vector and shaded Canvas craftsmanship: multi-layer brushed titanium gimbal torus with 36 CNC ticks, counter-rotating 8-blade matte charcoal aperture iris, faceted refractive sapphire center sphere with rotating caustic highlights, warm brass equatorial caliper ring, soft levitation contact shadow, and stark architectural drafting grid with corner registration crosshairs. Zero external images, zero commercial hardware silhouettes.

## Shapes
- Border radius: 14px chamfered frosted-glass callout cards, 999px lock-on reticle rings and compact bottom-right floating studio transport/action pills, 18px collapsible Controls/Export/Code popovers. (token: `full`)

## Components
- Full-Viewport 60fps Deterministic 3D Orbit Motion Stage (Fixed full-viewport container `fixed inset-0 w-screen h-svh overflow-hidden flex items-center justify-center` containing the responsive high-DPI `<canvas>` sized to cover the entire stage (or framed cleanly at 16:9 / 1:1 / 9:16 when an explicit export aspect preset is selected in Controls).)
- Compact Bottom-Right Studio Transport, Controls, Export & Code Chrome (Floating bottom-right bar `fixed bottom-4 right-4 left-4 sm:left-auto z-40` with `data-vf-stage-chrome`, flex-wrap/compact single-row glass pill on desktop and clean 2-row micro-stack on 390px mobile with zero horizontal overflow; collapsible popover drawers positioned `fixed bottom-[72px] right-4` with `max-w-[min(420px,calc(100vw-32px))]` (or `min(560px, calc(100vw - 32px))` for Code) and `max-h-[70vh] overflow-y-auto`.)

## Do's and Don'ts
- Don't: Never imitate recognizable commercial smartphones, headphones, spatial headsets, laptops, or camera bodies—the floating 3D object must remain an original abstract sculptural optical/acoustic monolith.
- Don't: Never place permanent marketing hero sections, top navigation bars, sidebars, or visible page footers outside the compact bottom-right floating studio bar; place the [CREDIT] link strictly inside the collapsible Controls drawer.
- Don't: Always place the attribute data-vf-stage-chrome on the fixed bottom-right floating transport/Controls/Export/Code wrapper so thumbnail and hover-video capture stays 100% pure.
- Don't: Never leave the canvas blank or faded out during t=0.0s–1.5s; ensure a vividly composed, high-contrast hero frame with the sculptural core and locked-on callout pin is immediately visible at t=0.8s–1.5s.
- Don't: Never allow callout cards, leader lines, or telemetry text to clip off-screen on 390x844 mobile viewports.
- Don't: Never display any calendar year or date anywhere in the drafting sheet telemetry, HUD, or UI.
- Don't: Never mention any competitor names or real hardware brands anywhere in copy, code, or tabs.
- Don't: No backend, no external APIs, no CDN scripts or remote fonts, no source maps in dist/, and zero console errors on desktop 1440x900 and mobile 390x844.

## Motion
- Seamless 8.0-second 60fps deterministic orbital loop driven purely by renderAt(t): hero composition is already fully staged and sharply legible by t=0.8s–1.5s, sweeping smoothly across Hotspot 01 (t=0.7s–2.6s), Hotspot 02 (t=2.6s–5.0s), Hotspot 03 (t=5.0s–7.1s), and an all-three-pins synchronized editorial overview (t=7.1s–8.0s) that wraps seamlessly back to t=0.0s.
- Orbital 3D perspective camera glides on continuous periodic trigonometric curves (smooth azimuth sweep, gentle elevation breath, slight harmonic levitation) while projecting exact 3D surface anchor coordinates for each callout pin.
- Active hotspot lock-on choreographs a 320ms expanding Signal Vermilion concentric reticle, progressive orthogonal elbow leader line draw-in, traveling luminous pointer beam pulse along the leader path, frosted-glass card specular sheen lift, and ticking tabular-nums telemetry reveal.
- Optional Web Audio API synthesizes a refined low-pass harmonic synth sweep + subtle crystal lock-on ping synchronized to hotspot transitions (muted until enabled by user click).

## Imagery
100% deterministic code-drawn 3D-projected vector and shaded Canvas craftsmanship: multi-layer brushed titanium gimbal torus with 36 CNC ticks, counter-rotating 8-blade matte charcoal aperture iris, faceted refractive sapphire center sphere with rotating caustic highlights, warm brass equatorial caliper ring, soft levitation contact shadow, and stark architectural drafting grid with corner registration crosshairs. Zero external images, zero commercial hardware silhouettes.

## Tone
Editorial Swiss industrial specification, warm architectural paper precision, crisp kinetic clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-glass-product-callout-orbit-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
