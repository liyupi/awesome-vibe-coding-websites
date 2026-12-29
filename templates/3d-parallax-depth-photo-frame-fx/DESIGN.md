---
name: "3D Parallax Depth Photo Frame FX"
rounded: "none"
colors:
  obsidian_stage: "#06070B"
  twilight_indigo: "#101830"
  dusk_violet: "#28224A"
  molten_gold: "#E4A853"
  champagne_mist: "#F6DFB5"
  runway_crimson: "#7B1E32"
  silver_mist: "#C4D4EA"
  studio_glass: "#11141E"
typography:
  display_floating_title: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  editorial_eyebrow_captions_and_studio_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  timeline_timecode_depth_readouts_and_code_export: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Zero-chrome full-viewport canvas (100vw × 100dvh, overflow hidden). Inner cinema depth frame occupies 85%–92% of the viewport with balanced museum breathing margins (24px–40px desktop, 12px–16px mobile). Collapsible studio chrome pill pinned 16px from bottom-right on desktop (12px inset full-width compact bar on <640px mobile)."
radius: "Sharp gallery cinema frame corners (2px) with ultra-thin 1px champagne-gold hairline frame rule; floating studio pill uses full pill radius (9999px) and collapsible drawer uses crisp 14px corners."
---

# 3D Parallax Depth Photo Frame FX — Design System

## Overview
A pure full-viewport 60fps 2.5D multi-plane parallax depth photo frame motion studio for [BRAND]. Renders six procedural Z-depth architectural and landscape plates inside a museum-framed gallery viewport with slow cinematic camera drift, real depth occlusion over editorial typography, atmospheric mist and dust bokeh, synthesized Web Audio ambience, transparent/solid backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Motion designers, editorial lookbook directors, creative front-end engineers, and video producers needing watermark-free 60fps parallax title frames and exportable motion code.
- Tone: Gallery cinema editorial, poised, atmospheric, sculptural, and technically crisp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#06070B` — Pure studio canvas backdrop and deep shadow floor
- **Twilight Indigo** `#101830` — Upper celestial sky dome and deep atmospheric perspective wash
- **Dusk Violet** `#28224A` — Mid-horizon atmospheric scatter gradient and distant mountain mist
- **Molten Gold** `#E4A853` — Warm horizon solar bloom, architectural rim catchlights, and active UI accent
- **Champagne Mist** `#F6DFB5` — Hero floating display headline ink, specular highlights, and floating bokeh cores
- **Runway Crimson** `#7B1E32` — Alternate Crimson Monolith preset dramatic twilight horizon glow
- **Silver Mist** `#C4D4EA` — Alternate Silver Observatory preset cool alpine rim light and HUD secondary text
- **Studio Glass** `#11141E` — Translucent bottom-right control pill and collapsible drawer surface

## Typography
- **Display floating title** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Editorial eyebrow, captions, and studio UI** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Timeline timecode, depth readouts, and code export** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Zero-chrome full-viewport canvas (100vw × 100dvh, overflow hidden). Inner cinema depth frame occupies 85%–92% of the viewport with balanced museum breathing margins (24px–40px desktop, 12px–16px mobile). Collapsible studio chrome pill pinned 16px from bottom-right on desktop (12px inset full-width compact bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally generated in HTML5 Canvas 2D with zero external raster images or stock photos. Crisp multi-stop atmospheric gradients, seeded fractal ridgelines, architectural brutalist colonnade geometry with chamfered golden rim lights, mirrored water ripples, floating gallery serif typography, sculpted foreground aperture arch, layered mist plumes, bokeh dust particles, and pre-baked tiled analog film grain.

## Shapes
- Border radius: Sharp gallery cinema frame corners (2px) with ultra-thin 1px champagne-gold hairline frame rule; floating studio pill uses full pill radius (9999px) and collapsible drawer uses crisp 14px corners. (token: `none`)

## Components
- Full-Viewport 2.5D Parallax Cinema Stage (Fixed 100vw × 100dvh viewport (min-height: 100dvh, overflow: hidden) with zero top header, zero permanent sidebar, zero marketing prose, and zero visible footer. The canvas occupies 100% of the viewport while the inner gallery cinema frame fills 86%–92% of the viewport cleanly across desktop (1440×900) and mobile (390×844), adapting aspect ratio gracefully (Full Bleed, 16:9 Cinema, 4:5 Editorial, or 9:16 Vertical) with zero clipping or horizontal overflow.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on its outer container. Pill stays <= 46px tall on desktop and collapses to a neat bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). The expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with smooth internal scroll) and closes via toggle button, Escape key, or clicking outside.)

## Do's and Don'ts
- Don't: Do not add any top navigation bar, persistent sidebar, marketing hero paragraphs, pricing cards, feature grids, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right floating pill and drawer.
- Don't: Do not display any calendar dates, years, timestamps, or version dates anywhere in the UI or default canvas text (only clip playback timecode like 02.4s / 08.0s).
- Don't: Do not mention any real commercial brands, NLE/VFX software names, or competitor platforms anywhere in the UI, code comments, or generated snippets.
- Don't: Do not load any external images, audio files, fonts, scripts, or CDN assets; everything must bundle locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside the per-frame render loop — keep renderAt(t) strictly deterministic and seamlessly loopable for frame-accurate WebM/PNG export.
- Don't: Do not use slow per-frame full-canvas ctx.filter blur calls that drop frame rate below 60fps; pre-bake soft gradients, offscreen bokeh sprites, and grain tiles instead.
- Don't: Do not trigger Web Audio automatically on page load; initialize AudioContext strictly inside the user's explicit audio toggle click handler.
- Don't: Do not leave horizontal overflow, clipped canvas titles, or overlapping controls at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps periodic camera rig evaluated from normalized phase t in [0, 1): smooth sinusoidal Ken Burns dolly zoom (scale 1.00 → 1.08 → 1.00), lateral track, and subtle pitch tilt so every loop wraps seamlessly with zero seam.
- Differential Z-depth parallax projection: each of the 6 procedural plates shifts inversely by its Z distance (sky 0.12x, far peaks 0.28x, colonnade & reflection 0.52x, floating serif title 0.78x, sculptural archway 1.15x, foreground botanicals & bokeh 1.55x).
- Foreground depth occlusion: the sculpted gallery archway columns and soft foreground silhouettes render AFTER the editorial headline plane so moving perspective genuinely passes structural silhouettes across the outer margins of the type.
- Continuous volumetric drift: layered translucent mist bands and 64 golden dust motes travel along periodic Lissajous paths at depth-matched parallax speeds with soft radial bloom and subtle 24fps-cadence analog grain.
- Gentle spring-damped pointer parallax tilt on hover (smoothly interpolated, toggleable, and automatically neutralized during WebM/PNG export for pure deterministic framing).
- Respect prefers-reduced-motion: initialize paused on the hero golden-hour composition frame (t = 0.26) while allowing manual timeline scrubbing or explicit Play.

## Imagery
100% procedurally generated in HTML5 Canvas 2D with zero external raster images or stock photos. Crisp multi-stop atmospheric gradients, seeded fractal ridgelines, architectural brutalist colonnade geometry with chamfered golden rim lights, mirrored water ripples, floating gallery serif typography, sculpted foreground aperture arch, layered mist plumes, bokeh dust particles, and pre-baked tiled analog film grain.

## Tone
Gallery cinema editorial, poised, atmospheric, sculptural, and technically crisp.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-parallax-depth-photo-frame-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
