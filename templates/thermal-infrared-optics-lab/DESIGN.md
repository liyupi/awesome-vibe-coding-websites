---
name: "Thermal Infrared Optics Lab"
rounded: "none"
colors:
  ultraviolet_obsidian: "#07061A"
  indigo_cold_floor: "#2E1065"
  thermal_magenta: "#C026D3"
  radiant_infrared_orange: "#F97316"
  incandescent_kelvin_yellow: "#FEF08A"
  deep_lab_surface: "#110E2E"
  spectral_ice_ink: "#F4F3FF"
  telemetry_mist: "#B7B3D6"
typography:
  optical_instrument_display: { family: "Chakra Petch", weights: [500, 600, 700] }
  scientific_prose_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  kelvin_telemetry_spectral_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Instrument-calibrated grid inside a max-w-[1280px] centered layout, crisp 1px #2E1065 optical hairlines, 20px–32px lab panel padding, and 68px–92px vertical section rhythm (48px on 390px mobile)."
radius: "Precision optical hardware geometry: clean 8px instrument viewports, 6px control buttons and telemetry wells, sharp 2px Kelvin scale bars, and circular reticle targets (9999px)."
---

# Thermal Infrared Optics Lab — Design System

## Overview
A cutting-edge infrared thermal-imaging optics and materials laboratory showcase for [BRAND] in [LAB_LOCATION]. Anchored on a deep ultraviolet obsidian ground (#07061A) with an authentic false-color thermal ramp (#2E1065 to #C026D3 to #F97316 to #FEF08A), elevated deep-lab panels (#110E2E), and crisp spectral ice text (#F4F3FF), the site centers on a real-time interactive HTML5 Canvas thermal heat-map surface with a calibrated Kelvin scale sidebar where pointer movement and clicks radiate smooth diffusing thermal plumes across architectural silhouettes, switchable Ironbow/Inferno/Arctic palettes persisted in localStorage, a live Material Emissivity & Planck Blackbody Calibration Bench, four infrared optics module blueprints, a Thermal design grammar specimen, and a subtle gesture-gated Web Audio sonar-beep toggle.

- Audience: Infrared imaging labs, photonics engineers, materials science teams, hardware startups, and frontend developers exploring authentic scientific thermal-vision interfaces.
- Tone: Scientific, instrument-grade, luminous, and precise—grounded in Kelvin temperature calibration, LWIR micron bands, emissivity coefficients, and thermal optics engineering with strictly zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Ultraviolet Obsidian** `#07061A` — Primary deep-space thermal camera ground maximizing false-color ramp contrast
- **Indigo Cold Floor** `#2E1065` — Low-Kelvin thermal floor, instrument frame borders, and ambient optical depth
- **Thermal Magenta** `#C026D3` — Mid-spectrum infrared band, active reticle highlights, and secondary control accents
- **Radiant Infrared Orange** `#F97316` — Elevated thermal emission band, primary action buttons, and high-heat curve strokes
- **Incandescent Kelvin Yellow** `#FEF08A` — Peak hotspot emission core, live spot-meter readouts, and calibrated scale apex
- **Deep Lab Surface** `#110E2E` — Elevated optical telemetry cards, calibration workbench panels, and closing footer
- **Spectral Ice Ink** `#F4F3FF` — High-contrast display headlines and primary engineering copy (WCAG AAA on #07061A)
- **Telemetry Mist** `#B7B3D6` — Legible secondary technical annotations, micron wavelength labels, and scale ticks (WCAG AA on #07061A)

## Typography
- **Optical Instrument Display** — Chakra Petch (OFL), weights 500/600/700. Self-host the font files.
- **Scientific Prose & Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Kelvin Telemetry & Spectral Axes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Instrument-calibrated grid inside a max-w-[1280px] centered layout, crisp 1px #2E1065 optical hairlines, 20px–32px lab panel padding, and 68px–92px vertical section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted scientific thermography visuals: real-time HTML5 Canvas 2D thermal-diffusion chamber with architectural silhouettes and calibrated Kelvin scale sidebar, live animated SVG Planck blackbody radiance curve plotter, 4 inline SVG infrared lens/sensor optical schematics, and 3 Thermal design grammar diagrams—zero external imagery or stock photos.

## Shapes
- Border radius: Precision optical hardware geometry: clean 8px instrument viewports, 6px control buttons and telemetry wells, sharp 2px Kelvin scale bars, and circular reticle targets (9999px). (token: `none`)

## Components
- Spectral Reticle & Sonar Audio Header (Sticky 74px instrument bar inside max-w-[1280px]; collapses cleanly on 390px mobile keeping brand icon, title, Sonar Audio toggle, and menu button neatly aligned with zero horizontal overflow.)
- Hero Real-Time Interactive Thermal Heat-Map Chamber (12-column optical workstation (4 cols lab overview & metrics / 8 cols live HTML5 Canvas thermal chamber with integrated calibrated Kelvin scale sidebar and palette controls) inside max-w-[1280px]; stacks cleanly on 390px mobile keeping the interactive canvas + Kelvin bar readable and touch-responsive.)
- Interactive Material Emissivity & Spectral Calibration Bench (12-column lab calibration deck inside a #110E2E instrument container (max-w-[1280px]); collapses cleanly to a stacked single column on 390px mobile.)
- Infrared Optics & Microbolometer Modules (4-column desktop / 2-column tablet / 1-column mobile instrument grid inside max-w-[1280px] with clean inline expandable technical datasheets.)
- Thermal Infrared Design Grammar & Spectral Swatches (3-column dark instrument plates (24px gaps) over a responsive 6-chip horizontal spectrum swatch bar inside max-w-[1280px]; stacks to 1 column on 390px mobile.)
- Spectral Optics Lab Colophon & Footer (3-column technical footer inside max-w-[1280px]; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 2023, 2024, 2025, 2026) or dates anywhere in visible front-end copy, telemetry logs, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No generic cyan-and-purple AI SaaS slop; adhere strictly to authentic scientific thermography false-color ramps (#07061A ground, #2E1065 → #C026D3 → #F97316 → #FEF08A Ironbow ramp) and calibrated Kelvin instrumentation.
- Don't: No low-contrast dark-indigo body text on obsidian; keep all headings and paragraphs in spectral ice #F4F3FF or telemetry mist #B7B3D6 (WCAG AA/AAA on #07061A and #110E2E).
- Don't: No real thermal camera manufacturers, military hardware silhouettes, weapons imagery, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section and the pre-warmed Canvas thermal chamber must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all palettes, materials, optics modules, and lab copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Real-time 60fps 2D heat-diffusion simulation on HTML5 Canvas reacting fluidly to pointer motion and click thermal bursts, degrading gracefully to a sharp calibrated static thermogram under prefers-reduced-motion.
- Crisp 240ms optical instrument transitions (cubic-bezier(0.16, 1, 0.3, 1)) for palette switching (Ironbow, Inferno, Arctic), Planck radiance curve morphing, and spec drawers.
- Subtle optical crosshair tracking and sonar pulse ring when clicking the thermal chamber, paired with optional Web Audio sonar beeps.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted scientific thermography visuals: real-time HTML5 Canvas 2D thermal-diffusion chamber with architectural silhouettes and calibrated Kelvin scale sidebar, live animated SVG Planck blackbody radiance curve plotter, 4 inline SVG infrared lens/sensor optical schematics, and 3 Thermal design grammar diagrams—zero external imagery or stock photos.

## Tone
Scientific, instrument-grade, luminous, and precise—grounded in Kelvin temperature calibration, LWIR micron bands, emissivity coefficients, and thermal optics engineering with strictly zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/thermal-infrared-optics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
