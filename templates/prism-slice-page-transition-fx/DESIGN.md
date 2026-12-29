---
name: "Prism Slice Page Transition FX"
rounded: "none"
colors:
  stark_porcelain: "#F6F6F4"
  carbon_void: "#090A0D"
  signal_vermilion: "#FF3B1F"
  prism_cyan: "#00E5FF"
  prism_magenta: "#FF1F7A"
  architectural_hairline: "#7A7E87"
typography:
  architectural_poster_headlines: { family: "Space Grotesk", weights: [600, 700] }
  scene_descriptors_and_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  swiss_grid_coordinates_timecode_and_code_tabs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh viewport (overflow: hidden) structured on a crisp 12-column Swiss hairline grid (48px outer frame inset desktop, 20px mobile); bottom-right corner chrome pill inset 16px."
radius: "0px razor-sharp optical glass blades and Swiss graphic containers inside the stage; 9999px sleek dark glass pill for collapsed bottom-right chrome; 14px crisp panel for Customize and Code drawers."
---

# Prism Slice Page Transition FX — Design System

## Overview
A pure full-viewport 100vw x 100vh stark architectural studio canvas demonstrating a multi-blade chromatic prism curtain wipe with staggered glass bevel refraction and RGB spectral edge dispersion slicing cleanly between two high-contrast procedural Swiss grid scenes (Light Porcelain and Carbon Void), complete with click-to-cut and drag-to-scrub interaction, deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Frontend developers, design engineers, creative agencies, and video editors building ultra-sharp page route transitions or commercial motion scene cuts.
- Tone: Surgical Swiss modernist engineering—crisp 1px grids, stark black-and-white contrast, precise optical chromatic edges, and zero decorative fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Stark Porcelain** `#F6F6F4` — Scene A crisp Swiss architectural light background
- **Carbon Void** `#090A0D` — Scene B high-contrast obsidian architectural background and floating chrome shell
- **Signal Vermilion** `#FF3B1F` — Swiss signal accent markers, scene geometric anchors, and active timeline scrub fill
- **Prism Cyan** `#00E5FF` — Optical left-edge RGB chromatic dispersion seam and Scene B isometric highlight
- **Prism Magenta** `#FF1F7A` — Optical right-edge RGB chromatic dispersion fringe along active glass blades
- **Architectural Hairline** `#7A7E87` — Structural 12-column hairline grid marks and subtle engineering telemetry

## Typography
- **Architectural poster headlines** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Scene descriptors and drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Swiss grid coordinates, timecode, and code tabs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh viewport (overflow: hidden) structured on a crisp 12-column Swiss hairline grid (48px outer frame inset desktop, 20px mobile); bottom-right corner chrome pill inset 16px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI Swiss architectural scenes and optical glass prism compositing drawn via Canvas 2D offscreen buffers in src/engine/prismEngine.ts: Scene A features a 12-column porcelain architectural grid, monumental Space Grotesk headline, Signal Vermilion modular compass & golden-ratio elevation rings, and technical coordinate callouts; Scene B features an obsidian 12-column grid, glowing alabaster headline, cyan/vermilion isometric prism wireframe blueprint, and refraction index readout. Zero external photos or textures.

## Shapes
- Border radius: 0px razor-sharp optical glass blades and Swiss graphic containers inside the stage; 9999px sleek dark glass pill for collapsed bottom-right chrome; 14px crisp panel for Customize and Code drawers. (token: `none`)

## Components
- Pure Full-Viewport Prism Optical Transition Stage (Fixed 100vw x 100dvh container (overflow: hidden) hosting a DPR-aware Canvas 2D compositor. Responsive Swiss typography and diagram placement adapt cleanly from 1440x900 dual-column desktop grids to stacked 390x844 mobile layouts without overlapping or clipping.)
- Floating Bottom-Right Stage Chrome Pill (Compact single-row pill (height 42px) pinned fixed bottom-4 right-4 z-50, gracefully condensing labels on 390px mobile screens with zero horizontal overflow.)
- Customize Drawer & Offline Media Exporter (Floating 320px dark glass panel (calc(100vw - 32px) mobile) anchored bottom-16 right-4 with tight 12px grid rhythm and sharp focus states.)
- Web / HyperFrames / Remotion Code Drawer (Frosted dark sheet (max-width 640px, max-height 76dvh) with tab pills, JetBrains Mono code viewer, and Esc key dismissal.)

## Do's and Don'ts
- Don't: Do NOT surround the pure 100vw x 100vh transition stage with any permanent top navbar, sidebar, marketing prose, or footer.
- Don't: Do NOT start on a static single scene or blank frame at t=0: frame zero must open right inside the iconic mid-slice chromatic prism wipe showing both scenes and RGB dispersion seams.
- Don't: Do NOT omit data-vf-stage-chrome on the bottom-right floating control pill wrapper and any opened Customize/Export/Code drawer.
- Don't: Do NOT load external fonts, scripts, images, or CDN URLs—and never embed CDN URLs (fonts.googleapis.com, fonts.gstatic.com, unpkg.com, jsdelivr.net, cdnjs.cloudflare.com) inside the copyable Web/HyperFrames/Remotion code snippets.
- Don't: Do NOT reference real architecture firms, software brands, camera brands, competitor names, or calendar dates/years anywhere in copy or code.
- Don't: Do NOT emit source maps (sourcemap: false), leak src/ into dist/, make external network requests, or emit console errors at 1440x900 or 390x844.

## Motion
- Immediate peak mid-slice state at t=0: 7 staggered diagonal prism glass blades are actively sweeping across the center of the viewport right at frame zero, revealing Carbon Void Scene B behind Stark Porcelain Scene A with gleaming glass bevel refraction and vivid Cyan/Magenta RGB dispersion edges—never blank or static.
- Deterministic 6.0s seamless loop via window.__vfRenderAt(t): 0.0s-1.2s completes the A -> B prism cut with staggered cubic-bezier blade deceleration; 1.2s-2.5s crisp hold on Scene B with subtle parallax shimmer on its isometric prism blueprint; 2.5s-4.1s reverse B -> A multi-blade prism wipe with inverted refraction direction; 4.1s-5.1s crisp hold on Scene A; 5.1s-6.0s launches the next A -> B cut to match t=0 seamlessly.
- Live interactive controls: clicking anywhere on the canvas triggers an immediate smooth prism cut to the opposite scene; dragging horizontally scrubs the blade progress directly in real time (0% to 100%) with dynamic velocity-boosted RGB dispersion; pointer tilt shifts specular bevel reflections across active glass edges.
- Prefers-reduced-motion holds the signature balanced 50% diagonal prism split showcasing both scenes and crisp optical seams cleanly without continuous motion.

## Imagery
100% procedural high-DPI Swiss architectural scenes and optical glass prism compositing drawn via Canvas 2D offscreen buffers in src/engine/prismEngine.ts: Scene A features a 12-column porcelain architectural grid, monumental Space Grotesk headline, Signal Vermilion modular compass & golden-ratio elevation rings, and technical coordinate callouts; Scene B features an obsidian 12-column grid, glowing alabaster headline, cyan/vermilion isometric prism wireframe blueprint, and refraction index readout. Zero external photos or textures.

## Tone
Surgical Swiss modernist engineering—crisp 1px grids, stark black-and-white contrast, precise optical chromatic edges, and zero decorative fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/prism-slice-page-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
