---
name: "3D Browser Window Flythrough FX"
rounded: "full"
colors:
  void_obsidian: "#05070D"
  browser_slate: "#0E1320"
  card_graphite: "#161D30"
  rim_hairline: "#2A3652"
  luminous_cyan: "#38BDF8"
  fintech_indigo: "#6366F1"
  signal_mint: "#34D399"
  ice_pearl: "#F1F5F9"
  telemetry_mist: "#8B99B5"
typography:
  dashboard_headlines_floating_3d_callout_badges_caption: { family: "Space Grotesk", weights: [500, 600, 700] }
  dashboard_card_copy_sidebar_items_collapsible_studio_drawer: { family: "Inter", weights: [400, 500, 600] }
  kpi_figures_address_bar_url_clip_timecode_code_export: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) occupying 85%+ of the viewport. Perspective focal length, camera distance, and browser aspect framing adapt automatically to min(width, height) and portrait vs landscape ratios so the entire tilted 3D browser window, Z-elevated badges, and bottom caption stay cleanly framed with zero corner clipping and zero horizontal overflow on both 1440×900 desktop and 390×844 mobile. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile)."
radius: "3D browser chassis features crisp 18px machined rounded corners with beveled luminous edge layers; internal KPI cards use 12px corners; floating 3D callout badges use 14px dark glass corners; bottom-right studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners."
---

# 3D Browser Window Flythrough FX — Design System

## Overview
A pure full-viewport 60fps 3D camera flythrough motion studio over a glowing SaaS browser dashboard frame for [BRAND]. Features isometric perspective sweeps across live-animated KPI spline charts, rising histogram bars, spotlighted feature cards, and Z-elevated floating metric callout badges with simulated depth-of-field tilt, procedural Web Audio synth rise, editable product title/domain/metrics/accent, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: SaaS founders, fintech product marketers, motion designers, and creative engineers creating high-craft 60fps 3D UI showcase trailers and transparent overlay renders.
- Tone: Precision dark SaaS, luminous fintech glass, cinematic camera choreography, crisp, and razor-sharp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#05070D` — Deep precision-dark studio chamber backdrop behind the glowing 3D browser window
- **Browser Slate** `#0E1320` — Extruded obsidian browser bezel and dark glass dashboard canvas interior
- **Card Graphite** `#161D30` — Elevated KPI card tiles, left workspace rail, and floating 3D badge glass panels
- **Rim Hairline** `#2A3652` — 1px luminous beveled browser edges, chart gridlines, and specular window border
- **Luminous Cyan** `#38BDF8` — Primary spline curve luminescence, floating badge laser tethers, and spotlight beam
- **Fintech Indigo** `#6366F1` — Secondary area-chart ambient fill, depth-of-field chamber glow, and specular sheen
- **Signal Mint** `#34D399` — Positive delta indicator pills, active live system pulse, and rising bar highlights
- **Ice Pearl** `#F1F5F9` — Crisp dashboard KPI numerals, floating callout headlines, and browser title typography
- **Telemetry Mist** `#8B99B5` — Address bar domain text, epoch axis labels, subtle [CAPTION], and compact control pill labels

## Typography
- **Dashboard headlines, floating 3D callout badges & caption** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Dashboard card copy, sidebar items & collapsible studio drawer** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **KPI figures, address bar URL, clip timecode & code export** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) occupying 85%+ of the viewport. Perspective focal length, camera distance, and browser aspect framing adapt automatically to min(width, height) and portrait vs landscape ratios so the entire tilted 3D browser window, Z-elevated badges, and bottom caption stay cleanly framed with zero corner clipping and zero horizontal overflow on both 1440×900 desktop and 390×844 mobile. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: luminous dark-obsidian studio light cone, precision isometric grid halo, true 3D perspective-projected extruded SaaS browser chassis with animated offscreen hi-DPI KPI charts, spline glow curves, vertical histogram bars, feature cards, Z-elevated glass callout badges with vertical laser tethers, diagonal glass refraction sweeps, simulated optical depth-of-field vignette, and 36 seeded drifting ambient motes.

## Shapes
- Border radius: 3D browser chassis features crisp 18px machined rounded corners with beveled luminous edge layers; internal KPI cards use 12px corners; floating 3D callout badges use 14px dark glass corners; bottom-right studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners. (token: `full`)

## Components
- Full-Viewport 3D Browser Flythrough Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Responsive camera zoom and framing scale smoothly to viewport width and height so both 1440×900 desktop and 390×844 mobile keep the entire tilted 3D browser frame, Z-elevated badges, and bottom caption completely uncropped with zero horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guides.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; adapts cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px) with zero horizontal overflow. Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not include any real web browser brand names, SaaS trademarks, payment networks, or video-editing software names anywhere in the dashboard UI, presets, code, or generated snippets.
- Don't: Do not display any calendar dates, month names, years, or wall-clock timestamps inside the dashboard chart axes, activity feed, or studio HUD — use only abstract epoch codes (E01–E12) and clip playback timecode (07.2s / 09.0s).
- Don't: Do not add any top navigation bar, persistent sidebar, marketing copy sections, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not place any VibeFather branding or credit directly on the motion stage; tuck the optional [CREDIT] link strictly inside the collapsible drawer footer.
- Don't: Do not mention any competitor platforms or external video-tool brands anywhere in the UI, comments, or exported snippets.
- Don't: Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside renderAt(elapsedSec) — keep camera kinematics, dashboard chart animation, specular sweeps, and ambient motes 100% deterministic.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Don't: Do not allow clipped 3D browser corners, unreadable badges, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps 9.0-second seamless 3D flythrough sequence via renderAt(ctx, width, height, elapsedSec, state): plays smoothly across low-angle approach, isometric KPI sweep, macro focal tilt, and hero overview hold.
- Act I (0.00s–1.80s) Low-Angle Rim Approach: camera glides smoothly from a dramatic low left-front vantage past the illuminated beveled browser edge and glowing address pill ([APP_DOMAIN]), awakening the [BRAND] workspace sidebar and top KPI tiles with subtle staggered glow.
- Act II (1.80s–4.50s) Isometric KPI Chart & Callout Rise: camera sweeps diagonally across the browser deck as the luminous cyan-indigo spline area chart draws seamlessly from E01 to E12, vertical throughput bars rise smoothly, and three Z-elevated floating glass callout badges ([PRIMARY_KPI], [SECONDARY_KPI], and '14ms P99') spring vertically off the dashboard plane with vertical laser tether lines and soft projected shadows.
- Act III (4.50s–6.75s) Macro Feature Spotlight & Depth-of-Field Sweep: camera banks smoothly across the highlighted feature telemetry cards with a moving optical spotlight beam, soft foreground/background depth-of-field tilt framing, and a broad diagonal iridescent specular light sweep across the browser glass.
- Act IV (6.75s–8.35s) Hero Isometric Overview Hold: camera eases back into a balanced 3/4 floating showcase framing the entire glowing browser window, all three elevated callout badges hovering gently in harmonic phase, subtle floor reflection bloom, and the clean fade-in of [CAPTION] beneath.
- Act V (8.35s–9.00s) Seamless Loop Reset: graceful camera level & luminance continuity back to Act I; prefers-reduced-motion opens directly paused on the iconic hero isometric overview frame (elapsedSec = 7.20s) with complete KPI charts, elevated callout badges, and razor-sharp typography.

## Imagery
100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: luminous dark-obsidian studio light cone, precision isometric grid halo, true 3D perspective-projected extruded SaaS browser chassis with animated offscreen hi-DPI KPI charts, spline glow curves, vertical histogram bars, feature cards, Z-elevated glass callout badges with vertical laser tethers, diagonal glass refraction sweeps, simulated optical depth-of-field vignette, and 36 seeded drifting ambient motes.

## Tone
Precision dark SaaS, luminous fintech glass, cinematic camera choreography, crisp, and razor-sharp.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-browser-window-flythrough-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
