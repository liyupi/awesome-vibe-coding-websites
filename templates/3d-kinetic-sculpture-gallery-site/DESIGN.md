---
name: "3D Kinetic Sculpture Gallery Site"
rounded: "full"
colors:
  travertine_stone: "#F1ECE4"
  museum_slate: "#1C1B19"
  brushed_brass: "#B88A44"
  kiln_terracotta: "#C45B41"
  alabaster_white: "#FAF8F5"
typography:
  display: { family: "Cormorant Garamond", weights: [500, 600] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh museum atrium with refined floating bottom sculpture selector and quiet top masthead."
radius: "10px frosted stone plaques, 999px sculpture pills."
---

# 3D Kinetic Sculpture Gallery Site — Design System

## Overview
Build a luminous **3D Interactive Kinetic Sculpture Art Gallery** for '[GALLERY_NAME]' presenting solo exhibition '[EXHIBITION_TITLE]' by '[SCULPTOR_NAME]'. Full-screen sunlit gallery atrium in Three.js (warm travertine limestone floor with crisp real-time shadows, skylight beams, subtle museum wall plinth) suspending **4 switchable physics-simulated kinetic sculptures**: (1) **Cantilever Mobile No. 4** (hierarchical 4-tier articulated brushed brass rods & matte alabaster/terracotta discs rotating with coupled torque physics); (2) **Harmonic Wave Pendulum** (15 suspended obsidian & gold spheres sweeping hypnotic phase waves); (3) **Orbital Gyroscope Ring** (concentric counter-rotating satin bronze gimbal rings); (4) **Aeolian Wind Vane Arch** (balanced architectural blades responding dynamically to wind vector). Visitors can **click/poke any sculpture arm** via raycasting to impart physical impulse, drag **Airflow Velocity** and **Gallery Sun Angle** sliders, trigger **Soft Metallic Resonance** (Web Audio tuned bronze overtone chimes proportional to angular velocity), inspect an **Exhibition Monograph & Dimensions Sheet**, and open a **Collector Acquisition / Private Viewing Drawer**.

- Audience: Contemporary art galleries, industrial sculptors, museum curators, and luxury spatial web showcases.
- Tone: Quiet European contemporary art foundation: sunlit limestone, brushed bronze, refined editorial serif captions.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Travertine Stone** `#F1ECE4` — Sunlit museum floor and gallery backdrop
- **Museum Slate** `#1C1B19` — Editorial serif typography and minimal controls
- **Brushed Brass** `#B88A44` — Kinetic sculpture rods and active indicator
- **Kiln Terracotta** `#C45B41` — Counterweight disc focal accent
- **Alabaster White** `#FAF8F5` — Translucent gallery plaque surface

## Typography
- **Display** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh museum atrium with refined floating bottom sculpture selector and quiet top masthead.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time Three.js PBR brushed brass, alabaster, terracotta, and sunlit travertine shadows.

## Shapes
- Border radius: 10px frosted stone plaques, 999px sculpture pills. (token: `full`)

## Components
- Sunlit 3D Kinetic Atrium (100dvh full-bleed WebGL stage)
- Minimal Curatorial Controls (Edge-anchored quiet floating HUD)
- Exhibition Monograph & Collector Inquiry (Slide-over gallery sheet)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Avoid dark sci-fi neon; maintain bright, gallery-lit European daylight warmth.

## Motion
- Coupled damped pendulum & wind-torque physics updated cleanly at 60fps
- Smooth camera transitions when switching between the 4 suspended sculptures

## Imagery
100% real-time Three.js PBR brushed brass, alabaster, terracotta, and sunlit travertine shadows.

## Tone
Quiet European contemporary art foundation: sunlit limestone, brushed bronze, refined editorial serif captions.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-kinetic-sculpture-gallery-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
