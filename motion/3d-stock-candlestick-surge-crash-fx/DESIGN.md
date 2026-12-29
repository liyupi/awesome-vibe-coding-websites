---
name: "3D Stock Candlestick Surge/Crash FX"
rounded: "none"
colors:
  terminal_obsidian: "#05070B"
  deep_grid_slate: "#0B111A"
  grid_cyan_line: "#163547"
  luminous_emerald: "#10F5A0"
  volt_lime_highlight: "#B8FF3C"
  alert_coral_crimson: "#FF3B5C"
  thermal_amber: "#FF9A3C"
  telemetry_white: "#F2F7FB"
  muted_signal_steel: "#7E93A8"
typography:
  display_event_callouts: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_controls_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_telemetry_code_export: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "Full-viewport zero-chrome studio stage (100vw x 100vh, overflow-hidden). The live 60fps canvas fills at least 90% of the viewport with crisp 16:9 safe framing; the floating corner chrome dock sits 16px from the bottom-right edge with compact 8px/12px internal rhythm."
radius: "Sharp technical chamfers and crisp 8px–12px radii on HUD badges and corner glass pills; 0px beveled geometric edges on 3D extruded candlestick prisms."
---

# 3D Stock Candlestick Surge/Crash FX — Design System

## Overview
A pure-stage 60fps isometric 3D financial candlestick surge and flash-crash motion FX studio built around a deterministic Canvas 2D volumetric renderer, tabular monospace telemetry HUD, synthesized Web Audio tension foley, local 60fps WebM and 2x PNG alpha export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Motion designers, data storytellers, video essay creators, and fintech product teams who need high-impact 3D market breakout and crash graphics ready to customize and export directly from the browser.
- Tone: High-precision institutional fintech terminal meets kinetic neon cinema — crisp, volumetric, tactile, zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Terminal Obsidian** `#05070B` — Primary full-viewport stage background and solid canvas backdrop
- **Deep Grid Slate** `#0B111A` — Isometric floor horizon surface and elevated studio drawer backing
- **Grid Cyan Line** `#163547` — Perspective floor grid lines, price depth rails, and subtle HUD hairlines
- **Luminous Emerald** `#10F5A0` — Bullish 3D candlestick faces, surge laser beam, upward sparks, and breakout glow
- **Volt Lime Highlight** `#B8FF3C` — Specular top bevel caps on breakout candles and high-energy kinetic accents
- **Alert Coral Crimson** `#FF3B5C` — Bearish candlestick faces, flash-crash cascade bars, warning rings, and crash laser beam
- **Thermal Amber** `#FF9A3C` — Secondary volatility halo on flash-crash climax and active warning indicator
- **Telemetry White** `#F2F7FB` — Primary tabular price numerals, ticker display, and high-contrast callout titles
- **Muted Signal Steel** `#7E93A8` — Secondary axis labels, unit indicators, and subtle studio chrome controls

## Typography
- **Display & Event Callouts** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio Controls & Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular Telemetry & Code Export** — JetBrains Mono (OFL), weights 400/500/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-chrome studio stage (100vw x 100vh, overflow-hidden). The live 60fps canvas fills at least 90% of the viewport with crisp 16:9 safe framing; the floating corner chrome dock sits 16px from the bottom-right edge with compact 8px/12px internal rhythm.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn HTML5 Canvas 2D isometric 3D volumetric prisms, specular bevel edges, luminous grid floor reflections, glowing moving-average energy ribbon, laser tracker beam, particle field, and vector telemetry HUD. Zero external images, stock photos, or CDN requests.

## Shapes
- Border radius: Sharp technical chamfers and crisp 8px–12px radii on HUD badges and corner glass pills; 0px beveled geometric edges on 3D extruded candlestick prisms. (token: `none`)

## Components
- Pure Full-Viewport 3D Candlestick Motion Stage (Full-screen locked viewport (w-screen h-screen overflow-hidden relative bg-[#05070B] flex items-center justify-center). The primary <canvas> uses logical 1920x1080 coordinates scaled crisply with devicePixelRatio and responsive containment so the entire isometric composition, telemetry HUD, right price rail, and climax callout remain completely unobstructed and legible at both 1440x900 desktop and 390x844 mobile.)
- Corner Studio Control Dock (data-vf-stage-chrome) (Single compact horizontal pill row on desktop (max-height 44px, frosted obsidian glass rgba(11,17,26,0.82) with 1px rgba(255,255,255,0.12) border and backdrop-blur-md), wrapping gracefully into a tidy 2-row compact dock on 390px mobile without overflowing horizontally.)
- Collapsible Live Customization Drawer (inside data-vf-stage-chrome) (Fixed floating panel (w-[320px] max-w-[calc(100vw-32px)] max-h-[calc(100vh-96px)] overflow-y-auto right-4 bottom-16) with high-contrast dark slate inputs, crisp focus rings, and zero page layout shift.)
- Copyable Web / HyperFrames / Remotion Code Drawer (inside data-vf-stage-chrome) (Centered or right-anchored floating panel (w-[580px] max-w-[calc(100vw-32px)] max-h-[75vh]) with tab bar, JetBrains Mono code viewport with horizontal scroll, and copy status indicator.)

## Do's and Don'ts
- Don't: Do NOT add top headers, marketing hero sections, feature grids, testimonials, pricing tables, or footers around the motion stage — keep 90%+ of the viewport dedicated to the pure 60fps animation stage.
- Don't: Do NOT forget data-vf-stage-chrome='true' on the corner control dock and its collapsible drawers so preview captures stay 100% zero-chrome.
- Don't: Do NOT use real stock tickers, real companies, real exchanges, or real video/social/editing platform brand names anywhere in UI, defaults, comments, or code snippets.
- Don't: Do NOT display any calendar dates, years, or historical timestamps anywhere in the UI or inside the canvas HUD (use bar indices B-01..B-18 and relative session telemetry only).
- Don't: Do NOT make any external network requests — zero CDN fonts, zero remote scripts, zero remote images, zero remote audio files.
- Don't: Do NOT fake PNG or WebM exports — 2x PNG must genuinely download a rendered 3840x2160 PNG (preserving alpha channel when Backdrop = Alpha) and 60fps WebM must genuinely record and download a real MediaRecorder WebM blob.
- Don't: Do NOT emit source maps in production (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Do NOT leave the canvas blank on frame 0 or under prefers-reduced-motion; render rich foundation candles at t = 0.00, start live mount at t = 0.56 so the hero climax is immediately visible, and freeze at the crisp climax frame t = 0.72 under prefers-reduced-motion.

## Motion
- Deterministic 6.0-second (360-frame at 60fps) renderAt(t) timeline loop with zero drift and instant frame scrubbing.
- Start initial live playback at t = 0.56 on mount (or static climax preview t = 0.72 when prefers-reduced-motion is active) so the first rendered screen immediately showcases extruded volumetric candles, glowing tracker beam, pulsing shockwave rings, and the event callout bubble before seamlessly cycling from t = 0.00.
- Sequential elastic overshoot extrusion across 18 isometric candlesticks (first 8 foundation bars always visible from t = 0.00, bars 9–18 cascading dynamically from t = 0.04 to t = 0.54, climax surge/crash bar firing at t = 0.54–0.64).
- Smooth cubic-bezier virtual camera push-in (1.0x to 1.22x) panning toward the climax candle tip with subtle damped micro-shake impulse at impact (t = 0.58–0.65) and smooth pull-back before loop reset.
- Triple concentric radar shockwave rings expanding from the climax candle crown with additive neon bloom, synchronized with directional particle sparks and a spring-scaled callout badge tethered by a chamfered leader line.

## Imagery
100% procedural code-drawn HTML5 Canvas 2D isometric 3D volumetric prisms, specular bevel edges, luminous grid floor reflections, glowing moving-average energy ribbon, laser tracker beam, particle field, and vector telemetry HUD. Zero external images, stock photos, or CDN requests.

## Tone
High-precision institutional fintech terminal meets kinetic neon cinema — crisp, volumetric, tactile, zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-stock-candlestick-surge-crash-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
