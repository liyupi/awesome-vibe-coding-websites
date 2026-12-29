---
name: "3D Exploded UI Layers Reveal FX"
rounded: "full"
colors:
  daylight_studio_mist: "#EEF3FA"
  pure_porcelain_highlight: "#F9FBFF"
  architectural_cobalt: "#2563EB"
  optical_cyan: "#0EA5E9"
  deep_indigo_signal: "#6366F1"
  slate_obsidian_ink: "#0F172A"
  technical_graphite: "#475569"
typography:
  layer_callout_titles_brand_stamp: { family: "Space Grotesk", weights: [500, 600, 700] }
  plane_ui_details_pin_subtitles: { family: "Inter", weights: [400, 500, 600] }
  elevation_millimeter_ticks_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100vh studio canvas; 3D stack occupies the balanced center-left optical anchor leaving generous breathing room for the left vertical elevation ruler and right-side horizontal feature pin column; bottom-right control pill pinned at exact 16px inset (bottom-4 right-4)."
radius: "22px rounded-rectangle 3D glass planes with crisp beveled edges, 10px frosted feature pin badges, and 9999px floating control bar."
---

# 3D Exploded UI Layers Reveal FX — Design System

## Overview
Build a full-viewport 100vw x 100vh isometric 3D exploded frosted-glass UI layers motion stage for [BRAND] using Three.js WebGL plus a synchronized 2D architectural HUD overlay (and graceful 2D isometric fallback), featuring 4 code-textured glass interface planes exploding smoothly along the vertical Z-axis with floating measurement ticks, vertical data signal beams, crisp feature pins, subtle Web Audio chimes, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: Product designers, developer-tool founders, creative engineers, and launch video producers showcasing layered software architecture, AI pipelines, or modular platform stacks.
- Tone: Architectural frosted-daylight clarity: crisp studio daylight cyclorama, translucent glass refractions, calibrated cobalt-cyan-indigo layer hierarchy, precision drafting ticks, calm physical inertia.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Studio Mist** `#EEF3FA` — Primary frosted-daylight radial cyclorama canvas backdrop
- **Pure Porcelain Highlight** `#F9FBFF` — Upper studio key light gradient and frosted glass specular rim
- **Architectural Cobalt** `#2563EB` — Layer 04 primary accent, top UI highlights, and active pin beacons
- **Optical Cyan** `#0EA5E9` — Layer 03 orchestration routing pulses and vertical data beams
- **Deep Indigo Signal** `#6366F1` — Layer 02 telemetry sparklines and elevation tick accents
- **Slate Obsidian Ink** `#0F172A` — Layer 01 runtime foundation structure and crisp WCAG AAA callout typography
- **Technical Graphite** `#475569` — Elevation ruler numbers, leader lines, and secondary pin subtitles (WCAG AA)

## Typography
- **Layer Callout Titles & Brand Stamp** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Plane UI Details & Pin Subtitles** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Elevation Millimeter Ticks & Indices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh studio canvas; 3D stack occupies the balanced center-left optical anchor leaving generous breathing room for the left vertical elevation ruler and right-side horizontal feature pin column; bottom-right control pill pinned at exact 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js frosted-glass geometry paired with high-DPI Canvas 2D UI surface textures (command strip, node routing graph, latency telemetry charts, runtime cache grid) and synchronized 2D vector drafting overlays. Zero external 3D models, HDRIs, or images.

## Shapes
- Border radius: 22px rounded-rectangle 3D glass planes with crisp beveled edges, 10px frosted feature pin badges, and 9999px floating control bar. (token: `full`)

## Components
- Full-Bleed Frosted-Daylight Studio Stage (Fixed full-viewport container (w-screen h-screen overflow-hidden relative bg-[#EEF3FA]) layering the transparent Three.js WebGL canvas directly beneath the crisp synchronized 2D architectural HUD overlay canvas, both scaled cleanly for 1440x900 desktop and 390x844 mobile viewports.)
- Four Stacked 3D Frosted-Glass Interface Planes (Centered isometric perspective camera (35deg FOV, crisp studio 3-point directional + hemisphere lighting) framed cleanly with safe responsive camera distance on both wide 16:9 and portrait 390x844 / 9:16 screens.)
- Projected 2D Elevation Ruler & Feature Callout Pins (Dynamically clamps and adapts pin offsets on narrow 390px mobile viewports (compact badges beneath/beside the stack) so no text ever clips or overlaps.)
- Synthesized Web Audio Glass & Hydraulic Soundscape (Headless sound module toggled via a minimal speaker button inside the bottom-right floating stage pill.)
- Floating Bottom-Right Stage Chrome Pill, Stack Customizer & Export/Code Suite (Fixed bottom-4 right-4 z-50 wrapper carrying data-vf-stage-chrome="" and max-w-[calc(100vw-32px)], keeping all popovers inside the tagged wrapper so card thumbnails and hover videos capture pure zero-chrome 3D artwork.)

## Do's and Don'ts
- Don't: No backend, API calls, external 3D models, HDRIs, image URLs, CDN scripts, or analytics.
- Don't: Never surround the 3D studio stage with permanent headers, navbars, sidebars, marketing copy, or footers.
- Don't: Never render a blank or unexploded tiny stack at t=0; t=0 must open directly on the dramatic full-size exploded isometric 3D hero posture with all 4 glass planes and pins clearly visible.
- Don't: Never omit preserveDrawingBuffer: true on the Three.js WebGLRenderer, or exported PNG/WebM frames may appear blank.
- Don't: Never omit data-vf-stage-chrome on the outer bottom-right floating control wrapper and its popovers.
- Don't: Never mirror commercial operating system UI silhouettes, real hardware frames, brand trademarks, competitor names, or calendar dates/years.
- Don't: Never rely on Math.random() in frame updates; every plane elevation, particle beam, and camera angle must be a pure function of t.
- Don't: Never emit source maps (build.sourcemap: false) and always configure Vite base: './'.

## Motion
- Deterministic 6.0s seamless loop via window.__vfRenderAt(t) at 60fps.
- Iconic t=0.0s hero frame: opens directly in full isometric exploded posture (100% vertical spread across all 4 glass planes) with subtle ambient float, glowing vertical signal beams passing between planes, crisp left-side elevation measurement ticks (+00mm to +126mm), and all 4 right-side feature callout pins cleanly anchored.
- 0.0s to 2.1s: Hero exploded showcase with gentle cinema camera azimuth orbit (-14deg to +10deg), subtle staggered harmonic buoyancy on each plane, and luminous cyan/cobalt data packets rising cleanly along 4 vertical optical rails.
- 2.1s to 3.3s: Synchronized hydraulic spring collapse brings all 4 glass planes smoothly down into a compact flush architectural crystal stack (14% spacing) while elevation ruler ticks contract and pins subtly dim into compact index dots.
- 3.3s to 4.1s: Compact unified slab hold with a luminous diagonal specular studio light sheen sweeping smoothly across Layer 04 and subtle camera push-in.
- 4.1s to 5.6s: Staggered spring explosion lifts Layer 04 first, followed at 90ms intervals by Layers 03, 02, and 01 with crisp damped overshoot, expanding vertical guide rails, animating elevation millimeter counters, and popping feature callout pins smoothly back into locked focus at 6.0s == 0.0s.
- Respect prefers-reduced-motion by pausing auto-playback at the iconic exploded t=0.0s hero posture while keeping scrubbing, live editing, and exports enabled.

## Imagery
100% procedural Three.js frosted-glass geometry paired with high-DPI Canvas 2D UI surface textures (command strip, node routing graph, latency telemetry charts, runtime cache grid) and synchronized 2D vector drafting overlays. Zero external 3D models, HDRIs, or images.

## Tone
Architectural frosted-daylight clarity: crisp studio daylight cyclorama, translucent glass refractions, calibrated cobalt-cyan-indigo layer hierarchy, precision drafting ticks, calm physical inertia.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-exploded-ui-layers-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
