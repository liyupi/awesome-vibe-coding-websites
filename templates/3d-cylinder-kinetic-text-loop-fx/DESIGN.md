---
name: "3D Cylinder Kinetic Text Loop FX"
rounded: "none"
colors:
  graphite_stage_void: "#090A0C"
  swiss_calibration_grid: "#1B1E26"
  titanium_white_ink: "#F5F7FA"
  vermilion_signal: "#FF3B1D"
  recessed_steel: "#6B7384"
  porcelain_alternate_canvas: "#F4F3EE"
typography:
  hero_cylinder_display: { family: "Syne", weights: [700, 800] }
  secondary_kinetic_band_ui: { family: "Space Grotesk", weights: [500, 700] }
  telemetry_ring_timecode: { family: "JetBrains Mono", weights: [400, 600] }
spacing: "Full-bleed 100vw x 100vh stage with zero outer margins; floating corner control pill pinned 16px from bottom and right viewport edges; collapsible drawer constrained to 340px width on desktop and calc(100vw - 32px) on mobile with 16px internal padding."
radius: "Sharp architectural 2px corners on grid calibration marks and aspect crop overlays; sleek 9999px capsule radius on the bottom-right control pill and 14px radius on the collapsible floating drawer."
---

# 3D Cylinder Kinetic Text Loop FX — Design System

## Overview
A pure full-viewport 100vw x 100vh studio motion block rendering a tilted, multi-band 3D rotating cylindrical typographic loop for [BRAND] on a stark Swiss architectural grid stage, complete with deterministic 60fps renderAt(t) playback, live phrase/material/tilt customization, offline 60fps WebM and 2x PNG export, optional synthesized Web Audio, and copyable Web, HyperFrames, and Remotion code.

- Audience: Product marketers, motion designers, indie founders, and video editors producing launch films, reels, and hero title sequences.
- Tone: Razor-sharp, architectural, industrial-precision Swiss motion design with zero marketing clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Graphite Stage Void** `#090A0C` — Primary full-viewport architectural studio background canvas
- **Swiss Calibration Grid** `#1B1E26` — Razor-thin 48px orthographic background grid lines and registration crosshairs
- **Titanium White Ink** `#F5F7FA` — High-contrast front-face cylinder display typography and specular rim highlight
- **Vermilion Signal** `#FF3B1D` — Signature accent for cylinder phrase dividers, optical registration ticks, and active UI indicators
- **Recessed Steel** `#6B7384` — Back-face inner cylinder wall letters and secondary axis telemetry markers
- **Porcelain Alternate Canvas** `#F4F3EE` — Light print-studio preset background for instant dark-ink reversal

## Typography
- **Hero Cylinder Display** — Syne (OFL), weights 700/800. Self-host the font files.
- **Secondary Kinetic Band & UI** — Space Grotesk (OFL), weights 500/700. Self-host the font files.
- **Telemetry Ring & Timecode** — JetBrains Mono (OFL), weights 400/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh stage with zero outer margins; floating corner control pill pinned 16px from bottom and right viewport edges; collapsible drawer constrained to 340px width on desktop and calc(100vw - 32px) on mobile with 16px internal padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas 2D rendering using baked high-resolution offscreen typographic strips, mathematical 3D perspective strip warping, subtle procedural SVG/Canvas film grain, and Swiss registration crosshairs — zero external image URLs or bitmaps.

## Shapes
- Border radius: Sharp architectural 2px corners on grid calibration marks and aspect crop overlays; sleek 9999px capsule radius on the bottom-right control pill and 14px radius on the collapsible floating drawer. (token: `none`)

## Components
- Pure Full-Viewport 3D Cylinder Studio Stage (Fixed full-screen `<canvas>` scaled to `window.devicePixelRatio` (capped at 2x for performance). On 1440x900 desktop, cylinder diameter spans ~68% of viewport width with crisp vertical separation between the 3 tiers. On 390x844 mobile portrait, responsive projection scales cylinder radius to fit 92% of width with adjusted focal distance and balanced vertical spacing so all three bands read with bold high-contrast legibility and zero clipping or overlap.)
- Minimal Floating Bottom-Right Control Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/15 bg-[#0E1015]/85 backdrop-blur-md px-3 py-1.5 shadow-2xl. On 390px mobile screens, compacts the scrubber width cleanly and caps max-width to `calc(100vw - 32px)` with zero horizontal overflow.)
- Collapsible Live Customize & Offline Export Drawer (Anchored above the bottom-right pill (`w-[340px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-white/15 bg-[#0E1015]/95 backdrop-blur-xl p-4`). Clean 11px uppercase monospace section labels and crisp 32px touch-friendly inputs.)
- Collapsible Web, HyperFrames & Remotion Code Drawer (Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-white/15 bg-[#0E1015]/95 backdrop-blur-xl overflow-hidden`). Segmented 3-tab header, monospace scrollable code viewport (`12px` JetBrains Mono), and pinned copy footer.)

## Do's and Don'ts
- Don't: Do not add any persistent top header, navigation bar, sidebar, footer, marketing headline block, or pricing card around the studio canvas.
- Don't: Do not omit `data-vf-stage-chrome` on the outer wrapper containing the floating bottom-right control pill and its collapsible Customize, Export, and Code drawers.
- Don't: Do not start on a blank, black, or faded-out frame at t=0; the full illuminated 3D typographic cylinder must render crisply on first paint and at window.__vfRenderAt(0).
- Don't: Do not include any calendar dates, years, real brand names, competitor names, or external image/font/script CDN URLs.
- Don't: Do not auto-play Web Audio on page load; audio context must only start after an explicit user click on the mute/unmute toggle.
- Don't: Do not ship source maps or backend API calls; build must output clean static minified assets to dist/ via npm run build with zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 6.0-second seamless phase loop where band 1 rotates clockwise by exactly 1 full turn, band 2 (hero) rotates counter-clockwise by 1 full turn, and band 3 rotates clockwise by 1 full turn so t=0 and t=6.0 match seamlessly.
- True 3D cylindrical projection: slice each offscreen typography ribbon into 120 vertical strips mapped onto (x = R * sin(theta), y = bandY, z = R * cos(theta)), apply X-pitch (-14deg default) and Z-roll (-9deg default) rotation matrices, perspective-divide by (focalLength + z), and paint strictly back-to-front.
- Procedural specular light sweep modulates front-face strip brightness via pow(max(0, cos(theta - lightAngle)), 6) plus a subtle 1.5px chromatic vermilion edge glint along grazing tangents (|sin(theta)| > 0.88).
- Smooth sinusoidal vertical breathing (+/- 4px) and live spring-damped transitions when users scrub time or toggle material presets; respects prefers-reduced-motion by holding the crisp t=0 hero angle until Play is clicked.

## Imagery
100% procedural HTML5 Canvas 2D rendering using baked high-resolution offscreen typographic strips, mathematical 3D perspective strip warping, subtle procedural SVG/Canvas film grain, and Swiss registration crosshairs — zero external image URLs or bitmaps.

## Tone
Razor-sharp, architectural, industrial-precision Swiss motion design with zero marketing clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-cylinder-kinetic-text-loop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
