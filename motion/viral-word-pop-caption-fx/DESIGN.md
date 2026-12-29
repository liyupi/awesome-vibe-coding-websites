---
name: "Viral Word Pop Caption FX"
rounded: "full"
colors:
  deep_plum_obsidian: "#0F0B1A"
  electric_lime_pop: "#C8FF2E"
  vivid_coral_punch: "#FF3D7F"
  ultraviolet_cobalt: "#5B6CFF"
  crisp_pure_white: "#FFFFFF"
  carbon_ink_stroke: "#0A0812"
typography:
  kinetic_caption_display: { family: "Bricolage Grotesque", weights: [700, 800] }
  control_ui_sans: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  code_timecode_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100vh studio canvas; active caption block centered dynamically inside an 84% width safe zone with automatic multi-line wrapping, generous horizontal word gaps (0.34em) and line height (1.38em) so tilted highlight pills and outer strokes never touch or clip on 390x844 mobile; corner chrome pill pinned 16px from bottom-right."
radius: "18px-24px dynamic highlight pill corner radius scaled proportionally to glyph height; 9999px pill radius on the collapsed bottom-right chrome bar; 16px rounded corners on the popover drawer."
---

# Viral Word Pop Caption FX — Design System

## Overview
A pure full-viewport 60fps kinetic karaoke caption studio for [BRAND] engineered for high-retention short-form video: active words pop with spring overshoot scale inside a vibrant highlight pill with bold stroke legibility, micro-burst ticks, and subtle beat pulse across 16:9, 9:16, and 1:1 framing, with live transcript editing, optional Web Audio beat-pop synthesis, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Short-form video creators, startup founders, growth marketers, and motion editors crafting punchy captions for Reels, Shorts, podcasts, and product promos.
- Tone: Tonal-expressive kinetic punch—high-contrast tactile playfulness, bold editorial impact, rhythmic energy, and effortless short-form legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Plum Obsidian** `#0F0B1A` — Primary tonal-expressive studio stage ground providing rich depth behind vibrant neon highlight pills.
- **Electric Lime Pop** `#C8FF2E` — Signature active-word highlight pill fill with razor-sharp contrast against deep ink lettering.
- **Vivid Coral Punch** `#FF3D7F` — Expressive secondary tonal aura glow, alternating emphasis pill accent, and kinetic spark ticks.
- **Ultraviolet Cobalt** `#5B6CFF` — Soft ambient tonal gradient depth orb and rhythmic audio-visualizer halo behind the active caption block.
- **Crisp Pure White** `#FFFFFF` — Primary inactive caption glyph fill with heavy dark exterior outline stroke for maximum retention legibility.
- **Carbon Ink Stroke** `#0A0812` — Heavy 8px outer glyph outline stroke, hard offset drop shadow, and high-contrast ink inside Electric Lime highlight pills.

## Typography
- **Kinetic Caption Display** — Bricolage Grotesque (OFL), weights 700/800. Self-host the font files.
- **Control UI Sans** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Code & Timecode Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh studio canvas; active caption block centered dynamically inside an 84% width safe zone with automatic multi-line wrapping, generous horizontal word gaps (0.34em) and line height (1.38em) so tilted highlight pills and outer strokes never touch or clip on 390x844 mobile; corner chrome pill pinned 16px from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D kinetic typography and tonal-expressive motion graphics: layered deep-plum gradient stage, soft drifting coral and cobalt radial aura clouds, rhythmic concentric beat-pulse wave ring, dynamic measured highlight pills with crisp ink borders, heavy multi-pass rounded stroke outlines, hard drop shadows, and crisp geometric spark bursts with zero external image URLs.

## Shapes
- Border radius: 18px-24px dynamic highlight pill corner radius scaled proportionally to glyph height; 9999px pill radius on the collapsed bottom-right chrome bar; 16px rounded corners on the popover drawer. (token: `full`)

## Components
- Pure Full-Viewport Kinetic Caption Stage (Fixed 100vw x 100vh container (`overflow-hidden select-none`) housing one high-DPI `<canvas>`. Supports aspect framing modes (Full Viewport, 9:16 Vertical Reel, 16:9 Widescreen, 1:1 Square) centered with crisp subtle guide frame when constrained. Uses real-time `ctx.measureText()` greedy line-wrapping inside 82% of the active frame width (and max 2-3 lines per chunk) with dynamically scaled font size so 1440x900 desktop looks theatrical and 390x844 mobile stays large, bold, centered, and 100% overlap-free.)
- Procedural Web Audio Tactile Pop Synth (Background audio engine wired to the active word index boundary, toggled via the compact audio icon button in the corner chrome.)
- Floating Bottom-Right Stage Chrome & Live Transcript Editor (Fixed bottom-4 right-4 z-50 wrapper tagged `data-vf-stage-chrome`. Single-row pill constrained to `max-w-[calc(100vw-32px)]` with upward-opening scrollable popover (`w-[344px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto`) designed cleanly for both desktop and 390x844 mobile.)
- Offline 60fps WebM / 2x PNG Export & Multi-Target Code Panel (Clean tabbed popover interface with monospace code box, one-click Copy button with copied confirmation state, and live export progress indicator.)

## Do's and Don'ts
- Don't: Do not add permanent top headers, sidebars, landing page hero copy, or footers around the 100vw x 100vh caption stage.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating pill and its collapsible drawers.
- Don't: Do not open t=0 on an empty canvas or before the first word appears; window.__vfRenderAt(0) must display the opening phrase with the active word popped inside its vibrant highlight pill immediately.
- Don't: Do not allow words, strokes, or tilted highlight pills to overlap each other or clip outside the viewport on 390x844 mobile screens.
- Don't: Do not start Web Audio automatically before a user gesture; keep sound muted by default with an accessible toggle.
- Don't: Do not load external Google Fonts links, CDNs, external images, stock video loops, or audio files.
- Don't: Do not mention real creator names, social media platform logos, competitor names, or calendar years/dates anywhere in the canvas or code tabs.
- Don't: Do not emit source maps in production (sourcemap: false), always set base: './' in vite.config.ts, and guarantee zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 5.6s seamless loop covering all words in [TRANSCRIPT] (evenly timed per word at customizable BPM from 90 to 165 BPM), exposed strictly via window.__vfRenderAt(t).
- At t=0.0s, the opening phrase ('SHIP YOUR LAUNCH') is immediately centered at high impact with 'SHIP' popped at peak spring overshoot (1.13x scale, -2.5deg playful tilt) inside its glowing [HIGHLIGHT_COLOR] pill and radiating 4 crisp geometric accent burst ticks.
- Elastic critically-underdamped spring curve (`1 + A * exp(-d*t) * cos(w*t)`) pops each active word as its beat arrives while the highlight pill smoothly morphs/slides to the active word's measured bounding box with zero layout jitter.
- Subtle radial beat-pulse ring and soft tonal aurora blobs breathe rhythmically on every word hit behind the caption stack.
- Respects prefers-reduced-motion by disabling tilt wobble and radial burst ticks while keeping crisp word highlighting, scrubbing, and export active.

## Imagery
100% procedural Canvas 2D kinetic typography and tonal-expressive motion graphics: layered deep-plum gradient stage, soft drifting coral and cobalt radial aura clouds, rhythmic concentric beat-pulse wave ring, dynamic measured highlight pills with crisp ink borders, heavy multi-pass rounded stroke outlines, hard drop shadows, and crisp geometric spark bursts with zero external image URLs.

## Tone
Tonal-expressive kinetic punch—high-contrast tactile playfulness, bold editorial impact, rhythmic energy, and effortless short-form legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/viral-word-pop-caption-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
