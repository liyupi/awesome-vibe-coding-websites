---
name: "Anamorphic Lens Flare Sweep FX"
rounded: "full"
colors:
  cinema_obsidian: "#07090F"
  alabaster_pearl: "#F6F1EA"
  anamorphic_cobalt: "#2B7FFF"
  molten_amber: "#FF9F38"
  incandescent_core: "#F0F8FF"
  muted_porcelain: "#B8B0A6"
typography:
  luxury_display_serif: { family: "Playfair Display", weights: [400, 500, 600] }
  editorial_ui_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  technical_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Edge-to-edge 100vw x 100vh stage with zero outer margins; editorial title and translucent glass monolith lockup centered cleanly with 10% safe vertical breathing room on desktop and 8% horizontal margins on 390x844 mobile; corner chrome pill pinned strictly 16px from bottom-right."
radius: "Soft organic optical gradients and rounded hexagonal bokeh apertures inside the canvas; 9999px pill radius on the collapsed bottom-right chrome bar; 16px corners on the collapsible drawer."
---

# Anamorphic Lens Flare Sweep FX — Design System

## Overview
A pure 100vw x 100vh deterministic 60fps optical motion studio for [BRAND] that renders cinema-grade horizontal cobalt-and-amber anamorphic lens flare streaks, polygonal hexagonal bokeh orbs, concentric chromatic lens ghosts, and an organic light-leak wipe transition, complete with a pure black Screen-blend overlay export mode, offline 60fps WebM and 2x PNG downloads, optional Web Audio shimmer synthesis, and copyable Web, HyperFrames, and Remotion code.

- Audience: Film editors, beauty and luxury brand motion designers, and launch-video producers seeking authentic drop-in anamorphic flare transitions and optical title reveals.
- Tone: Alabaster luxury cinema—luminous optical restraint, warm mineral pearl elegance, crisp anamorphic drama, and immaculate editorial spacing.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cinema Obsidian** `#07090F` — Primary dark studio stage ground that makes additive optical flares bloom with theatrical contrast and supports Screen-blend export.
- **Alabaster Pearl** `#F6F1EA` — Sculpted editorial luxury display typography, translucent frosted-glass vessel highlight, and optional Alabaster Light studio backdrop.
- **Anamorphic Cobalt** `#2B7FFF` — Signature full-width horizontal anamorphic diffraction streak, prismatic lens halo, and optical axis ghost reflections.
- **Molten Amber** `#FF9F38` — Organic sweeping edge light-leak bloom, warm filmic transition wash, and sunlit bokeh orb rims.
- **Incandescent Core** `#F0F8FF` — Pinpoint specular flare hotspot and razor-thin high-intensity center filament across the horizontal streak.
- **Muted Porcelain** `#B8B0A6` — Secondary tracked editorial eyebrow captions and fine technical optical ticks.

## Typography
- **Luxury Display Serif** — Playfair Display (OFL), weights 400/500/600. Self-host the font files.
- **Editorial UI Sans** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Technical Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Edge-to-edge 100vw x 100vh stage with zero outer margins; editorial title and translucent glass monolith lockup centered cleanly with 10% safe vertical breathing room on desktop and 8% horizontal margins on 390x844 mobile; corner chrome pill pinned strictly 16px from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D optical simulation and architectural studio rendering: layered additive streak spectra, counter-axis refractive lens rings, soft chamfered hexagonal bokeh apertures, procedural frosted alabaster glass serum sculpture with rim reflections, and subtle monochrome silver-halide grain with zero external image URLs.

## Shapes
- Border radius: Soft organic optical gradients and rounded hexagonal bokeh apertures inside the canvas; 9999px pill radius on the collapsed bottom-right chrome bar; 16px corners on the collapsible drawer. (token: `full`)

## Components
- Pure Full-Viewport Optical Stage (Fixed 100vw x 100vh viewport (`overflow-hidden select-none`) housing one high-DPI responsive `<canvas>`. Respects aspect-ratio framing presets (Full Viewport, 2.39:1 CinemaScope, 16:9 Widescreen, 9:16 Vertical Reel, 1:1 Square) with clean matte bars when constrained. Typography and sculpted glass geometry scale smoothly to viewport width so 390x844 mobile renders crisp, centered, high-contrast headlines with zero overlap or edge clipping.)
- Procedural Web Audio Optical Shimmer Engine (Zero-DOM audio synthesis module controlled by the mute/unmute icon inside the bottom-right chrome pill.)
- Floating Bottom-Right Stage Chrome & Optical Controls (Fixed bottom-4 right-4 z-50 container tagged `data-vf-stage-chrome`. Single-row pill constrained within `calc(100vw - 32px)` with upward-opening popover drawer (`w-[344px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto`) that stays completely readable and unclipped on 390x844 mobile.)
- Offline 60fps WebM / 2x PNG Export & Multi-Target Code Panel (Compact tabbed panel with copy button, copied confirmation badge, and live export progress bar.)

## Do's and Don'ts
- Don't: Do not surround the 100vw x 100vh optical stage with permanent sidebars, top headers, marketing text blocks, or footers.
- Don't: Do not forget the data-vf-stage-chrome attribute on the bottom-right corner chrome pill and its popover panels.
- Don't: Do not start t=0 as an empty black screen; window.__vfRenderAt(0) and first paint must display the luminous cobalt-and-amber anamorphic flare streak and editorial reveal immediately.
- Don't: Do not allow editorial headlines or optical framing to overflow or overlap on 390x844 mobile viewports.
- Don't: Do not play Web Audio before user interaction; keep sound muted by default with an obvious toggle.
- Don't: Do not use external CDN fonts, stock flare overlays, external images, or backend APIs.
- Don't: Do not include real cosmetics, cinema lens, or studio brand names, competitor names, or calendar dates/years anywhere in copy or code.
- Don't: Do not emit source maps (sourcemap: false), always set base: './' in vite.config.ts, and ensure zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 5.0s seamless optical sweep loop evaluated purely via window.__vfRenderAt(t) with zero accumulated frame drift.
- At t=0.0s, the primary flare source sits at an iconic golden-ratio focal point (x=0.34, y=0.44), projecting a razor-sharp full-width cobalt anamorphic streak, counter-balanced optical ghost ellipses across the center axis, 8 soft polygonal bokeh orbs, and a warm amber edge glow across the alabaster beauty lockup.
- From t=0.0s to t=5.0s, the optical emitter glides smoothly along a figure-eight cinema camera arc; between t=2.15s and t=2.95s, the flare sweeps straight through the optical center and swells into a lush molten-amber & cobalt light-leak wipe that seamlessly cross-dissolves [HEADLINE_A] into [HEADLINE_B] before gliding smoothly back to t=0.
- All optical passes composite with Canvas 2D 'screen' and 'lighter' blend modes plus micro-fine filmic grain for genuine cinema depth.
- Respects prefers-reduced-motion by holding a gentle, luminous static optical composition while allowing full manual timeline scrubbing and exports.

## Imagery
100% procedural Canvas 2D optical simulation and architectural studio rendering: layered additive streak spectra, counter-axis refractive lens rings, soft chamfered hexagonal bokeh apertures, procedural frosted alabaster glass serum sculpture with rim reflections, and subtle monochrome silver-halide grain with zero external image URLs.

## Tone
Alabaster luxury cinema—luminous optical restraint, warm mineral pearl elegance, crisp anamorphic drama, and immaculate editorial spacing.

---
— Prompt by VibeFather · https://vibefather.ai/t/anamorphic-lens-flare-sweep-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
