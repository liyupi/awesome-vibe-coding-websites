---
name: "Magnetic Spotlight Grid Reveal FX"
rounded: "none"
colors:
  carbon_obsidian: "#050608"
  hairline_slate: "#1C232E"
  titanium_white: "#F5F7FA"
  signal_vermilion: "#FF521B"
  ice_telemetry: "#38BDF8"
  graphite_muted: "#6B778C"
typography:
  architectural_display_headline: { family: "Space Grotesk", weights: [500, 600, 700] }
  grid_coordinates_telemetry: { family: "IBM Plex Mono", weights: [400, 500, 600] }
  drawer_ui_labels: { family: "Inter", weights: [400, 500, 600] }
spacing: "Zero-margin 100vw x 100vh full-bleed stage canvas with 48px crosshair grid pitch on desktop (36px on mobile < 640px). Major structural grid lines every 4 cells. Bottom-right floating chrome pill inset 16px from viewport edges."
radius: "Sharp architectural geometry on stage (0px–2px precision corners on reticles and coordinate brackets); 9999px floating corner pill; 14px popover drawers."
---

# Magnetic Spotlight Grid Reveal FX — Design System

## Overview
A pure full-viewport 100vw x 100vh stark architectural spotlight motion stage for [BRAND], where a volumetric flashlight beam glides across a precision crosshair matrix, magnetically attracting intersection nodes and illuminating hidden technical vector blueprints, live coordinate telemetry, and display typography ([HEADLINE]) with deterministic 60fps patrol via window.__vfRenderAt(t), interactive cursor tracking, click shockwaves, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Developer-tool founders, creative engineers, technical product designers, and motion directors seeking a stark Swiss-technical interactive hero backdrop or 60fps reveal loop.
- Tone: Stark Swiss-technical architectural instrumentation—pitch carbon obsidian, razor hairline geometry, luminous vermilion-and-ice beacons, zero decorative fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Obsidian** `#050608` — Primary full-viewport stark architectural canvas
- **Hairline Slate** `#1C232E` — Baseline crosshair matrix ticks and recessed blueprint outlines
- **Titanium White** `#F5F7FA` — Full-intensity illuminated headline typography and beam focal core
- **Signal Vermilion** `#FF521B` — High-visibility magnetic lock beacons, active reticle brackets, and shockwave edge
- **Ice Telemetry** `#38BDF8` — Secondary optical beam rim, illuminated circuit traces, and coordinate callouts
- **Graphite Muted** `#6B778C` — Ambient dimly etched typography outside the spotlight beam

## Typography
- **Architectural Display Headline** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Grid Coordinates & Telemetry** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.
- **Drawer UI Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Zero-margin 100vw x 100vh full-bleed stage canvas with 48px crosshair grid pitch on desktop (36px on mobile < 640px). Major structural grid lines every 4 cells. Bottom-right floating chrome pill inset 16px from viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D architectural crosshair matrix, hidden isometric vector schematics, concentric azimuth rings, dynamic radial volumetric beam falloff, and magnetic particle beacons. Zero external images.

## Shapes
- Border radius: Sharp architectural geometry on stage (0px–2px precision corners on reticles and coordinate brackets); 9999px floating corner pill; 14px popover drawers. (token: `none`)

## Components
- Full-Bleed Magnetic Crosshair Matrix Stage (Fixed 100vw x 100vh canvas scaled cleanly to devicePixelRatio with overflow: hidden; responsive grid pitch and fluid typography scaling so both 1440x900 desktop and 390x844 mobile maintain crisp hierarchy and clear spotlight framing.)
- Four Stark-Grid Palettes & Unified Canvas Exporter (Single unified renderFrame(ctx, w, h, t, config) pipeline powers both live display and offscreen high-DPI exports.)
- Floating Studio Chrome Pill & Drawers (Fixed bottom-4 right-4 z-50 wrapper carrying data-vf-stage-chrome; compact single-popover layout never overflowing 390px mobile viewports.)

## Do's and Don'ts
- Don't: No permanent navigation headers, sidebars, marketing paragraphs, card grids, or footers outside the pure 100vw x 100vh spotlight matrix stage.
- Don't: Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Don't: Never open on an almost-black or empty canvas before mouse hover; at t=0 the autonomous spotlight must dramatically illuminate the central headline, blueprints, and magnetic beacons.
- Don't: No real brand names, no third-party spotlight UI kit source code, no calendar dates or years, and no emoji icons.
- Don't: No backend, no external API requests, no CDN fonts or scripts, no external images, no source maps in dist/, and zero console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never mention VibeFather inside the demo UI or generated code snippets.
- Don't: Respect prefers-reduced-motion and keep dist/ under 20 MB.

## Motion
- Deterministic 8.0-second seamless patrol path: smooth figure-eight Lissajous sweep across the central focal typography and four surrounding architectural blueprint landmarks, starting right at t=0 illuminating the central focal headline and two signal beacons so frame zero is dramatic and unmistakable.
- Spring-clamped magnetic grid deflection: every crosshair intersection inside the spotlight radius displaces smoothly up to 11px toward the beam focal point with crisp radial falloff, glowing crosshair arms, and snapping lock brackets around nearby landmark nodes.
- Interactive pointer handoff: moving the cursor or touching the canvas transfers the spotlight smoothly to pointer coordinates via critically damped spring follow; clicking or tapping emits an expanding 900ms radial shockwave ring that ripples magnetic deflection outward across the matrix.
- Live coordinate reticle HUD drawn directly onto the canvas next to the spotlight core showing real-time normalized grid coordinates (X / Y) and magnetic field flux percentage.
- Respects prefers-reduced-motion by parking the spotlight in a poised luminous center-left focal illumination while keeping pointer tracking, click shockwaves, scrubbing, and export active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D architectural crosshair matrix, hidden isometric vector schematics, concentric azimuth rings, dynamic radial volumetric beam falloff, and magnetic particle beacons. Zero external images.

## Tone
Stark Swiss-technical architectural instrumentation—pitch carbon obsidian, razor hairline geometry, luminous vermilion-and-ice beacons, zero decorative fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-spotlight-grid-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
