---
name: "Scroll-Driven Acoustic Earbuds Launch"
rounded: "full"
colors:
  daylight_alabaster: "#F4F5F7"
  frosted_glass_surface: "#FFFFFF"
  machined_graphite_ink: "#101318"
  precision_slate_muted: "#525C6B"
  acoustic_chamber_charcoal: "#0B0D11"
  chamber_telemetry_surface: "#151922"
  chamber_chalk_ink: "#F2F4F8"
  signal_copper: "#D95D39"
  acoustic_cobalt: "#2563EB"
typography:
  display_headings_and_giant_hardware_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_ui_controls_and_feature_descriptions: { family: "Inter", weights: [400, 500, 600] }
  acoustic_telemetry_db_readouts_frequencies_and_spec_matrix_values: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Generous architectural rhythm using a 1280px max-width container with 24px mobile / 48px desktop horizontal padding, 96px–136px vertical section breathing room, and disciplined 1px hairline dividers separating technical modules."
radius: "Machined industrial precision: 2px micro-bevels on spec matrices and telemetry badges, 12px–16px soft radii on frosted cards and studio viewports, and 9999px pill controls for CTAs and audio mode toggles."
---

# Scroll-Driven Acoustic Earbuds Launch — Design System

## Overview
A flagship scroll-driven industrial hardware product launch website for [BRAND] introducing [PRODUCT_NAME], an original spatial acoustic earbud system with a faceted chamfered housing and anodized titanium charging monolith. Combines a bright frosted-daylight hero, a deep studio-charcoal sticky Three.js exploded 3D cutaway, a live procedural Web Audio API Active Noise Cancellation lab, an interactive frequency response curve explorer, a live PBR finish switcher, an engineering spec matrix, and a slide-over reservation drawer.

- Audience: Discerning audiophiles, industrial design enthusiasts, sound engineers, and hardware early adopters evaluating precision wearable audio gear.
- Tone: Confident, measured, precision-engineered industrial minimalism with transparent technical telemetry and zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Alabaster** `#F4F5F7` — Primary frosted daylight background for hero, finish gallery, and specification sections
- **Frosted Glass Surface** `#FFFFFF` — Elevated translucent cards, navigation bar, and technical drawers with 1px #D8DEE6 hairline borders
- **Machined Graphite Ink** `#101318` — High-contrast display typography and body ink on daylight surfaces
- **Precision Slate Muted** `#525C6B` — Secondary engineering captions, labels, and tabular footnotes on daylight surfaces
- **Acoustic Chamber Charcoal** `#0B0D11` — Deep anechoic dark chamber stage for the sticky 3D exploded cutaway and Web Audio ANC lab
- **Chamber Telemetry Surface** `#151922` — Instrument control cards, FFT housing, and chapter indicators inside dark chamber sections
- **Chamber Chalk Ink** `#F2F4F8` — Primary text and telemetry figures on dark acoustic chamber surfaces
- **Signal Copper** `#D95D39` — Signature hardware accent for planar copper coil highlights, primary Reserve CTA, active frequency curve, and acoustic wavefronts
- **Acoustic Cobalt** `#2563EB` — Secondary precision accent for inverted ANC phase-cancellation wave, telemetry indicators, and interactive active states

## Typography
- **Display headings and giant hardware numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, UI controls, and feature descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Acoustic telemetry, dB readouts, frequencies, and spec matrix values** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous architectural rhythm using a 1280px max-width container with 24px mobile / 48px desktop horizontal padding, 96px–136px vertical section breathing room, and disciplined 1px hairline dividers separating technical modules.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js PBR hardware geometry illuminated by a local RoomEnvironment specular dome, bespoke precision SVG technical blueprints and acoustic waveforms, and real-time HTML5 Canvas FFT visualizers. Zero third-party photographs, zero copyrighted silhouettes, and zero external URLs.

## Shapes
- Border radius: Machined industrial precision: 2px micro-bevels on spec matrices and telemetry badges, 12px–16px soft radii on frosted cards and studio viewports, and 9999px pill controls for CTAs and audio mode toggles. (token: `full`)

## Components
- Frosted Industrial Navigation Bar (Full-width sticky/fixed frosted bar (bg-white/75 backdrop-blur-xl border-b border-[#D8DEE6]) that smoothly adapts contrast to dark translucent charcoal (#0B0D11/80 with #242A36 border) while scrolling across the dark acoustic chamber sections.)
- Frosted Daylight 3D Hardware Hero (12-column asymmetric split above the fold (min-h-[820px] on 1440x900 desktop: 5 columns authoritative typography and CTAs on the left, 7 columns luminous studio-lit Three.js hardware showcase framed with delicate daylight architectural hairline ticks and copper/cobalt optical specular gradient accents on the right; stacked cleanly on 390px mobile with the 3D showcase immediately visible in the first viewport).)
- Scroll-Driven Sticky 3D Exploded Cutaway (Dark Acoustic Chamber) (Two-column scrollytelling stage inside a tall scroll runway (~380vh on desktop, items-start grid with ZERO overflow: hidden on any ancestor—use overflow-x: clip only on outer page shell). Left/Right split on desktop: 7-column sticky Three.js viewport (position: sticky; top: 64px; height: calc(100vh - 64px)) displaying live scroll progress bar, active layer callout badges, and explode percentage readout (0%–100%); 5-column scrolling narrative track with 4 spaced frosted dark telemetry cards (#151922/90) containing engineering callouts and tabular specs. On mobile (< 1024px), a sticky top 3D stage (height: 44vh; top: 60px) stays visible while concise chapter cards scroll underneath.)
- Interactive Active Noise Cancellation Live Web Audio Lab (Centered 1280px engineering console inside a bordered #151922 studio instrument enclosure with a top environment/audio control header, a wide 2-to-1 split pairing the real-time dual-wave & FFT canvas visualizer on the left (8 cols) with tactile mode selectors, depth slider, and live dB telemetry stack on the right (4 cols).)
- Acoustic Frequency Response Curve Explorer (12-column frosted daylight instrument card (#FFFFFF with #D8DEE6 hairline border): 8 columns high-precision interactive SVG logarithmic response curve with dashed reference target line and filled copper/cobalt variance bands; 4 columns preset pills, 5 vertical EQ faders, and live acoustic metrics.)
- Anodized Finish Colorway Configurator (Balanced 12-column frosted daylight gallery with a wide interactive 3D studio turntable viewport on the left (7 cols, including subtle 'Drag to Orbit' micro-pill and angle presets: Hero / Profile / Monolith) and finish swatches, material dossier, and primary Reserve action on the right (5 cols).)

## Do's and Don'ts
- Don't: Do not reference or imitate any real consumer electronics or audio hardware brand names, trademarks, model numbers, or recognizable stemmed earbud silhouettes.
- Don't: Do not display any copyright years, calendar launch dates, or release dates anywhere on the frontend UI.
- Don't: Do not apply overflow: hidden or overflow-x: hidden to html, body, #root, or any ancestor element containing position: sticky sections; always use overflow-x: clip so the sticky 3D cutaway remains pinned while scrolling on desktop and mobile.
- Don't: Do not load external scripts, CDN stylesheets, Google Fonts links, external HDRI textures, remote images, or external MP3/WAV audio files; every visual, 3D environment, font, and Web Audio soundscape must be 100% local and self-contained.
- Don't: Do not hide elements with opacity: 0 or clip-path: inset(0 0 100% 0) waiting on IntersectionObserver triggers; keep every section visible by default and let scroll motion enhance it.
- Don't: Do not auto-play Web Audio before an explicit user click gesture; keep the visual spectrum running live in preview mode until the user activates audio.
- Don't: Do not emit source maps in dist/ or use absolute root asset paths; configure Vite with base: './' and build.sourcemap: false.
- Don't: Do not include any backend API calls, real payment gateways, or mentions of VibeFather or competitors anywhere in the site copy or metadata (except the optional [CREDIT] footer slot).

## Motion
- Continuous scroll-linked Three.js axial explosion and camera dolly across 4 sticky narrative chapters with damped lerp interpolation
- Pointer-responsive subtle 3D parallax tilt on the daylight hero hardware stage and interactive drag-to-orbit on the finish turntable
- Real-time 60fps HTML5 Canvas waveform superposition and 32-band FFT analyzer inside the Web Audio ANC simulator
- Spring-damped SVG cubic spline morphing when switching acoustic frequency response presets or dragging EQ sliders
- Crisp frosted-surface slide-over drawer transitions (260ms cubic-bezier(0.22, 1, 0.36, 1)) with full prefers-reduced-motion fallbacks

## Imagery
100% procedural Three.js PBR hardware geometry illuminated by a local RoomEnvironment specular dome, bespoke precision SVG technical blueprints and acoustic waveforms, and real-time HTML5 Canvas FFT visualizers. Zero third-party photographs, zero copyrighted silhouettes, and zero external URLs.

## Tone
Confident, measured, precision-engineered industrial minimalism with transparent technical telemetry and zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/scroll-driven-acoustic-earbuds-launch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
