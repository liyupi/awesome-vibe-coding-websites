---
name: "Elastic KPI Odometer Reveal Motion"
rounded: "full"
colors:
  obsidian_void: "#070B0E"
  instrument_chassis: "#10171D"
  machined_rim: "#1E2B34"
  phosphor_emerald: "#00E5A0"
  solar_amber: "#FFB020"
  crisp_titanium: "#F2F7F9"
  slate_steel: "#8FA4B2"
typography:
  display_odometer_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  telemetry_readouts_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport desktop studio grid (100dvh, zero wasted chrome): 56px top bar, flexible centered cinema stage with 24px breathing margin and 68px timeline dock below, paired with a fixed 348px right parameter inspector; stacks cleanly on mobile (< 1024px) with cinema stage and timeline above full-width inspector controls."
radius: "20px outer KPI card chassis, 10px recessed mechanical digit drum windows, 12px studio control groups, 8px segmented switches and export buttons, full pill (9999px) delta badge and playhead handle."
---

# Elastic KPI Odometer Reveal Motion — Design System

## Overview
A standalone atomic 60fps motion studio for [BRAND] centered on one high-craft mechanical KPI odometer counter and glowing sparkline reveal. Visitors immediately watch the [METRIC_LABEL] card roll cleanly into [METRIC_VALUE] at 60fps on an interactive cinema stage, scrub the deterministic timeline, edit metric copy, curve shapes, palettes, and spring physics in a compact inspector, capture offline 60fps WebM video or 2x transparent PNG frames, and copy clean multi-engine motion code.

- Audience: Founders, product marketers, video creators, and designers crafting metric callouts for product launch videos, social clips, and investor presentations.
- Tone: Precision dark-room motion instrument — focused, tactile, zero marketing fluff, every pixel dedicated to the stage and its parameters.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#070B0E` — Primary workspace background and deep cinema stage canvas
- **Instrument Chassis** `#10171D` — Machined KPI odometer card surface, top bar, and parameter inspector panels
- **Machined Rim** `#1E2B34` — 1px architectural card borders, recessed digit drum grooves, and control hairlines
- **Phosphor Emerald** `#00E5A0` — Primary hero luminescence: sparkline stroke and fill glow, delta pill accent, active playhead, and primary export CTA
- **Solar Amber** `#FFB020` — Secondary hero accent: odometer roller index ticks, leading sparkline comet beacon, and overshoot specular glints
- **Crisp Titanium** `#F2F7F9` — High-contrast odometer numerals, card headline, and active button labels
- **Slate Steel** `#8FA4B2` — Secondary captions, timeline frame markers, and parameter form labels

## Typography
- **Display & Odometer Numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI Body** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry Readouts & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport desktop studio grid (100dvh, zero wasted chrome): 56px top bar, flexible centered cinema stage with 24px breathing margin and 68px timeline dock below, paired with a fixed 348px right parameter inspector; stacks cleanly on mobile (< 1024px) with cinema stage and timeline above full-width inspector controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure Canvas2D procedural visual engineering — recessed cylindrical odometer drums with vertical specular shading, finely calibrated micro-ticks, anti-aliased Bezier sparkline ribbons, radial ambient blooms, and crisp Lucide vector UI icons; zero raster photos or external images.

## Shapes
- Border radius: 20px outer KPI card chassis, 10px recessed mechanical digit drum windows, 12px studio control groups, 8px segmented switches and export buttons, full pill (9999px) delta badge and playhead handle. (token: `full`)

## Components
- Compact Studio Top Bar (Fixed 56px full-width header bar in #10171D with 1px bottom border #1E2B34, horizontal flex space-between, 16px horizontal padding on mobile and 24px on desktop. On 390px viewports, text labels on secondary icon buttons compact cleanly so zero buttons wrap or cause horizontal overflow.)
- Centered Atomic Cinema Stage (Centered inside the primary left studio workspace column (flex-1 min-w-0) with deep #070B0E backdrop and subtle radial grid dots. Canvas scales proportionally via CSS aspect-ratio and devicePixelRatio (clamped to 2) so 16:9, 9:16, and 1:1 fit comfortably without page scroll on 1440x900 desktop and cleanly inside 390px mobile width.)
- Deterministic Timeline Scrubber Dock (Horizontal glass-rimmed dock bar (#10171D, 1px #1E2B34 border, 12px radius) matching the stage width with >= 44px touch target buttons on mobile and full pointer/touch scrubbing across the track.)
- Live Parameter Inspector Sidebar (Right-hand 348px scrollable inspector rail on desktop (>= 1024px) separated by a 1px #1E2B34 divider; collapses cleanly below the timeline dock as a full-width stacked control sheet on mobile/tablet (< 1024px) with zero horizontal overflow.)
- Multi-Engine Code Export Drawer (Right slide-over drawer (max-width 620px on desktop, full-screen sheet on 390px mobile) in #0B1116 with JetBrains Mono 13px code block, line numbers, horizontal scroll inside the code pre element only, and keyboard Escape dismissal.)

## Do's and Don'ts
- Don't: Do not include any external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, or fonts.googleapis.com) anywhere in index.html, CSS, TypeScript, or inside generated HTML+GSAP / Remotion TSX / React Motion code snippets.
- Don't: Do not use href="./" or bare directory links; use href="#" with preventDefault or real button elements for all studio actions.
- Don't: Do not mention VibeFather (except the optional [CREDIT] footer slot), never use the phrase 'Vibe Motion', and never name any third-party motion platform or competitor.
- Don't: Do not include real company names, stock tickers, commercial hardware bezels, OS window frames, or calendar dates and years anywhere in default metrics, presets, or UI chrome.
- Don't: Do not turn this into a multi-section marketing landing page; keep the entire experience an atomic, single-effect 60fps cinema stage and parameter studio.
- Don't: Do not fake WebM or PNG export: wire real offline 60fps WebM recording via canvas.captureStream(60) + MediaRecorder (recording one full deterministic t=0..1 pass with vp9/vp8 codec fallback) and real 2x transparent PNG capture via offscreen Canvas2D toBlob('image/png').
- Don't: Do not emit source maps in production (sourcemap: false) and do not exceed 20 MB in dist/.
- Don't: Do not trigger Web Audio before a user click gesture, and do not ignore prefers-reduced-motion.
- Don't: Do not allow horizontal overflow or clipped buttons at 390x844 mobile or 1440x900 desktop, and ensure zero console errors.

## Motion
- Deterministic t in [0, 1] 60fps clock driven by requestAnimationFrame with configurable cycle duration (1.6s to 5.0s, default 3.0s) and seamless looping.
- Staggered mechanical odometer reels (t = 0.08 to 0.72): each numeric slot spins smoothly through multiple 0-9 revolutions with right-to-left 28ms column stagger, subtle vertical streak blur proportional to angular velocity, and tunable elastic spring overshoot (0% to 55%) before locking dead-center.
- Synchronized cubic-Bezier sparkline reveal (t = 0.24 to 0.80): smooth telemetry path draws left-to-right with luminous phosphor emerald gradient fill underneath and a bright Solar Amber leading comet dot.
- Card arrival and specular finish (t = 0.00 to 0.16 and 0.64 to 0.88): subtle 20px vertical lift, 1px diagonal metallic sheen sweep across the bezel, delta badge spring pop, and endpoint pulse ring.
- Under prefers-reduced-motion: reduce, auto-loop pauses on the settled hero frame (t = 0.92) so every number and sparkline is immediately legible while still allowing manual scrubbing and on-demand Replay.

## Imagery
100% pure Canvas2D procedural visual engineering — recessed cylindrical odometer drums with vertical specular shading, finely calibrated micro-ticks, anti-aliased Bezier sparkline ribbons, radial ambient blooms, and crisp Lucide vector UI icons; zero raster photos or external images.

## Tone
Precision dark-room motion instrument — focused, tactile, zero marketing fluff, every pixel dedicated to the stage and its parameters.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-kpi-odometer-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
