---
name: "Countdown 3-2-1 Cinema Leader FX"
rounded: "none"
colors:
  silver_halide_obsidian: "#09090B"
  darkroom_matte_slate: "#141417"
  optical_silver_white: "#F4F4F0"
  cinema_tally_red: "#EF4444"
  tungsten_neutral_ash: "#A1A1AA"
  precision_hairline_zinc: "#3F3F46"
  negative_print_paper: "#F3F2EC"
  carbon_ink_print: "#111113"
typography:
  monumental_3_2_1_countdown_numerals_finale_headline: { family: "Space Grotesk Variable", weights: [600, 700] }
  editorial_finale_serif_accent_studio_kicker: { family: "Cormorant Garamond Variable", weights: [500, 600, 700] }
  viewfinder_telemetry_reel_stamp_live_frame_counter_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Adapts seamlessly across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the outer viewfinder L-brackets sit cleanly inset (`5.5%` on desktop, `6%` on narrow 390px mobile), the concentric calibration rings center optically (`outerR = min(width, height) * 0.30`), and corner telemetry badges (`[BRAND]` top-left, `[REEL_CODE]` top-right, live frame counter bottom-left) stay compact and strictly non-overlapping across every aspect ratio."
radius: "Crisp 9999px concentric optical calibration rings, razor-sharp 0px precision crosshair ticks and viewfinder L-brackets, 9999px darkroom frosted floating control pill, 16px Studio popover drawer."
---

# Countdown 3-2-1 Cinema Leader FX — Design System

## Overview
A pure studio-stage 60fps deterministic modern monochrome cinema countdown opener for [BRAND] (finale '[FINALE_HEADLINE]', subtitle '[SUBTITLE]', leader stamp '[REEL_CODE]', accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Crisp precision optical crosshairs, dual concentric calibration rings, a clockwise sweeping 360-degree radar arc, subtle deterministic silver-halide grain, and oversized tabular 3-2-1 numerals are clearly visible from t=0.3s, culminating in an energetic dual-blade mechanical shutter reveal into the customizable editorial finale headline with optional Web Audio 1000Hz studio sync beeps. Includes live editing, Obsidian Dark / Transparent Alpha / Negative Paper stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: Film editors, product launch directors, keynote speakers, live stream producers, and creative engineers needing a razor-sharp monochrome 3-2-1 cinema countdown opener and transparent video overlay.
- Tone: Razor-sharp monochrome editorial cinema: silver-halide obsidian depth, architectural Swiss viewfinder crosshairs, monumental high-contrast typography, mechanical shutter precision, and crisp studio discipline.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Silver-Halide Obsidian** `#09090B` — Default deep darkroom studio backdrop lending dramatic cinema contrast to crisp monochrome hairlines and sweeping radar arcs
- **Darkroom Matte Slate** `#141417` — Subtle vignette bezel depth, mechanical shutter blade surface, and frosted bottom-right control pill fill
- **Optical Silver White** `#F4F4F0` — Default [ACCENT_COLOR] driving oversized 3-2-1 numerals, finale headline, crosshair reticle, and luminous radar sweep arm
- **Cinema Tally Red** `#EF4444` — Optional classic broadcast tally accent swatch and subtle live cue indicator pip
- **Tungsten Neutral Ash** `#A1A1AA` — Tracked editorial subtitles, outer 60-tick dial graduations, viewfinder brackets, and timecode readout
- **Precision Hairline Zinc** `#3F3F46` — Full-span optical crosshair axes, secondary concentric target ring, and fine shutter gate dividers
- **Negative Print Paper** `#F3F2EC` — Optional inverted monochrome editorial print backdrop preset contrasting pitch-black ink crosshairs and numerals
- **Carbon Ink Print** `#111113` — Primary numeral and crosshair ink color when Negative Print Paper backdrop mode is active

## Typography
- **Monumental 3-2-1 Countdown Numerals & Finale Headline** — Space Grotesk Variable (OFL), weights 600/700. Self-host the font files.
- **Editorial Finale Serif Accent & Studio Kicker** — Cormorant Garamond Variable (OFL), weights 500/600/700. Self-host the font files.
- **Viewfinder Telemetry, Reel Stamp, Live Frame Counter, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Adapts seamlessly across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the outer viewfinder L-brackets sit cleanly inset (`5.5%` on desktop, `6%` on narrow 390px mobile), the concentric calibration rings center optically (`outerR = min(width, height) * 0.30`), and corner telemetry badges (`[BRAND]` top-left, `[REEL_CODE]` top-right, live frame counter bottom-left) stay compact and strictly non-overlapping across every aspect ratio.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D monochrome cinema leader graphics: precision optical crosshairs, 4-corner viewfinder L-brackets, dual concentric calibration rings with 60-tick perimeter dial, luminous clockwise sweeping conic radar wedge, oversized tabular 3-2-1 numerals, dual-blade mechanical shutter aperture transition, editorial finale title card, and subtle deterministic silver-halide micro-grain. Zero external images.

## Shapes
- Border radius: Crisp 9999px concentric optical calibration rings, razor-sharp 0px precision crosshair ticks and viewfinder L-brackets, 9999px darkroom frosted floating control pill, 16px Studio popover drawer. (token: `none`)

## Components
- Full-Viewport Monochrome Cinema Countdown Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Zero horizontal scrollbars, zero clipped corner ticks, and zero overlapping pills on 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px zinc border, compact non-wrapping controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, black, or empty frame between t = 0.0s and t = 0.85s or at the loop reset; the crosshair frame, sweeping radar wedge, and oversized tabular numeral '3' must already be crisp, centered, and luminous from t = 0.30s.
- Don't: Do NOT rely on external film-grain videos, PNG overlays, or WebGL; synthesize all optical hairlines, sweeping radar arcs, mechanical shutter blades, and subtle grain purely in deterministic HTML5 Canvas 2D so Transparent Alpha WebM and 2x PNG exports work reliably.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow viewfinder corner labels, edited long finale headlines, or calibration rings to crop or collide with the bottom-right control pill on 1440x900 desktop or 390x844 mobile.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), production dates, or copyright years anywhere in the viewfinder metadata or finale title; use neutral codes like `REEL 01 · 60FPS`.
- Don't: Do NOT mention any real film studios, cinema chains, broadcast standards bodies, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio sync beeps before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 5.5-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load begins smoothly at t = 0.45s so the precision crosshair frame, dual calibration rings, clockwise sweeping radar wedge, and oversized tabular numeral '3' are immediately illuminated, razor-sharp, and centered (ZERO blank or black intro frames!). When prefers-reduced-motion is active, hold crisply at t = 0.45s (classic '3' countdown hero composition).
- Phase 1 (t = 0.00s to 3.00s — 3-2-1 Sweeping Radar Countdown): Divided into three crisp 1.0-second beats (`3` for 0.00s-1.00s, `2` for 1.00s-2.00s, `1` for 2.00s-3.00s). On each beat, a luminous radial sweep arm rotates cleanly 360 degrees clockwise from 12 o'clock trailing a soft graduated translucent conic sector; each integer boundary flashes a crisp concentric cue ring (`120ms` decay), subtly ticks the numeral scale (`1.07 -> 1.00`), increments the tabular viewfinder frame counter, and plays a crisp 1000Hz Web Audio sync beep when unmuted.
- Phase 2 (t = 3.00s to 3.42s — Mechanical Shutter Aperture Reveal): Precision matte-obsidian horizontal split-gate (or polygonal iris) shutter blades snap briskly across the frame (`t = 3.00s -> 3.12s`) with a crisp bright optical slit flash, then peel smoothly open outward (`t = 3.12s -> 3.42s`, `cubic-bezier(0.22, 1, 0.36, 1)`) revealing the monumental editorial finale headline lockup beneath.
- Phase 3 (t = 3.42s to 5.05s — Editorial Finale Title Hold): Presents `[BRAND]` tracked uppercase kicker, auto-fitted `[FINALE_HEADLINE]` with subtle horizontal letter-tracking settle (`+0.06em -> +0.02em`), crisp expanding center hairline divider, and `[SUBTITLE]` framed cleanly inside subtle viewfinder brackets with living micro silver-halide film grain.
- Phase 4 (t = 5.05s to 5.50s — Seamless Mechanical Shutter Reset): Precision shutter blades sweep rapidly across `t = 5.05s -> 5.50s` uncovering the already-illuminated numeral '3' crosshair frame cleanly into `t = 5.50s === 0.00s` with zero lingering black or empty gap.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D monochrome cinema leader graphics: precision optical crosshairs, 4-corner viewfinder L-brackets, dual concentric calibration rings with 60-tick perimeter dial, luminous clockwise sweeping conic radar wedge, oversized tabular 3-2-1 numerals, dual-blade mechanical shutter aperture transition, editorial finale title card, and subtle deterministic silver-halide micro-grain. Zero external images.

## Tone
Razor-sharp monochrome editorial cinema: silver-halide obsidian depth, architectural Swiss viewfinder crosshairs, monumental high-contrast typography, mechanical shutter precision, and crisp studio discipline.

---
— Prompt by VibeFather · https://vibefather.ai/t/countdown-3-2-1-cinema-leader-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
