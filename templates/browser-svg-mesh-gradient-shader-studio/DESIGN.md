---
name: "WebGL Mesh Gradient Shader Studio"
rounded: "full"
colors:
  deep_space_void: "#05070E"
  obsidian_glass: "#0B0F1A"
  glass_specular_edge: "#2A344B"
  aurora_teal: "#06D6A0"
  electric_cobalt: "#3B82F6"
  ultraviolet_orchid: "#A855F7"
  prism_coral: "#F43F5E"
  champagne_gold: "#F5D08A"
  pure_silk_ink: "#F8FAFC"
  frosted_silver_ink: "#94A3B8"
typography:
  studio_wordmark_display_overlays: { family: "Syne", weights: [600, 700] }
  frosted_glass_controls_preset_labels: { family: "Inter", weights: [400, 500, 600] }
  hex_values_coordinates_fps_glsl_css_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Gallery-grade breathing room: full-bleed 100dvh WebGL stage with 14px inset floating frosted-glass HUD chrome, 56px floating top bar, 336px floating right control dock on desktop, 12px/16px internal panel grid, and >= 44px touch targets on mobile."
radius: "Sculpted liquid glass geometry: 16px floating control panel and export modal, 14px top glass bar, 10px preset cards, 9999px circular optical color nodes and segmented pills."
---

# WebGL Mesh Gradient Shader Studio — Design System

## Overview
Build [BRAND], a designer-loved, zero-backend browser 60fps WebGL animated aurora mesh-gradient and generative background shader studio for [TARGET_AUDIENCE]. It opens directly onto an edge-to-edge custom GLSL fragment shader stage initialized with the [DEFAULT_PRESET] harmony preset, featuring 6 draggable optical color control nodes right on the live canvas, frosted-glass dark studio panels with sliders for fluid turbulence, warp scale, color blend, film grain, bloom sheen, and motion tempo, 12 curated museum-grade color-harmony presets with smooth liquid interpolation, an instant Live UI Overlay Preview toggle with real-time WCAG contrast telemetry, and one-click client-side export to 4K PNG, 60fps seamlessly looping WebM video, pure CSS fallback, and standalone GLSL/React code with localStorage persistence.

- Audience: Product designers, brand teams, visual directors, and creative front-end engineers designing luminous hero shaders, wallpapers, and kinetic backgrounds.
- Tone: Cinematic frosted-glass creative studio: gallery-grade chromatic poise, translucent obsidian chrome, tactile precision, zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Space Void** `#05070E` — Base studio canvas backdrop beneath the live WebGL shader and dark modal overlays
- **Obsidian Glass** `#0B0F1A` — Translucent frosted-glass HUD panels rendered at 66%–76% opacity with 20px backdrop blur
- **Glass Specular Edge** `#2A344B` — Crisp 1px frosted glass bevel borders, slider tracks, and segmented control frames
- **Aurora Teal** `#06D6A0` — Hero shader node highlight, active live FPS indicator, and primary luminous emerald accent
- **Electric Cobalt** `#3B82F6` — Hero shader node core and active studio slider fill accent
- **Ultraviolet Orchid** `#A855F7` — Secondary hero shader harmony node and active preset shimmer ring
- **Prism Coral** `#F43F5E` — Warm chromatic counterpoint node inside the default Midnight Aurora composition
- **Champagne Gold** `#F5D08A` — Editorial accent for active export CTAs, warm presets, and contrast pass badges
- **Pure Silk Ink** `#F8FAFC` — Primary HUD typography, active buttons, and UI overlay preview headlines
- **Frosted Silver Ink** `#94A3B8` — Slider labels, coordinate readouts, secondary controls, and inactive tabs

## Typography
- **Studio Wordmark & Display Overlays** — Syne (OFL), weights 600/700. Self-host the font files.
- **Frosted Glass Controls & Preset Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **HEX Values, Coordinates, FPS & GLSL/CSS Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Gallery-grade breathing room: full-bleed 100dvh WebGL stage with 14px inset floating frosted-glass HUD chrome, 56px floating top bar, 336px floating right control dock on desktop, 12px/16px internal panel grid, and >= 44px touch targets on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time code-generated WebGL GLSL fragment shader artwork (with automatic Canvas 2D radial-mesh fallback) plus custom inline SVG studio prism emblem and crisp Lucide icons; zero external images or CDN assets.

## Shapes
- Border radius: Sculpted liquid glass geometry: 16px floating control panel and export modal, 14px top glass bar, 10px preset cards, 9999px circular optical color nodes and segmented pills. (token: `full`)

## Components
- Full-Bleed 60fps WebGL Shader Stage & 6 Draggable Color Nodes (Fixed full-viewport background canvas (100vw x 100dvh) with pointer-interactive node overlay layer and optional subtle cinema aspect-ratio frame matte.)
- Floating Frosted-Glass Top Studio Bar (Floating rounded-2xl (14px radius) glass bar (height 54px, inset 14px) with rgba(11,15,26,0.68), backdrop-blur-xl, and 1px border rgba(255,255,255,0.12). On mobile (< 768px), streamlines cleanly to brand emblem + Play/Pause + Randomize + Export icon button with zero overflow.)
- Live UI Overlay Preview & WCAG Contrast Lens (Centered inside the unobstructed canvas safe area (accounting for the right glass panel on desktop and bottom sheet on mobile) with pointer-events scoped cleanly so users can still drag shader nodes around the overlay.)
- Floating Frosted-Glass Control Studio (Presets, Shader, Nodes) (Desktop: fixed right floating panel (width 336px, top 80px, bottom 14px, right 14px) with sticky 3-tab header and independent smooth vertical scroll. Mobile (< 768px): sleek bottom frosted-glass sheet with collapsed bar (preset name + 3 tab pills + expand chevron) that smoothly expands to 54vh so the live aurora shader always remains prominently visible above.)
- Offline 4K PNG, 60fps WebM, CSS & GLSL/React Export Studio Modal (Centered obsidian glass modal (max-width 680px, 16px mobile inset) over a blurred dark vignette backdrop with crisp tab strip and compact live preview swatch bar.)
- Minimal Bottom-Left Studio Telemetry & Credit Capsule (Compact floating rounded-full glass pill (height 34px, padding 0 14px) with subtle frosted border and WCAG AA readable text.)

## Do's and Don'ts
- Don't: No backend, no server-side rendering endpoints, no cloud storage APIs, and no external analytics or telemetry.
- Don't: No external CDN scripts, stylesheets, Google Fonts links, or remote image assets; bundle every font, icon, and shader locally.
- Don't: No fake CSS blur blobs pretending to be WebGL; implement a genuine custom GLSL WebGL2/WebGL1 fragment shader with preserveDrawingBuffer: true and a clean Canvas 2D fallback so the first frame always renders vividly even without hardware GPU acceleration.
- Don't: No hardcoded calendar years, release dates, or timestamp strings (such as four-digit calendar years or ISO dates) anywhere in UI copy, preset titles, UI overlay samples, code comments, or footers.
- Don't: No real creative software trademarks, design tool brand names, or competitor names anywhere in UI copy, exports, or code.
- Don't: No black or empty initial frame; render frame 0 synchronously on mount with the vibrant [DEFAULT_PRESET] composition and keep the 6 draggable nodes inside the visible unobstructed stage area.
- Don't: No source maps in dist/ (set build.sourcemap: false) and always configure Vite with relative base: './'.
- Don't: No horizontal overflow or overlapping cramped floating panels on 390x844 mobile; automatically dock the control studio into an expandable bottom glass sheet below 768px.
- Don't: No marketing landing page or scrolling hero banners above the canvas; launch directly into the full-viewport interactive shader studio on frame one.
- Don't: No mention of VibeFather anywhere inside the app except the subtle optional [CREDIT] link.

## Motion
- Continuous 60fps real-time WebGL fragment shader evaluation using periodic trigonometric domain warping so animated aurora silk folds flow smoothly and loop seamlessly when recording WebM video.
- 450ms cubic-bezier(0.22, 1, 0.36, 1) liquid interpolation of all 6 node positions, RGB colors, and shader uniforms whenever switching between the 12 curated presets or hitting Randomize.
- Zero-latency direct pointer dragging of the 6 optical color nodes across the live canvas with subtle scale lift (1.14x) and soft chromatic outer halo ring while active.
- Crisp 180ms glass panel collapse, bottom-sheet expand on mobile, and modal fade-scale transitions that fully honor prefers-reduced-motion.

## Imagery
100% real-time code-generated WebGL GLSL fragment shader artwork (with automatic Canvas 2D radial-mesh fallback) plus custom inline SVG studio prism emblem and crisp Lucide icons; zero external images or CDN assets.

## Tone
Cinematic frosted-glass creative studio: gallery-grade chromatic poise, translucent obsidian chrome, tactile precision, zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/webgl-mesh-gradient-shader-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
