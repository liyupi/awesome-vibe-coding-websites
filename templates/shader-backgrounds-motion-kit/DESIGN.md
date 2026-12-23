---
name: "Shader Backgrounds Motion Kit"
rounded: "lg"
colors:
  obsidian_rack: "#06090F"
  panel_carbon: "#10151F"
  chalk_text: "#F1F5F9"
  aurora_mint: "#34D399"
  ocean_indigo: "#38BDF8"
  amber_glow: "#F59E0B"
typography:
  display: { family: "Space Grotesk", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "3-pane GPU studio layout with wide centerpiece canvas and 280px control panels."
radius: "16px shader viewport, 10px preset swatches."
---

# Shader Backgrounds Motion Kit — Design System

## Overview
Build a luminous **12-Shader Deterministic WebGL/GLSL Motion Backdrop Studio** for '[STUDIO_NAME]' opening on '[PRESET_TITLE]'. Features a real hardware-accelerated WebGL2/WebGL1 fragment-shader viewport (with deterministic `u_time = (loopPhase * 2π)` periodic noise so every export loops seamlessly with zero jump cuts!) plus a clean Canvas 2D fallback if WebGL is unavailable. Includes **12 distinct original procedural shaders**: (1) **Borealis Silk Mesh** (flowing emerald/teal ribbons); (2) **Liquid Anodized Chrome** (specular molten silver ripples); (3) **Topographic Contour Lines** (illuminated elevation isolines); (4) **Prism Optical Caustics** (refracted sunlight water/glass beams); (5) **Swiss Halftone Dot Wave** (rhythmic optical dot matrix); (6) **Warm Terracotta Clay Grain** (organic matte pigment drift); (7) **Solar Corona Plasma** (amber-gold magnetic arcs); (8) **Frosted Glass Morph Blobs** (soft translucent depth fields); (9) **Isometric Grid Horizon** (subtle architectural wireframe wave); (10) **Ink Diffusion in Water** (monochrome sumi-e curl noise); (11) **Iridescent Oil-Film Sheen** (thin-film interference pearls); (12) **Minimalist Film-Grain Vignette** (cinema matte atmosphere). Right panel lets users edit 3 palette hex stops, Scale, Distortion, Loop Duration (`4s/6s/8s`), Film Grain, optional Hero Overlay Typography preview, **Export Seamless Loop WebM**, **Export 2x PNG Wallpaper**, and **Copy GLSL Shader / React Wrapper / Remotion TSX**.

- Audience: Creative developers, brand designers, and video editors needing loopable high-resolution motion backdrops.
- Tone: Gallery-grade generative shader instrument: serene obsidian framing, vivid luminous canvases, precise numeric uniform sliders.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Rack** `#06090F` — Workstation backdrop
- **Panel Carbon** `#10151F` — Shader rail and uniform inspector
- **Chalk Text** `#F1F5F9` — Primary labels and numeric readouts
- **Aurora Mint** `#34D399` — Default primary shader color stop
- **Ocean Indigo** `#38BDF8` — Default secondary shader color stop
- **Amber Glow** `#F59E0B` — Warm preset accent

## Typography
- **Display** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: 3-pane GPU studio layout with wide centerpiece canvas and 280px control panels.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time WebGL GLSL fragment shaders; zero external textures or videos.

## Shapes
- Border radius: 16px shader viewport, 10px preset swatches. (token: `lg`)

## Components
- 12-Shader Visual Preset Rail (260px left rail)
- Real-Time WebGL Stage & Loop Scrubber (Fluid center stage)
- Uniform Controls, WebM/PNG Export & GLSL Copy (300px right inspector)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Always set preserveDrawingBuffer: true on WebGL context so screenshots and MediaRecorder exports never capture black frames.

## Motion
- Seamless periodic `cos(u_phase)`/`sin(u_phase)` loop math ensuring 100% jump-free video loops

## Imagery
100% real-time WebGL GLSL fragment shaders; zero external textures or videos.

## Tone
Gallery-grade generative shader instrument: serene obsidian framing, vivid luminous canvases, precise numeric uniform sliders.

---
— Prompt by VibeFather · https://vibefather.ai/t/shader-backgrounds-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
