---
name: "3D Japanese Moss Garden Pavilion"
rounded: "sm"
colors:
  washi_ivory: "#F5F1E8"
  charred_cedar: "#1A1816"
  kyoto_moss: "#4A6B49"
  hinoki_timber: "#C69C6D"
  maple_vermilion: "#C84B31"
typography:
  display: { family: "Cormorant Garamond", weights: [500, 600] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh 3D canvas with whisper-quiet floating corner controls and 24px edge inset."
radius: "12px translucent HUD pills, 2px architectural blueprint frames."
---

# 3D Japanese Moss Garden Pavilion — Design System

## Overview
Build a museum-grade **3D Interactive Kyoto Cedar Pavilion & Moss Garden Architectural Experience** for '[PAVILION_NAME]' designed by '[ARCHITECT_STUDIO]' in '[DISTRICT]'. Full-viewport Three.js architectural scene featuring rich procedural geometry: cedar timber engawa veranda with mortise-and-tenon posts, warm glowing shoji lattice screens, curved clay kawara roof eaves, undulating emerald moss mounds, basalt stepping stones, a raked karesansui white gravel court (click/drag on gravel sends gentle concentric rake wave animations!), a slender sculpted Japanese maple tree with falling seasonal leaves/snowflakes, and a working animated bamboo shishi-odoshi fountain that tips periodically triggering a crisp procedural Web Audio hollow bamboo knock + gentle water trickling. Minimal floating museum HUD lets visitors switch **4 Atmospheric Seasons** (`Spring Mist` / `Summer Dappled Sun` / `Autumn Crimson Maple` / `Winter Quiet Snow`), adjust **Sun Azimuth**, jump between **5 Curated Architectural Views** (`Engawa Veranda`, `Garden Overlook`, `Roof Joinery Close-up`, `Koi Stone Basin`, `Aerial Plan`), toggle **2D Architectural Floorplan & Timber Joinery Blueprint Drawer**, open a peaceful **Private Tea Visit Reservation Drawer**, and record a **15s Cinematic Orbit WebM / 2x PNG Postcard**.

- Audience: Architects, hospitality brands, cultural museums, and lovers of serene interactive 3D craftsmanship.
- Tone: Wabi-sabi architectural poetry: warm hinoki cedar, quiet emerald moss, unhurried editorial serif typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Washi Ivory** `#F5F1E8` — Warm editorial paper HUD accents and floorplan ground
- **Charred Cedar** `#1A1816` — Deep yakisugi ink and translucent glass HUD
- **Kyoto Moss** `#4A6B49` — Living moss mounds and active season indicator
- **Hinoki Timber** `#C69C6D` — Warm architectural cedar highlights
- **Maple Vermilion** `#C84B31` — Autumn foliage and seal stamp accent

## Typography
- **Display** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh 3D canvas with whisper-quiet floating corner controls and 24px edge inset.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time Three.js procedural cedar architecture, moss terrain, water ripples, and crisp architectural SVG blueprint.

## Shapes
- Border radius: 12px translucent HUD pills, 2px architectural blueprint frames. (token: `sm`)

## Components
- Full-Bleed 3D Moss Garden & Cedar Pavilion (100dvh full-bleed WebGL stage)
- Whisper-Quiet Season, Camera & Sound HUD (Minimal edge-anchored floating controls)
- Architectural Blueprint & Tea Visit Drawers (Clean slide-over sheets)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Never block the opening 3D garden view with heavy splash dialogs or dark opaque panels.

## Motion
- Smooth damped orbit camera flight between 5 architectural viewpoints
- Organic seasonal particle drift and periodic bamboo shishi-odoshi pivot

## Imagery
100% real-time Three.js procedural cedar architecture, moss terrain, water ripples, and crisp architectural SVG blueprint.

## Tone
Wabi-sabi architectural poetry: warm hinoki cedar, quiet emerald moss, unhurried editorial serif typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-japanese-moss-garden-pavilion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
