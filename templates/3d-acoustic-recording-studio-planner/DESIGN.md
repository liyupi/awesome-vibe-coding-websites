---
name: "3D Acoustic Recording Studio Planner"
rounded: "full"
colors:
  anechoic_charcoal: "#0A0C0F"
  rack_slate: "#13171D"
  brushed_gunmetal: "#262D38"
  console_ivory: "#EAECEF"
  acoustic_muted: "#8B94A3"
  analog_vu_amber: "#F59E0B"
  oscilloscope_emerald: "#10B981"
  acoustic_cedar: "#B87A4B"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_configuration_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  rt60_frequencies_db_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1380px with 24px desktop / 16px mobile horizontal padding. Compact 64px sticky mastering-rack navbar above the hero 3D room planner; content bands below separated by 84px desktop / 56px mobile rhythm and crisp 1px #262D38 dividers."
radius: "Industrial console precision: 14px on primary 3D studio stage and analyzer decks, 10px on nested control cards and hardware cutaways, 8px on switches and CTA buttons, and 9999px pills solely for compact calibration badges and camera presets."
---

# 3D Acoustic Recording Studio Planner — Design System

## Overview
Build an interactive Three.js 3D music production and mastering room acoustic treatment simulator and kit storefront for [BRAND]. Visitors configure room dimensions and click or toggle [BASS_TRAP_SERIES] corner bass traps, side early-reflection broadband panels, [CLOUD_SERIES] suspended ceiling clouds, [DIFFUSER_SERIES] wood slatted QRD diffusers, and calibrated nearfield monitor geometry inside a 3D studio control room while watching live simulated RT60 decay curves, axial room-mode frequency response, optional Web Audio API impulse auditioning, and an itemized acoustic kit cart update in real time.

- Audience: Music producers, mixing and mastering engineers, podcast studio builders, and acoustic hardware brands needing a high-conversion interactive room configurator.
- Tone: Industrial, calibrated, tactile, and deeply technical—like a boutique mastering studio rack paired with an architectural acoustics laboratory.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anechoic Charcoal** `#0A0C0F` — Primary mastering-room dark page canvas and studio background
- **Rack Slate** `#13171D` — Elevated acoustic calibration dock, spectrum analyzer panels, and kit checkout cards
- **Brushed Gunmetal** `#262D38` — Crisp 1px console borders, frequency gridlines, and structural module frames
- **Console Ivory** `#EAECEF` — High-contrast primary display headings and calibrated numeric readouts
- **Acoustic Muted** `#8B94A3` — Secondary engineering descriptions, axis units (Hz, dB, ms), and spec metadata
- **Analog VU Amber** `#F59E0B` — Signature industrial hero accent for active treatment zone highlights, bass-energy meters, and primary conversion CTAs
- **Oscilloscope Emerald** `#10B981` — Secondary calibration hero accent for treated RT60 target curve, Mastering Pass status badge, and acoustic ray paths
- **Acoustic Cedar** `#B87A4B` — Architectural studio timber highlight echoing CNC slatted diffusers and hardwood floors

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Configuration Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **RT60, Frequencies, dB & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1380px with 24px desktop / 16px mobile horizontal padding. Compact 64px sticky mastering-rack navbar above the hero 3D room planner; content bands below separated by 84px desktop / 56px mobile rhythm and crisp 1px #262D38 dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn visuals: a sunlit-warm-accented dark Three.js cutaway recording control room with procedural CanvasTextures (breathable acoustic fabric weave, slatted walnut/oak timber grain, studio hardwood floor planks, crisp console VU metering screen), scientific SVG RT60 & modal response plots, and technical SVG panel cross-section cutaways. Zero external photos or audio files.

## Shapes
- Border radius: Industrial console precision: 14px on primary 3D studio stage and analyzer decks, 10px on nested control cards and hardware cutaways, 8px on switches and CTA buttons, and 9999px pills solely for compact calibration badges and camera presets. (token: `full`)

## Components
- Sticky Mastering-Console Header (Sticky 64px dark frosted bar (rgba(10,12,15,0.88) + backdrop-blur-md) with 1px #262D38 bottom border.)
- Hero 3D Studio Control Room Planner Stage (12-column responsive workbench (7 cols 3D cutaway room min-h-[580px] + 5 cols acoustic calibration dock on lg/xl; cleanly stacked on mobile with 380px 3D viewport height, safe scroll margins, and >= 40px touch controls).)
- Live RT60 Decay & Room-Mode Frequency Response Analyzer (Two-column 50/50 instrumentation grid on desktop inside Rack Slate (#13171D) panels framed by 1px #262D38 borders; clean 1-column stack on mobile with responsive SVG viewBox scaling.)
- Acoustic Module Engineering & Absorption Matrix (2x2 desktop engineering grid (1-column mobile) with crisp 1px #262D38 borders and monospaced NRC badges.)
- Acoustic Treatment Kit Manifest, Checkout Modal & Studio FAQ (12-column split (7 cols kit manifest + 5 cols accordion FAQ; clean 1-column stack on mobile with wrapped manifest specs and zero horizontal overflow).)
- Grounded Industrial Acoustic Lab Footer (Full-width footer below a 1px #262D38 divider structured in 4 desktop columns (1 column on mobile).)

## Do's and Don'ts
- Don't: No backend code, API calls, external network requests, external audio files, remote fonts, or CDN links; synthesize the optional impulse clapper purely via Web Audio API and bundle all fonts and textures locally.
- Don't: Never mention real monitor, acoustic panel, or console brand names (no Genelec, Adam Audio, Yamaha, GIK Acoustics, Auralex, Focal, Neumann, KRK, Vicoustic, SSL, Neve, Sonarworks, etc.) and never mimic rounded die-cast commercial monitor silhouettes.
- Don't: Never display calendar dates, copyright years, or specific years (such as 2024, 2025, 2026) anywhere in the UI, room reports, or footer.
- Don't: Do not emit source maps in production (build.sourcemap: false); configure Vite base: './' and keep dist/ under 20 MB.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile; keep SVG charts, modal tables, and kit rows responsive and ensure mobile scrolling moves smoothly past the 3D canvas.
- Don't: Never hide sections with opacity: 0 or clip-path gated on IntersectionObserver; all sections must be visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather or any competitor anywhere in the site except the optional [CREDIT] footer link.
- Don't: Centralize all editable copy, acoustic coefficients, SKUs, prices, presets, and FAQs in src/content.ts and record all open-source libraries and fonts in ASSETS.md.

## Motion
- Smooth damped Three.js camera transitions between Engineer POV, Isometric Cutaway, Top Plan, Rear Diffuser, and Reset views with floor-clamped OrbitControls.
- Crisp 220ms spring-scaled placement animation when toggling corner bass traps, side absorption panels, overhead clouds, or rear timber diffusers directly inside the 3D room.
- Smooth real-time SVG path morphing on both the Octave-Band RT60 decay curve and Axial Room-Mode frequency response spectrum whenever room dimensions or acoustic zones change.
- Subtle pulsing acoustic reflection ray dashes when Show Reflection Rays is active, respecting prefers-reduced-motion to freeze idle dash flow and keep instant crisp states.

## Imagery
100% procedural code-drawn visuals: a sunlit-warm-accented dark Three.js cutaway recording control room with procedural CanvasTextures (breathable acoustic fabric weave, slatted walnut/oak timber grain, studio hardwood floor planks, crisp console VU metering screen), scientific SVG RT60 & modal response plots, and technical SVG panel cross-section cutaways. Zero external photos or audio files.

## Tone
Industrial, calibrated, tactile, and deeply technical—like a boutique mastering studio rack paired with an architectural acoustics laboratory.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-acoustic-recording-studio-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
