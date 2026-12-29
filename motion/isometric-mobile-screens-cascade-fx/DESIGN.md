---
name: "Isometric Mobile Screens Cascade FX"
rounded: "full"
colors:
  frosted_daylight_mist: "#F2F6FC"
  optical_slab_glass: "#FFFFFF"
  luminous_cobalt_mesh: "#2563EB"
  electric_mint_yield: "#10B981"
  prism_violet_mesh: "#7C3AED"
  specular_cyan_beam: "#06B6D4"
  deep_slate_ink: "#0F172A"
  graphite_micro_label: "#475569"
  luminous_midnight_stage: "#080D1A"
typography:
  brand_lockup_screen_headlines: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  micro_ui_labels_studio_drawer: { family: "Inter", weights: [400, 500, 600] }
  balances_metrics_timecode_code: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The diagonal isometric 6-screen mobile UI cascade and crisp floating brand lockup occupy 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin. On narrow 390x844 mobile or 9:16 vertical mode, the brand lockup centers cleanly at the top while the isometric 6-screen cascade scales proportionally beneath with generous clearance above the floating control pill and zero clipping."
radius: "22px frameless beveled optical glass mobile screen slabs (no commercial phone notches or hardware buttons), 12px internal UI cards, 9999px status pills and bottom-right control pill, 16px collapsible Studio drawer."
---

# Isometric Mobile Screens Cascade FX — Design System

## Overview
A pure studio-stage 60fps frosted-daylight & luminous-fintech motion studio rendering a sleek diagonal isometric wall of 6 floating beveled-glass mobile app UI screens cascading smoothly into staggered 3D depth formation with live procedural micro-animations, a sweeping diagonal optical specular rim light, synthesized Web Audio cascade foley, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and Web / HyperFrames / Remotion code snippets.

- Audience: Mobile app founders, fintech product teams, motion designers, and creative agencies crafting crisp multi-screen app launch trailers and showcase reels.
- Tone: Frosted daylight optical glass meets luminous fintech precision: layered translucent bevel slabs, radiant mesh light blooms, crisp tabular micro-UI craft, and fluid sweeping rim optics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Mist** `#F2F6FC` — Default airy frosted-daylight studio backdrop layered with soft luminous fintech mesh blooms
- **Optical Slab Glass** `#FFFFFF` — Crisp frosted screen faces and beveled glass rim highlights across all 6 floating mobile tiles
- **Luminous Cobalt Mesh** `#2563EB` — Primary fintech accent hue, active sparkline curve, virtual card glow, and primary chart segments
- **Electric Mint Yield** `#10B981` — Positive [METRIC_DELTA] pill, transfer confirmation ring, and ascending vault progress bars
- **Prism Violet Mesh** `#7C3AED` — Secondary luminous atmospheric mesh bloom and holographic gradient shimmer on the virtual reserve card
- **Specular Cyan Beam** `#06B6D4` — Sweeping diagonal optical rim light band gliding smoothly across the 6-screen isometric grid
- **Deep Slate Ink** `#0F172A` — Crisp [BRAND] lockup, primary numeric readouts, and screen section headings
- **Graphite Micro Label** `#475569` — Subtle chart captions, supporting [HERO_SUBTITLE], and control icons
- **Luminous Midnight Stage** `#080D1A` — Optional dark luminous-fintech stage backdrop preset for dark launch trailers

## Typography
- **Brand Lockup & Screen Headlines** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Micro UI Labels & Studio Drawer** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Balances, Metrics, Timecode & Code** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The diagonal isometric 6-screen mobile UI cascade and crisp floating brand lockup occupy 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin. On narrow 390x844 mobile or 9:16 vertical mode, the brand lockup centers cleanly at the top while the isometric 6-screen cascade scales proportionally beneath with generous clearance above the floating control pill and zero clipping.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D isometric glass & fintech UI art: soft frosted-daylight radial mesh blooms (#2563EB, #7C3AED, #06B6D4, #10B981 at delicate atmospheric opacity), 6 extruded beveled optical-glass UI screen slabs in clean isometric affine projection with grounded shadows, 6 distinct crisp procedural mobile fintech interfaces, and a smooth diagonal specular rim light sweep. Zero external images and zero recognizable commercial phone hardware silhouettes or notches.

## Shapes
- Border radius: 22px frameless beveled optical glass mobile screen slabs (no commercial phone notches or hardware buttons), 12px internal UI cards, 9999px status pills and bottom-right control pill, 16px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Isometric Mobile Cascade Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Responsive canvas scales smoothly across 16:9 (default), 1:1, and 9:16 with aspect-aware isometric camera framing so all 6 diagonal screens and the brand lockup remain unclipped, crisp, and well-proportioned on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp translucent hairline border and zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not draw recognizable commercial smartphone hardware silhouettes, branded display notches, pill cutouts, side buttons, or real banking/payment brand logos.
- Don't: Do not display any calendar dates, years, or dated timestamps anywhere on the canvas, mobile screen mockups, or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); drive isometric depth breathing, chart curves, heatmap pulses, and specular rim sweeps deterministically from t so scrubbing and WebM capture stay frame-identical.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped isometric screens, overlapping lockup text, or clipped drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user gesture; start muted by default with an obvious unmute toggle in the floating pill.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 8.0 seconds. Initial live playback begins at t = 2.45s (all 6 isometric glass mobile screens already settled into crisp staggered diagonal depth formation with active live UI micro-animations and the radiant diagonal specular rim light gliding smoothly across the wall so t = 0.8s–1.5s screenshots immediately capture the full signature showcase frame). When prefers-reduced-motion is active, render cleanly at t = 4.35s.
- Staggered isometric cascade entrance (0.0s to 1.85s): six beveled floating glass mobile UI tiles glide diagonally down into a 3x2 staggered isometric depth wall with spring-damped vertical drop, crisp extruded frosted slab edges, and grounded soft ambient drop shadows expanding beneath each tile.
- Live procedural micro-UI choreography (1.85s to 7.15s): all 6 screens animate synchronously and deterministically—Screen 1 sweeps a luminous spline balance chart and ticks up to [PRIMARY_METRIC]; Screen 2 arcs a multi-color spending ring; Screen 3 sweeps a holographic prism sheen across a virtual reserve card; Screen 4 pulses an instant FX transfer confirmation ring; Screen 5 smoothly fills three savings vault progress tracks; Screen 6 ripples subtle yield highlights across a 4x3 allocation heatmap.
- Sweeping diagonal optical rim light (2.0s to 6.8s): a calibrated luminous cyan-white specular light ribbon glides diagonally across the entire tilted 6-screen grid twice per cycle, catching each beveled glass edge with crisp rim brightening and gentle 3D depth breathing.
- Seamless loop reset (7.15s to 8.0s): screens ease gently back with a subtle elevation lift and clean opacity bridge before restarting seamlessly at t = 0.0s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D isometric glass & fintech UI art: soft frosted-daylight radial mesh blooms (#2563EB, #7C3AED, #06B6D4, #10B981 at delicate atmospheric opacity), 6 extruded beveled optical-glass UI screen slabs in clean isometric affine projection with grounded shadows, 6 distinct crisp procedural mobile fintech interfaces, and a smooth diagonal specular rim light sweep. Zero external images and zero recognizable commercial phone hardware silhouettes or notches.

## Tone
Frosted daylight optical glass meets luminous fintech precision: layered translucent bevel slabs, radiant mesh light blooms, crisp tabular micro-UI craft, and fluid sweeping rim optics.

---
— Prompt by VibeFather · https://vibefather.ai/t/isometric-mobile-screens-cascade-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
