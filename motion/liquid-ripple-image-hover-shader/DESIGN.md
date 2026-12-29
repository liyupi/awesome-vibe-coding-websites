---
name: "Liquid Ripple Image Hover Shader"
rounded: "full"
colors:
  warm_alabaster: "#F6F4EF"
  gallery_limestone: "#EAE5DB"
  obsidian_ink: "#141413"
  optical_cobalt: "#295BFF"
  terracotta_sun: "#D95D39"
  refraction_cyan: "#22C7D6"
  muted_graphite: "#6B675E"
typography:
  editorial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  ui_controls_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  technical_readout_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full 100vw x 100vh uniform alabaster studio stage with 40px-56px outer breathing margin around the centered 16:10 art plate on desktop (max-width 1160px, aspect-ratio 16/10) and 16px margin on 390px mobile. Floating stage chrome pill sits fixed 16px inset from the bottom-right corner."
radius: "Art plate uses crisp architectural 4px corners with a hairline 1px rgba(20,20,19,0.09) edge and subtle ambient elevation shadow (0 28px 80px -24px rgba(20,20,19,0.14)). Floating corner pill uses full 9999px capsule radius; expanded popover drawer uses 16px radius."
---

# Liquid Ripple Image Hover Shader — Design System

## Overview
A pure-stage interactive WebGL2 liquid ripple and chromatic refraction shader framing a procedurally rendered museum-grade editorial art plate on a uniform warm alabaster canvas, complete with live cursor wake ripples, deterministic 60fps window.__vfRenderAt(t) playback, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Design engineers, creative front-end developers, brand studios, and motion designers shipping tactile hero frames on the web or crisp 60fps title visuals in video timelines.
- Tone: Architectural, tactile, serene, optical, high-fashion editorial precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#F6F4EF` — Pure uniform full-viewport studio stage background
- **Gallery Limestone** `#EAE5DB` — Procedural plate base surface and subtle matte recess border
- **Obsidian Ink** `#141413` — Primary serif display ink, crisp hairline rules, and high-contrast floating chrome surface
- **Optical Cobalt** `#295BFF` — Primary luminous sculptural prism accent refracted through liquid ripples
- **Terracotta Sun** `#D95D39` — Secondary warm architectural highlight inside the editorial plate
- **Refraction Cyan** `#22C7D6` — Subtle prismatic chromatic dispersion rim along peak wave crests
- **Muted Graphite** `#6B675E` — Secondary metadata labels and muted controls inside the floating chrome drawer

## Typography
- **Editorial Display Serif** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **UI Controls Sans** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Technical Readout Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full 100vw x 100vh uniform alabaster studio stage with 40px-56px outer breathing margin around the centered 16:10 art plate on desktop (max-width 1160px, aspect-ratio 16/10) and 16px margin on 390px mobile. Floating stage chrome pill sits fixed 16px inset from the bottom-right corner.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn high-resolution procedural editorial artwork painted onto an offscreen 1920x1200 HTML5 Canvas and uploaded to WebGL2 as a crisp mipmapped texture (zero external image URLs). Includes 3 selectable gallery plates in the Customize drawer: 'Chromatic Monolith' (sculptural translucent cobalt glass arch, warm terracotta sun orb, architectural travertine shadow lines, crisp grid coordinates, and razor-sharp Cormorant Garamond typography), 'Botanical Optics' (frosted fluted glass cylinder casting refractive cyan and ochre caustics across alabaster planes), and 'Nocturne Silk' (deep basalt slab illuminated by cobalt and amber folded light ribbons). Straight architectural hairlines and sharp serif lettering ensure every liquid ripple refraction bends geometry with unmistakable optical clarity.

## Shapes
- Border radius: Art plate uses crisp architectural 4px corners with a hairline 1px rgba(20,20,19,0.09) edge and subtle ambient elevation shadow (0 28px 80px -24px rgba(20,20,19,0.14)). Floating corner pill uses full 9999px capsule radius; expanded popover drawer uses 16px radius. (token: `full`)

## Components
- Pure Alabaster Studio Stage & WebGL2 Liquid Plate (Fixed 100vw x 100vh flex center container with overflow hidden on #F6F4EF background. Centered plate container occupies min(82vw, 1140px) width and maintains 16:10 aspect ratio (adapting cleanly to 92vw and 4:3 on mobile < 640px) with touch-action: none and cursor crosshair over the fluid surface.)
- Floating Corner Stage Chrome Pill & Drawer (Single fixed wrapper at right: 16px; bottom: 16px; z-index: 50; max-width: calc(100vw - 32px) with attribute data-vf-stage-chrome. Popover drawer sits 10px above the pill, max-height: min(74vh, 560px) with smooth internal scroll and clean tab headers.)

## Do's and Don'ts
- Don't: No permanent top navigation bars, sidebars, marketing hero paragraphs, feature grids, or page footers around the studio stage.
- Don't: Never omit the data-vf-stage-chrome attribute on the outermost bottom-right floating controls wrapper and popover container.
- Don't: Never render a blank, solid-color, or completely flat un-rippled frame at t=0 — at least 3 autonomous phase-wrapped liquid waves must be visibly refracting the artwork immediately on first paint.
- Don't: Never rely on WebGL float-texture extensions (EXT_color_buffer_float) that can fail to black on headless or mobile GPUs; use analytical uniform wave arrays plus a Canvas 2D fallback.
- Don't: No external image URLs, stock photo hotlinks, CDN scripts, CDN fonts, backend endpoints, analytics, or source maps in dist/.
- Don't: Never hard-code real brand names, competitor names, or calendar years anywhere in copy, code snippets, or comments.
- Don't: Never open the Customize or Code drawer by default on initial load; keep only the compact bottom-right pill visible until clicked.

## Motion
- Deterministic 6.0s seamless loop (window.__vfRenderAt(t)): 4 phase-wrapped autonomous liquid ripple emitters orbit along an invisible figure-eight curve across the art plate, ensuring 3 active concentric wave fronts are already mid-expansion right at t=0.
- Live interactive pointer wakes: mouseover, mousemove, touch drag, and pointer click inject damped circular capillary wavelets into a 40-slot ring buffer with velocity-scaled amplitude and smooth exponential decay (viscosity-controlled, 1.2s-3.2s lifespan).
- GLSL fragment optics: computes analytic surface height gradient (dx, dy) across all active autonomous and interactive wavelets, displaces UV lookup coordinates, offsets R/G/B texture channels along the normal vector for crisp optical chromatic aberration, and adds directional studio specular rim sheen along wave crests.
- Subtle tactile UI transitions: 220ms cubic-bezier(0.22, 1, 0.36, 1) spring reveal when opening the floating Customize or Code drawer.
- prefers-reduced-motion: pauses automatic playback on a crisp sculpted ripple frame at t=0 while keeping manual scrubbing, export, and code copy fully functional.

## Imagery
100% code-drawn high-resolution procedural editorial artwork painted onto an offscreen 1920x1200 HTML5 Canvas and uploaded to WebGL2 as a crisp mipmapped texture (zero external image URLs). Includes 3 selectable gallery plates in the Customize drawer: 'Chromatic Monolith' (sculptural translucent cobalt glass arch, warm terracotta sun orb, architectural travertine shadow lines, crisp grid coordinates, and razor-sharp Cormorant Garamond typography), 'Botanical Optics' (frosted fluted glass cylinder casting refractive cyan and ochre caustics across alabaster planes), and 'Nocturne Silk' (deep basalt slab illuminated by cobalt and amber folded light ribbons). Straight architectural hairlines and sharp serif lettering ensure every liquid ripple refraction bends geometry with unmistakable optical clarity.

## Tone
Architectural, tactile, serene, optical, high-fashion editorial precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-ripple-image-hover-shader · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
