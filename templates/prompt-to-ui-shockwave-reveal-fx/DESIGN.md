---
name: "Prompt to UI Shockwave Reveal FX"
rounded: "full"
colors:
  porcelain_studio_mist: "#EEF2F8"
  midnight_slate_studio: "#0B0F1A"
  electric_indigo_core: "#4F46E5"
  prism_cyan_crest: "#06B6D4"
  signal_emerald: "#10B981"
  blueprint_slate: "#94A3B8"
typography:
  workspace_display_sans: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  interface_body_sans: { family: "Inter", weights: [400, 500, 600] }
  prompt_wireframe_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Edge-to-edge 100vw x 100vh studio canvas with generous breathing room around the tilted 3D workspace plane (occupying ~76% desktop width, ~90% mobile width) and floating glass command bar cleanly layered above the lower-center focal axis; corner chrome pill fixed strictly 16px from bottom-right."
radius: "20px outer radius on the 3D workspace window frame, 14px on internal KPI and chart cards, 18px pill-bar radius on the floating frosted-glass command bar, 9999px pill radius on the collapsed bottom-right chrome bar, and 16px on the collapsible drawer."
---

# Prompt to UI Shockwave Reveal FX — Design System

## Overview
A pure full-viewport 60fps motion studio for [BRAND] executing the signature AI product launch promo shot: a crisp vector cursor types [PROMPT_TEXT] into a floating frosted-glass command bar and presses Enter, detonating a luminous radial shockwave ripple across a 3D perspective workspace plane that transforms architectural blueprint wireframes into a vibrant full-color living web interface, complete with editable prompt customization, optional Web Audio keystroke/shockwave synthesis, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: AI startup founders, developer-tool teams, product marketers, and motion designers creating flagship launch trailers, hero embeds, and social release clips.
- Tone: Calm workspace clarity meets luminous precision—serene porcelain-mist engineering canvas, crisp frosted glass optics, and satisfying chromatic shockwave physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Studio Mist** `#EEF2F8` — Default Calm Light full-viewport studio canvas paired with subtle architectural 28px drafting dot-grid.
- **Midnight Slate Studio** `#0B0F1A` — Optional dark studio mode ground and crisp primary ink for Calm Light UI headings and prompt copy.
- **Electric Indigo Core** `#4F46E5` — Primary radial shockwave ring core, glowing Enter action keycap, active spline chart stroke, and interactive pill highlights.
- **Prism Cyan Crest** `#06B6D4` — Refractive outer shockwave halo, holographic specular crest, and blueprint wireframe drafting highlights.
- **Signal Emerald** `#10B981` — Live positive growth pill (+18.4%), status indicator dots, and secondary chart accent inside the materialized UI.
- **Blueprint Slate** `#94A3B8` — Crisp 1px schematic wireframe outlines, dashed grid crosshairs, and dimension ticks prior to shockwave crystallization.

## Typography
- **Workspace Display Sans** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Interface Body Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Prompt & Wireframe Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Edge-to-edge 100vw x 100vh studio canvas with generous breathing room around the tilted 3D workspace plane (occupying ~76% desktop width, ~90% mobile width) and floating glass command bar cleanly layered above the lower-center focal axis; corner chrome pill fixed strictly 16px from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D 3D-projected interface and optical VFX rendering: architectural dot-grid studio backdrop, crisp blueprint schematic wireframe layer with crosshair ticks, rich full-color SaaS dashboard layer (sidebar rail, [BRAND] wordmark badge, [WORKSPACE_TITLE] header, [PRIMARY_METRIC] hero card, smooth multi-stop gradient spline chart, live retention pills, and activity rows), frosted-glass command pill with specular top rim, vector cursor, and luminous indigo-cyan radial shockwave ripple—zero external image URLs.

## Shapes
- Border radius: 20px outer radius on the 3D workspace window frame, 14px on internal KPI and chart cards, 18px pill-bar radius on the floating frosted-glass command bar, 9999px pill radius on the collapsed bottom-right chrome bar, and 16px on the collapsible drawer. (token: `full`)

## Components
- Pure Full-Viewport 3D Shockwave Stage (Fixed 100vw x 100vh viewport (`overflow-hidden select-none`) housing one high-DPI responsive `<canvas>`. Supports aspect framing modes (Full Viewport, 16:9 Widescreen, 9:16 Vertical Reel, 1:1 Square). On desktop (1440x900), displays the full 3-column workspace grid in rich isometric tilt beneath the centered floating glass prompt bar; on mobile (390x844), smoothly adapts the canvas layout to a bold, legible single/two-card vertical hero workspace with oversized readable prompt bar (`>= 14px` scaled text) and zero micro-clutter or horizontal clipping.)
- Procedural Web Audio Keystroke & Shockwave Synth (Invisible audio synthesizer tied to deterministic timeline events, toggled via the compact Volume button inside the bottom-right corner chrome.)
- Floating Bottom-Right Stage Chrome & Live Customize Drawer (Fixed bottom-4 right-4 z-50 wrapper tagged `data-vf-stage-chrome`. Compact single-row pill constrained to `max-w-[calc(100vw-32px)]` with upward-opening scrollable popover (`w-[348px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto`) that never clips on 390x844 mobile.)
- Offline 60fps WebM / 2x PNG Export & Multi-Target Code Panel (Clean tabbed popover with monospace code preview, Copy button with copied confirmation state, and live export progress indicator.)

## Do's and Don'ts
- Don't: Do not surround the 100vw x 100vh studio stage with permanent sidebars, top headers, marketing copy blocks, or footers.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating chrome wrapper and its collapsible drawers.
- Don't: Do not render a blank or unpopulated wireframe at t=0; window.__vfRenderAt(0) and initial paint must immediately show the iconic mid-shockwave transformation frame with both full-color materialized UI and blueprint wireframe visible.
- Don't: Do not pack tiny unreadable UI text or cause overflow/clipping on 390x844 mobile viewports; adapt card density cleanly for mobile.
- Don't: Do not start Web Audio automatically before a user gesture; keep sound muted by default with an accessible mute toggle.
- Don't: Do not use external CDN fonts, external image URLs, stock audio, or backend APIs.
- Don't: Do not include real AI coding tool, OS, browser, or SaaS brand names, recognizable commercial hardware bezels, competitor names, or calendar years/dates anywhere in the UI mock or code tabs.
- Don't: Do not emit source maps (sourcemap: false), always configure base: './' in vite.config.ts, and guarantee zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 6.0s seamless loop exposed via window.__vfRenderAt(t) and carefully phase-aligned so t=0.0s opens directly on the signature mid-shockwave expansion frame (48% radial bloom).
- Choreography breakdown: t=0.0s–1.4s finishes the luminous radial shockwave expansion from 48% to 115% across the 3D perspective UI plane, lifting newly crystallized cards with subtle 6px vertical spring settle and animating the revenue spline curve; t=1.4s–2.0s sweeps a crisp blueprint scanline back across the interface to restore the clean wireframe state; t=2.0s–4.1s animates a sleek vector cursor gliding into the glass command bar and typing [PROMPT_TEXT] character-by-character with blinking caret; t=4.1s–4.55s clicks/presses the glowing Enter trigger with 0.93x tactile detent; t=4.55s–6.0s ignites the radial prismatic shockwave expanding cleanly from 0% to 48% to join t=0.0s seamlessly.
- Dual-layer Canvas 2D offscreen compositing: renders BOTH a razor-sharp architectural Blueprint Wireframe layer and a rich Full-Color 3D Perspective UI layer onto matched offscreen canvases, then composites them via a dynamic radial clip/mask centered on the command bar's Enter keycap topped with an additive multi-ring luminous indigo-cyan shockwave crest, subtle chromatic refraction ring, and flying micro-spark particles.
- Gentle continuous 3D perspective float (subtle pitch/yaw tilt modulation) gives the workspace physical cinema presence without harming text crispness.
- Respects prefers-reduced-motion by presenting the crisp split mid-shockwave hero frame statically while keeping interactive timeline scrubbing, prompt editing, and local export fully operational.

## Imagery
100% procedural Canvas 2D 3D-projected interface and optical VFX rendering: architectural dot-grid studio backdrop, crisp blueprint schematic wireframe layer with crosshair ticks, rich full-color SaaS dashboard layer (sidebar rail, [BRAND] wordmark badge, [WORKSPACE_TITLE] header, [PRIMARY_METRIC] hero card, smooth multi-stop gradient spline chart, live retention pills, and activity rows), frosted-glass command pill with specular top rim, vector cursor, and luminous indigo-cyan radial shockwave ripple—zero external image URLs.

## Tone
Calm workspace clarity meets luminous precision—serene porcelain-mist engineering canvas, crisp frosted glass optics, and satisfying chromatic shockwave physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/prompt-to-ui-shockwave-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
