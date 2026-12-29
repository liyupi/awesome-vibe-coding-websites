---
name: "Magnetic Particle Text Morph FX"
rounded: "full"
colors:
  deep_obsidian: "#05070C"
  incandescent_white: "#F8FAFC"
  electric_cyan: "#38BDF8"
  indigo_volt: "#6366F1"
  graphite_glass: "#0E131F"
  slate_hairline: "#1E293B"
  cool_silver: "#94A3B8"
typography:
  particle_target_display_sans: { family: "Space Grotesk", weights: [500, 600, 700] }
  drawer_ui_sans: { family: "Inter", weights: [400, 500, 600] }
  timeline_code_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full 100vw x 100vh pure uniform obsidian stage with zero outer panels. Particle headline spans ~74% of viewport width centered optically slightly above vertical midline (47% height) with a quiet hairline micro-caption positioned 28px below the baseline. Floating corner chrome pill sits fixed 16px inset from bottom-right."
radius: "Zero border frame on the full-bleed canvas stage; floating corner chrome pill uses 9999px capsule radius and expanded Customize/Code popover uses 16px radius with crisp 1px #1E293B stroke."
---

# Magnetic Particle Text Morph FX — Design System

## Overview
A zero-chrome deep obsidian studio stage rendering 20,000 WebGL2 luminous particles that form crisp customizable headlines, execute fluid vortex morphs across a sequence of words, and repel magnetically around live pointer movement, complete with deterministic 60fps window.__vfRenderAt(t) playback, offline WebM/2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Frontend engineers, AI and developer-tool founders, creative technologists, and motion designers looking for a razor-sharp interactive particle title block for production websites or launch videos.
- Tone: Razor-sharp, engineered, kinetic, dark-mode flagship SaaS precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian** `#05070C` — Pure uniform full-viewport studio stage background
- **Incandescent White** `#F8FAFC` — High-luminance core of settled glyph particles and scanning beam peak
- **Electric Cyan** `#38BDF8` — Primary luminous particle energy, active sweep beam, and interactive repulsion rim
- **Indigo Volt** `#6366F1` — Secondary gradient accent across morph vortex trails and depth-attenuated particles
- **Graphite Glass** `#0E131F` — Floating corner chrome pill and expanded Customize/Code drawer surface
- **Slate Hairline** `#1E293B` — Crisp 1px borders inside the floating chrome controls and code viewer
- **Cool Silver** `#94A3B8` — Subtle technical micro-caption and muted control labels

## Typography
- **Particle Target Display Sans** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Drawer UI Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Timeline & Code Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full 100vw x 100vh pure uniform obsidian stage with zero outer panels. Particle headline spans ~74% of viewport width centered optically slightly above vertical midline (47% height) with a quiet hairline micro-caption positioned 28px below the baseline. Floating corner chrome pill sits fixed 16px inset from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time WebGL2 particle rendering using 20,000 GPU point sprites sampled deterministically from self-hosted Space Grotesk 700 glyph masks on an offscreen canvas. Zero external images or bitmap textures.

## Shapes
- Border radius: Zero border frame on the full-bleed canvas stage; floating corner chrome pill uses 9999px capsule radius and expanded Customize/Code popover uses 16px radius with crisp 1px #1E293B stroke. (token: `full`)

## Components
- Pure Obsidian Stage & 20,000-Particle WebGL2 Field (Fixed 100vw x 100vh relative container on #05070C with full-viewport HiDPI WebGL2 canvas (touch-action: none, ResizeObserver scaled up to 2x DPR). Subtle phrase indicator dots and micro-caption sit centered at bottom 18% of the stage, scaling cleanly down to 390x844 mobile portrait without clipping or horizontal scroll.)
- Floating Corner Stage Chrome Pill & Drawer (Fixed bottom: 16px; right: 16px; z-index: 50; max-width: calc(100vw - 32px) with attribute data-vf-stage-chrome. Popover floats 10px above the capsule with max-height min(74vh, 560px) and sleek dark scrollbars.)

## Do's and Don'ts
- Don't: No permanent navigation headers, sidebars, marketing hero copy walls, feature cards, or footers surrounding the particle stage.
- Don't: Never omit data-vf-stage-chrome on the outermost bottom-right floating controls wrapper and popover drawer.
- Don't: Never start at t=0 with an empty black screen or an unreadable exploded dust cloud; the first word must be crisply formed and visibly shimmering at t=0.
- Don't: Never depend on external CDN fonts, CDN scripts, WebGL float-FBO extensions, third-party particle demo code, or backend APIs.
- Don't: Never hard-code real brand names, competitor names, or calendar years in default phrases, copy, or generated code snippets.
- Don't: Never output source maps in dist/ or leave the Customize/Code popover open by default on initial load.

## Motion
- Deterministic 8.0s seamless 4-phrase loop (window.__vfRenderAt(t)): each 2.0s segment allocates 1.15s to a crisp readable hold energized by a traveling diagonal photonic light sweep and subtle high-frequency crystalline shimmer, followed by a 0.85s easeInOutQuint curl-vortex morph where particles arc along deterministic sinusoidal Z-depth ribbons into the next word.
- Immediate vivid state at t=0: the first word ('PRECISION') is already 100% coalesced and legible with an active electric-cyan/white specular light wave cutting diagonally across its center strokes and gentle perimeter energy micro-sparks.
- Live interactive magnetic cursor physics: moving the pointer across the stage applies an inverse-falloff radial repulsion plus subtle orbital tangent curl (configurable radius 80px-260px and force 0.4-2.0) with damped spring restoration (stiffness 0.14, damping 0.78); clicking triggers a clean outward photonic shockwave ring.
- Smooth 220ms cubic-bezier(0.22, 1, 0.36, 1) popover transitions for the corner Customize, Export, and Code drawer.
- prefers-reduced-motion: freezes auto-loop at the crisp illuminated t=0 showcase frame while keeping interactive scrubbing, phrase switching, and exports functional.

## Imagery
100% real-time WebGL2 particle rendering using 20,000 GPU point sprites sampled deterministically from self-hosted Space Grotesk 700 glyph masks on an offscreen canvas. Zero external images or bitmap textures.

## Tone
Razor-sharp, engineered, kinetic, dark-mode flagship SaaS precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-particle-text-morph-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
