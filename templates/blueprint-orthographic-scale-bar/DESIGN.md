---
name: "Blueprint Orthographic Scale Bar"
rounded: "full"
colors:
  cyanotype_prussian_blue: "#0A2540"
  deep_drafting_plate: "#0D2E50"
  recessed_grid_well: "#081E35"
  chalk_drafting_white: "#F0F7FF"
  cyanotype_line_mist: "#9CC2E5"
  blueprint_hairline_grid: "#1E4B78"
  drafting_mint_cyan: "#5EEAD4"
  caliper_amber_callout: "#FBBF24"
typography:
  drafting_plate_title_primary_span_numbers: { family: "Space Grotesk", weights: [500, 600, 700] }
  unit_toggle_quick_bay_labels_controls_ui: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  orthographic_ratios_1_20_1_250_tabular_mm_ft_dimensions_grid_bubbles_tsx_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE crisp rectangular architectural blueprint scale-bar & floorplan caliper plate over generous #0A2540 cyanotype Prussian blue breathing room. Desktop widget width clamp(600px, 56vw, 760px) with 22px internal drafting margin, double-hairline architectural outer border with corner crop marks, 220px tall precision floorplan viewport, 68px graduated graphical scale ruler bar directly below, and compact bottom bay-snap/telemetry footer. Mobile 390x844 scales smoothly to calc(100vw - 24px) with crisp responsive header wrapping, touch-friendly 44px caliper grip, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "2px razor-crisp architectural drafting plate corners with precision corner crop hairlines; 2px orthographic ratio & unit toggle cells; 9999px bottom-right corner chrome capsule."
---

# Blueprint Orthographic Scale Bar — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure cyanotype Prussian blue solid canvas (#0A2540) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE crisp 1px chalk-white architectural drafting scale-bar & live caliper measurement widget framed cleanly inside a technical blueprint plate. Features selectable orthographic scale ratio pills ('1:20', '1:50', '1:100', '1:250'), a Metric/Imperial ('mm / ft') primary unit toggle, an original 1px vector architectural pavilion floorplan over a calibrated grid contained strictly inside the plate, an interactive pointer-draggable white vertical caliper cursor sliding smoothly across the floorplan and graduated scale ruler to update live dual-unit tabular span dimensions (opening directly at '4,200 mm · 13.78 ft' at default 1:50 scale), plus quick landmark snap buttons ('Entry Bay', 'Gallery Span', 'Full Axis') and crisp mechanical drafting click Web Audio. Mute toggle, Controls popover (Grid Snap Increment, Show Structural Dimensions overlay toggle, Blueprint Grid Contrast, Reset Caliper), and copyable shadcn/Tailwind + React TypeScript Code drawer sit inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Architectural studios, CAD/BIM web tool developers, engineering teams, and design engineers building authentic blueprint measurement controls and technical scale rulers in React and Tailwind CSS.
- Tone: Cyanotype Prussian blue precision, crisp 1px chalk drafting clarity, orthographic engineering discipline, and tactile mechanical accuracy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cyanotype Prussian Blue** `#0A2540` — Uniform 100dvh pure solid blueprint studio stage canvas
- **Deep Drafting Plate** `#0D2E50` — Framed architectural blueprint widget interior plate surface
- **Recessed Grid Well** `#081E35` — Floorplan drawing viewport and scale bar recessed track
- **Chalk Drafting White** `#F0F7FF` — 1px architectural walls, draggable white caliper cursor, primary tabular dimensions (>12.5:1 contrast)
- **Cyanotype Line Mist** `#9CC2E5` — Secondary scale graduations, grid bubble labels, and subtle inactive ratio pills (>6.8:1 contrast)
- **Blueprint Hairline Grid** `#1E4B78` — 1px interior orthographic coordinate subdivisions strictly inside the drafting plate
- **Drafting Mint Cyan** `#5EEAD4` — Active caliper span highlight line, active ratio indicator dot, and live snap marker
- **Caliper Amber Callout** `#FBBF24` — Optional datum origin tick and precision zero-axis crosshairs

## Typography
- **Drafting plate title & primary span numbers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Unit toggle, quick bay labels & controls UI** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Orthographic ratios (1:20-1:250), tabular mm/ft dimensions, grid bubbles & TSX code** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE crisp rectangular architectural blueprint scale-bar & floorplan caliper plate over generous #0A2540 cyanotype Prussian blue breathing room. Desktop widget width clamp(600px, 56vw, 760px) with 22px internal drafting margin, double-hairline architectural outer border with corner crop marks, 220px tall precision floorplan viewport, 68px graduated graphical scale ruler bar directly below, and compact bottom bay-snap/telemetry footer. Mobile 390x844 scales smoothly to calc(100vw - 24px) with crisp responsive header wrapping, touch-friendly 44px caliper grip, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure inline SVG 1px orthographic pavilion floorplan, architectural door swings, column grid bubbles, graduated graphical scale bar, drafting dimension arrows, and Lucide vector icons — zero external images or CDN links.

## Shapes
- Border radius: 2px razor-crisp architectural drafting plate corners with precision corner crop hairlines; 2px orthographic ratio & unit toggle cells; 9999px bottom-right corner chrome capsule. (token: `full`)

## Components
- Cyanotype Prussian Blue Studio Stage (min-h-[100dvh] w-full bg-[#0A2540] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Drafting Header, Orthographic Ratios & Unit Toggle (flex flex-col gap-3 pb-4 border-b border-[#F0F7FF]/20.)
- Interactive Architectural Floorplan & White Caliper Viewport (relative my-4 h-[210px] sm:h-[228px] w-full border border-[#F0F7FF]/28 bg-[#081E35] overflow-hidden select-none touch-none cursor-ew-resize.)
- Graduated Orthographic Scale Bar & Quick Bay Snaps (flex flex-col gap-3 pt-1.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, CAD application shell, marketing hero copy, sidebar, or page footer outside the centered Blueprint Orthographic Scale Bar plate.
- Don't: Do NOT draw full-viewport grid lines or ambient corner vignettes on the outer 100dvh canvas; keep the outer viewport strictly uniform solid #0A2540 and confine all grid lines inside the framed drafting plate.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the drafting plate or sheet stamp.
- Don't: Do NOT use real CAD software trademarks (no AutoCAD, Revit, Rhino, SketchUp, ArchiCAD) or copyrighted architectural plans.
- Don't: Do NOT load external images, audio files, or CDN fonts; build all floorplan vectors in inline SVG and mechanical clicks via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT ship broken unit math: verify 4,200 mm equals 13.78 ft (mm / 304.8) across all ratios and zero horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside BlueprintScaleWidget.tsx or the exported Copy TSX snippet.

## Motion
- Live caliper slide: zero-latency 60fps pointer tracking across both the floorplan canvas and scale ruler with smooth animated span extension arrow and crisp tabular dimension updates.
- Scale ratio recalibration: 260ms cubic-bezier(0.22, 1, 0.36, 1) graduation bar tick interpolation and highlight pulse when switching between 1:20, 1:50, 1:100, and 1:250.
- Quick landmark snap glide: clicking structural bay buttons ('Entry Bay', 'Gallery Span', 'Full Axis') glides the caliper cursor cleanly to exact architectural gridlines over 280ms.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, caliper snaps and ratio ticks update instantaneously with full crisp legibility.

## Imagery
100% pure inline SVG 1px orthographic pavilion floorplan, architectural door swings, column grid bubbles, graduated graphical scale bar, drafting dimension arrows, and Lucide vector icons — zero external images or CDN links.

## Tone
Cyanotype Prussian blue precision, crisp 1px chalk drafting clarity, orthographic engineering discipline, and tactile mechanical accuracy.

---
— Prompt by VibeFather · https://vibefather.ai/t/blueprint-orthographic-scale-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
