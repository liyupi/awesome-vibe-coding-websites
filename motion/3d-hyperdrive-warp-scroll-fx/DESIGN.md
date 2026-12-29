---
name: "3D Hyperdrive Warp Scroll FX"
rounded: "none"
colors:
  void_obsidian: "#05070B"
  carbon_slate: "#0E131D"
  tactical_cyan: "#00F0FF"
  laser_crimson: "#FF2A4B"
  signal_ice: "#F2F6FA"
  telemetry_steel: "#7B8CA3"
typography:
  hero_display_lock_in: { family: "Chakra Petch", weights: [600, 700] }
  control_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  hud_reticle_timecode_and_code_tabs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh viewport with zero outer scrollbars (overflow: hidden); optical safe framing inset 48px desktop / 20px mobile inside the canvas; bottom-right corner chrome pill pinned 16px from bottom and right edges."
radius: "0px-4px chamfered tactical cuts inside canvas HUD geometry; 9999px sleek pill shell for collapsed corner chrome bar; 14px crisp frosted surface for expanded Customize and Code drawers with 1px rgba(242,246,250,0.12) hairlines."
---

# 3D Hyperdrive Warp Scroll FX — Design System

## Overview
A pure full-viewport 100vw x 100vh studio stage presenting an interactive 3D WebGL/Canvas hyperdrive starfield and chamfered geometric light-tunnel warp portal that reacts to wheel scroll, pointer tilt, and hold-to-boost overdrive while locking a razor-sharp display headline into tactical focus, paired with a deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Creative developers, motion designers, esports and gaming studios, and hardware launch teams needing an immediately deployable 3D warp title sequence for both live web heroes and rendered video intros.
- Tone: Razor-sharp, high-velocity tactical precision; futuristic broadcast craft with zero visual clutter or cheesy neon haze.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#05070B` — Pure full-bleed studio stage background canvas
- **Carbon Slate** `#0E131D` — Floating corner pill surface, customize drawer panel, and deep tunnel wall depth
- **Tactical Cyan** `#00F0FF` — Primary geometric light-tunnel frames, leading star streaks, and focus brackets
- **Laser Crimson** `#FF2A4B` — Overdrive surge shockwaves, crimson warp streaks, chromatic dispersion fringes, and active scrub accent
- **Signal Ice** `#F2F6FA` — Razor-sharp hero lock-in typography and high-contrast reticle marks
- **Telemetry Steel** `#7B8CA3` — Secondary monospace coordinate ticks and subtle control labels

## Typography
- **Hero display lock-in** — Chakra Petch (OFL), weights 600/700. Self-host the font files.
- **Control drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **HUD reticle, timecode, and code tabs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh viewport with zero outer scrollbars (overflow: hidden); optical safe framing inset 48px desktop / 20px mobile inside the canvas; bottom-right corner chrome pill pinned 16px from bottom and right edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural 3D perspective projection drawn directly on a HiDPI canvas: radial depth-sorted starfield with velocity-stretched luminous tails and RGB chromatic edge fringes, 18 glowing chamfered octagonal/hexagonal/diamond tunnel rings with subtle perspective floor/ceiling guide rails, central portal core glow, expanding arrival shockwave ring, hairline corner HUD brackets, and crisp canvas-rendered hero typography. Zero external images or textures.

## Shapes
- Border radius: 0px-4px chamfered tactical cuts inside canvas HUD geometry; 9999px sleek pill shell for collapsed corner chrome bar; 14px crisp frosted surface for expanded Customize and Code drawers with 1px rgba(242,246,250,0.12) hairlines. (token: `none`)

## Components
- Pure Full-Viewport 3D Warp Studio Stage (Fixed 100vw x 100dvh root container (overflow: hidden) hosting a DPR-aware responsive canvas that recalculates focal length and responsive typography sizing smoothly across 1440x900 desktop and 390x844 mobile without clipping or crowding.)
- Floating Bottom-Right Stage Chrome Pill (Wrapped in a root container with the exact HTML attribute data-vf-stage-chrome, fixed at bottom-4 right-4 z-50, single-row flex layout (height 42px) that compresses gracefully on 390px mobile screens (hiding text labels on narrow viewports while keeping >=36px hit targets and zero horizontal overflow).)
- Live Customize Drawer & Offline Exporter (Floating glass card (width 320px desktop, calc(100vw - 32px) mobile, max-height 72dvh with subtle internal scroll) positioned bottom-16 right-4 with clean 12px grid spacing and high-contrast accessible form controls.)
- Web / HyperFrames / Remotion Code Drawer (Centered or right-docked frosted dark sheet (max-width 640px, max-height 76dvh) with tab bar, monospace syntax-tinted code block in JetBrains Mono, and sticky header close button (Esc to close).)

## Do's and Don'ts
- Don't: Do NOT surround the 100vw x 100vh motion stage with any permanent top navbar, marketing hero text, feature grid, sidebar, or footer.
- Don't: Do NOT open on a blank, black, or faded-out frame at t=0: the 3D starfield, glowing chamfered tunnel gates, and centered hero title lock-in must be vividly rendered right from t=0.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the bottom-right floating control pill wrapper and any opened Customize/Export/Code drawer.
- Don't: Do NOT load external fonts, scripts, images, or CDN links—and do NOT include any CDN URLs (fonts.googleapis.com, fonts.gstatic.com, unpkg.com, jsdelivr.net, cdnjs.cloudflare.com) inside the copyable Web/HyperFrames/Remotion code snippets.
- Don't: Do NOT use real game studios, esports brands, sci-fi franchises, competitor names, or calendar dates/years anywhere in copy, HUD telemetry, or code examples.
- Don't: Do NOT emit source maps (sourcemap: false), copy src/ into dist/, make external network requests, or throw console errors at 1440x900 or 390x844.

## Motion
- Immediate active t=0 state: 18 concentric chamfered octagonal tunnel gates and 1,400 depth-projected star streaks already rushing toward the viewer at warp velocity while the centered hero title lock-in stands crisp and illuminated—never blank or faded to zero.
- Deterministic 6.0s seamless loop via window.__vfRenderAt(t): 0.0s-1.8s high-speed tactical cruise; 1.8s-3.6s overdrive warp surge (speed ramps to 3.4x, star streaks elongate, FOV widens, RGB fringe expands); 3.6s-5.2s spring-damped arrival shockwave and razor-sharp title lock-in with horizontal laser sheen; 5.2s-6.0s smooth phase re-entry to t=0.
- Live interactive physics layered cleanly over playback: mouse wheel accelerates/reverses warp velocity with exponential spring recovery; pointer position shifts 3D vanishing point parallax (+/-12%) and banks camera roll (+/-5deg); pointer press-and-hold engages manual overdrive boost and fires an arrival shockwave on release.
- Prefers-reduced-motion freezes tunnel progression on the crispest hero lock-in composition at t=0.6s while preserving full interactive scrub, customization, and export.

## Imagery
100% procedural 3D perspective projection drawn directly on a HiDPI canvas: radial depth-sorted starfield with velocity-stretched luminous tails and RGB chromatic edge fringes, 18 glowing chamfered octagonal/hexagonal/diamond tunnel rings with subtle perspective floor/ceiling guide rails, central portal core glow, expanding arrival shockwave ring, hairline corner HUD brackets, and crisp canvas-rendered hero typography. Zero external images or textures.

## Tone
Razor-sharp, high-velocity tactical precision; futuristic broadcast craft with zero visual clutter or cheesy neon haze.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-hyperdrive-warp-scroll-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
