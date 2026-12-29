---
name: "Analog Seismograph Drum Recorder Lab"
rounded: "full"
colors:
  cast_iron_bench: "#151311"
  anodized_chassis: "#211D19"
  brushed_brass: "#C89A4B"
  burnished_brass_highlight: "#E8C97E"
  archival_drum_paper: "#F5ECDC"
  millimeter_grid_ochre: "#D8B998"
  capillary_crimson_ink: "#B91C1C"
  ivory_engraving: "#EFE7D8"
typography:
  engraved_brass_nameplate_archival_headings: { family: "Playfair Display", weights: [600, 700] }
  control_labels_mercalli_descriptions_guide_notes: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_counters_arrival_deltas_calibration_scales: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Centered instrument chassis max-width 1360px with 20px-28px chassis margins on 1440x900 desktop so the complete brass nameplate, rotating drum hero, and primary rotary dials sit immediately above the fold; compact 12px-16px stacked console bays with >=44px touch targets on 390x844 mobile and zero horizontal overflow."
radius: "Precision machined corners: 4px on recessed cast-iron bays, 8px on outer brass bezel housings, 9999px on circular rotary dials, rivets, and indicator lamps."
---

# Analog Seismograph Drum Recorder Lab — Design System

## Overview
A museum-grade tactile analog rotating-drum seismograph studio crafted for [BRAND] ([MODEL_NO], station [STATION_CODE]), featuring a real-time Canvas2D moving archival-paper ink stylus tracing live damped P-wave, S-wave, and surface-wave tremors, knurled brass rotary dials for gain, damping, drum speed, magnitude, and focal depth, a click-to-trigger micro-quake impulse hammer, an interactive crustal epicenter cross-section, a live Modified Mercalli Intensity ledger, procedural Web Audio mechanical sound synthesis, and offline high-DPI seismogram strip PNG export.

- Audience: Design engineers, tactile UI enthusiasts, earth-science educators, students, and lovers of analog laboratory instrumentation.
- Tone: Museum-grade electromechanical precision, tactile warmth, archival clarity, and scientific authority.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cast-Iron Bench** `#151311` — Primary dark laboratory frame and recessed mechanical surround
- **Anodized Chassis** `#211D19` — Instrument control bays, Mercalli ledger wells, and recessed dial beds
- **Brushed Brass** `#C89A4B` — Primary metallic accent for knurled dials, nameplate plaques, drum end-caps, and bezel frames
- **Burnished Brass Highlight** `#E8C97E` — Specular bevel highlights, engraved tick marks, and active mechanical indicator rings
- **Archival Drum Paper** `#F5ECDC` — Luminous rotating chart-paper drum cylinder surface with cylindrical top/bottom shading
- **Millimeter Grid Ochre** `#D8B998` — Fine 1mm and 5mm ruled timing gridlines printed directly onto the rotating drum canvas
- **Capillary Crimson Ink** `#B91C1C` — Live stylus waveform ink, active recording lamp, bakelite impulse plunger, and peak markers
- **Ivory Engraving** `#EFE7D8` — High-contrast serif headings, engraved panel captions, and tabular telemetry readouts

## Typography
- **Engraved brass nameplate & archival headings** — Playfair Display (OFL), weights 600/700. Self-host the font files.
- **Control labels, Mercalli descriptions & guide notes** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry counters, arrival deltas & calibration scales** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered instrument chassis max-width 1360px with 20px-28px chassis margins on 1440x900 desktop so the complete brass nameplate, rotating drum hero, and primary rotary dials sit immediately above the fold; compact 12px-16px stacked console bays with >=44px touch targets on 390x844 mobile and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn museum instrumentation rendered via HTML5 Canvas2D (rotating archival paper drum, shaded cylindrical gradients, crimson ink capillary trace, and high-DPI PNG exporter), custom SVG knurled brass dials, corner hex screws, galvanometer needles, and crustal fault schematics, plus Lucide icons.

## Shapes
- Border radius: Precision machined corners: 4px on recessed cast-iron bays, 8px on outer brass bezel housings, 9999px on circular rotary dials, rivets, and indicator lamps. (token: `full`)

## Components
- Riveted Brass Nameplate & Console Toolbar (Full-width top cast-iron bezel bar (#1C1814 with 1px #4B3B24 brass pinstripe bottom border) aligning nameplate left, operational jewel center, and tactile action controls right; wraps cleanly into two neat rows on mobile.)
- Hero Rotating-Drum Canvas2D Seismograph Deck (Prominent central 16:7 (desktop) / 16:10 (mobile) arched drum bay flanked by left/right brass end-cap spindles, with a flush riveted 5-column digital-analog telemetry bar docked along the lower lip.)
- Tactile Brass Rotary Dials & Quake Impulse Deck (Two-zone horizontal recessed cast-iron panel (#211D19 with beveled inner shadows): left 7 columns holding the 5-knob brass dial row (responsive 2–3 column grid on mobile), right 5 columns housing the prominent impulse plunger, fault preset pills, and paper-surface toggle.)
- Crustal Cross-Section & Three-Phase Wave Analyzer (Equal 6/6 two-column split on desktop (stacked single-column on mobile), each panel framed in #211D19 recessed steel with brushed-brass corner rivets and crisp hairline borders.)
- Modified Mercalli Intensity Ledger & Recorded Event Log (Left 6 columns scrollable archival Mercalli ledger; right 6 columns recorded event log table with action buttons and live peak summary banner.)
- Calibration Plinth & Keyboard Reference Footer (Full-width bottom plinth strip aligned horizontally with subtle engraved separators, stacking cleanly on mobile.)

## Do's and Don'ts
- Don't: No backend, no external APIs, no remote assets, and no external .mp3 or .wav sound files; all mechanical sounds must be synthesized purely via Web Audio API.
- Don't: Never start Web Audio automatically on page load; unlock AudioContext only after an explicit user click/tap and keep a prominent mute/unmute toggle visible in the top bar at all times.
- Don't: Never load remote fonts from Google Fonts or CDNs; bundle every font locally via @fontsource packages.
- Don't: Do not emit source maps in production builds (build.sourcemap: false) and do not copy src/ into dist/.
- Don't: Never use bare directory links or href='./'; use href='#' for placeholder or credit anchors and button elements for console controls.
- Don't: Never taint the Canvas2D PNG exporter with cross-origin assets; the 'Export Strip PNG' action must genuinely download a crisp, annotated archival seismogram PNG offline in the browser.
- Don't: Never use real geological agencies, real historical earthquake dates, real city disaster reports, or proprietary hardware trademarks.
- Don't: Never include calendar years or specific dates anywhere in the UI, event log, or exported PNG header; use station sequence codes (LOG-0401) and relative elapsed counters (T+00:14.2).
- Don't: Never mention VibeFather anywhere inside the instrument UI or exported seismogram strip (except the optional [CREDIT] footer link if enabled).
- Don't: Never wrap the instrument in a fake phone bezel or hide default elements behind clip-path scroll reveals; the full rotating drum must be alive and visible immediately on load.

## Motion
- 60fps Canvas2D rotating-drum paper scroll with continuous damped-harmonic stylus deflection and subtle specular glint along rotating brass end-cap teeth.
- Physical tactile spring detents (cubic-bezier(0.34, 1.56, 0.64, 1)) on the bakelite impulse plunger press, mechanical toggle levers, and rotary dial snapping.
- Subtle radial seismic shockwave ring on click-to-trigger drum strikes and expanding P/S wavefront arcs in the crustal cross-section, gracefully stepping down under prefers-reduced-motion.

## Imagery
100% code-drawn museum instrumentation rendered via HTML5 Canvas2D (rotating archival paper drum, shaded cylindrical gradients, crimson ink capillary trace, and high-DPI PNG exporter), custom SVG knurled brass dials, corner hex screws, galvanometer needles, and crustal fault schematics, plus Lucide icons.

## Tone
Museum-grade electromechanical precision, tactile warmth, archival clarity, and scientific authority.

---
— Prompt by VibeFather · https://vibefather.ai/t/analog-seismograph-drum-recorder-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
