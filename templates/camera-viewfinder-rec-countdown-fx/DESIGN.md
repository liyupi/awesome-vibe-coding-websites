---
name: "Camera Viewfinder REC Countdown FX"
rounded: "none"
colors:
  monitor_void: "#07080A"
  optical_matte: "#0D1014"
  reticle_white: "#F4F6F8"
  telemetry_slate: "#8B95A5"
  autofocus_emerald: "#10B981"
  tally_crimson: "#EF4444"
  meter_amber: "#F59E0B"
  chrome_glass: "#14181F"
typography:
  display_reveal_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  viewfinder_telemetry_timecode_countdown_numerals_and_code_viewer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
  minimal_drawer_controls_and_labels: { family: "Inter", weights: [400, 500, 600] }
spacing: "Viewport-locked 100vw x 100vh studio canvas with 20px outer margin on desktop (8px on mobile) so the cinema viewfinder monitor fills 88% to 94% of the screen. Internal HUD safe-area inset is 5.5% of canvas dimensions. Floating controls use tight 8px and 12px gaps with 16px corner inset."
radius: "Sharp industrial instrument geometry: 4px corners on cinema monitor frame, 2px on HUD badges and AF reticle corners, 9999px pill radius on compact bottom transport dock and corner trigger pills, 12px on slide-over customization and code drawers."
---

# Camera Viewfinder REC Countdown FX — Design System

## Overview
A full-viewport 60fps cinema optical viewfinder HUD and 3-2-1 rack-focus REC countdown motion studio built with deterministic HTML5 Canvas 2D rendering, procedural Web Audio mechanical shutter synthesis, live parameter editing, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Motion designers, creative developers, product marketers, and independent filmmakers who need a customizable cinema viewfinder countdown opener for launch videos, reels, and title cards.
- Tone: Precision industrial cinema instrument: matte obsidian, razor-sharp optical hairlines, restrained emerald lock telemetry, crimson tally energy, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Monitor Void** `#07080A` — Outer studio surround and cinema monitor chassis background
- **Optical Matte** `#0D1014` — Primary viewfinder screen base field behind volumetric light bokeh
- **Reticle White** `#F4F6F8` — 1px optical corner brackets, crosshairs, telemetry text, and main reveal headline
- **Telemetry Slate** `#8B95A5` — Secondary tick marks, framing guide hairlines, and HUD labels
- **Autofocus Emerald** `#10B981` — Tracking AF lock box, focus confirmed pulse, and healthy stereo meter segments
- **Tally Crimson** `#EF4444` — Blinking REC tally LED, active recording indicator, and audio peak bars
- **Meter Amber** `#F59E0B` — Over-exposure warning ticks, shutter flash warm edge, and -6 dB VU meter band
- **Chrome Glass** `#14181F` — Translucent smoked floating transport bar and collapsible studio drawers with 1px rgba(255,255,255,0.12) border

## Typography
- **Display reveal title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Viewfinder telemetry, timecode, countdown numerals, and code viewer** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.
- **Minimal drawer controls and labels** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-locked 100vw x 100vh studio canvas with 20px outer margin on desktop (8px on mobile) so the cinema viewfinder monitor fills 88% to 94% of the screen. Internal HUD safe-area inset is 5.5% of canvas dimensions. Floating controls use tight 8px and 12px gaps with 16px corner inset.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas 2D graphics — zero photographs, zero stock footage, zero external assets. The optical background beneath the HUD combines soft drifting volumetric studio light shafts, subtle anamorphic bokeh discs, curved lens barrel vignette falloff, deterministic animated monochrome 35mm film grain via precomputed noise tile, and live LUT color grading overlays.

## Shapes
- Border radius: Sharp industrial instrument geometry: 4px corners on cinema monitor frame, 2px on HUD badges and AF reticle corners, 9999px pill radius on compact bottom transport dock and corner trigger pills, 12px on slide-over customization and code drawers. (token: `none`)

## Components
- Full-Viewport Cinema Viewfinder Monitor Stage (Fixed full-viewport container (h-dvh w-screen overflow-hidden bg-[#07080A] flex items-center justify-center p-2 sm:p-5). The monitor frame scales crisply with devicePixelRatio (capped at 2 for live 60fps playback) inside a subtle 1px border-white/10 bezel that fills almost the entire screen on both 1440x900 desktop and 390x844 mobile without clipping or scrollbars.)
- Compact Floating Transport Bar & Corner Studio Chrome (Transport pill positioned at fixed bottom-4 left-1/2 -translate-x-1/2 (on mobile < 640px, compact single row spanning bottom-3 inset-x-3 with scrubber and icon buttons) using bg-[#14181F]/80 backdrop-blur-md border border-white/12 rounded-full px-3 py-1.5 h-10. Corner chrome wrapper positioned at fixed bottom-4 right-4 z-30 with data-vf-stage-chrome attribute and flex items-center gap-1.5.)
- Collapsible Customization & Export Drawer (Floating glass drawer anchored at fixed top-4 right-4 bottom-16 w-[340px] max-w-[calc(100vw-2rem)] z-40 rounded-xl bg-[#11141B]/92 backdrop-blur-xl border border-white/12 shadow-2xl overflow-y-auto p-4. Tagged with data-vf-stage-chrome so it never leaks into clean captures.)
- Collapsible Web / HyperFrames / Remotion Code Drawer (Centered or right-anchored floating panel (max-w-2xl w-[calc(100vw-2rem)] max-h-[80dvh]) with sticky tab bar, Copy button, Close button, and scrollable IBM Plex Mono code viewport with horizontal scroll protection. Tagged with data-vf-stage-chrome.)

## Do's and Don'ts
- Don't: No real camera or cinema manufacturer names, hardware trademarks, or proprietary HUD labels anywhere in UI, copy, presets, or code.
- Don't: No recognizable commercial camera hardware body silhouettes — present a pure optical cinema monitor viewport.
- Don't: No calendar dates, months, or years anywhere in the viewfinder HUD, timecode, slate, or page UI — use purely clip-relative SMPTE timecode (01:00:00:00) and reel/clip numbers.
- Don't: No page header, navbar, hero marketing copy, feature grid, pricing section, or footer surrounding the viewfinder stage — the optical monitor must occupy 85%+ of the viewport.
- Don't: No permanent open sidebars on load — Customization and Code drawers must start collapsed behind compact bottom-right pills marked with data-vf-stage-chrome.
- Don't: No external network requests, no CDN scripts or fonts, no external audio files (.mp3/.wav), no analytics, and no backend API calls.
- Don't: No source maps in production build (build.sourcemap: false) and always configure Vite base: './'.
- Don't: No third-party brand mentions, external watermark badges, or promotional text anywhere in the app or exported code snippets.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers; fail silently and gracefully if MediaRecorder codecs vary.
- Don't: Do not hide content behind IntersectionObserver clip-path reveals; ensure the viewfinder renders vividly on frame 1 at both 1440x900 desktop and 390x844 mobile with zero console errors.

## Motion
- Pure deterministic 6.00-second loop driven by renderViewfinderFrame(ctx, w, h, t, config) at 60fps via requestAnimationFrame delta accumulator, allowing instant frame-accurate pause, scrub, step, PNG snapshot, and WebM capture.
- 0.00s–1.40s Calibration & Focus Acquisition: Corner crop brackets ease inward with cubic-out spring settle; background architectural light shafts and soft anamorphic bokeh drift subtly; emerald AF lock box hunts smoothly between two off-center points, double-pulses at 0.95s, and snaps onto center reticle at 1.20s with AF-LOCK status.
- 1.40s–4.40s 3-2-1 Rack-Focus Countdown: Each one-second beat (3 at 1.40s, 2 at 2.40s, 1 at 3.40s) launches a sweeping 360-degree radar arc around the center reticle, racks the giant tabular mono numeral from synthetic optical defocus (layered low-alpha offset halo + slight scale contraction) into crisp focus in 180ms, pulses the crimson REC dot, shifts the exposure meter needle cleanly toward 0.0 EV, and animates stereo VU meters.
- 4.40s–4.62s Mechanical Shutter Snap: Twin matte-black shutter curtains close across the frame in 65ms, trigger a brief 55ms halation light flash and Web Audio mechanical click-clack transient, and reopen immediately into the locked reveal composition.
- 4.62s–6.00s Cinema Title Reveal: Corner brackets widen gracefully to frame the headline; [TITLE_TEXT] snaps from soft rack-focus bloom into razor clarity with subtle letter-spacing settle, accompanied by hairline horizontal rule wipes, [SUBTITLE_TEXT], and [BRAND] optical slate micro-tag, holding steady before a clean 220ms optical fade-reset at 5.78s.
- Respect prefers-reduced-motion: pause automatic playback on load and render the high-impact locked reveal state (t = 5.10s) with crisp static HUD while preserving full interactive timeline scrubbing, parameter editing, and export.

## Imagery
100% procedural HTML5 Canvas 2D graphics — zero photographs, zero stock footage, zero external assets. The optical background beneath the HUD combines soft drifting volumetric studio light shafts, subtle anamorphic bokeh discs, curved lens barrel vignette falloff, deterministic animated monochrome 35mm film grain via precomputed noise tile, and live LUT color grading overlays.

## Tone
Precision industrial cinema instrument: matte obsidian, razor-sharp optical hairlines, restrained emerald lock telemetry, crimson tally energy, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/camera-viewfinder-rec-countdown-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
