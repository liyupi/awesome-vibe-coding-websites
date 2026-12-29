---
name: "Kinetic Glass Speaker Tag Intro FX"
rounded: "full"
colors:
  daylight_alabaster_studio: "#EDF2F8"
  glacial_caustic_mist: "#CFE0F7"
  refractive_glass_frost: "#FFFFFF"
  precision_cobalt_accent: "#2563EB"
  specular_cyan_glint: "#38BDF8"
  broadcast_ink_slate: "#0D1321"
  muted_graphite_role: "#475569"
typography:
  speaker_name_display: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  role_subtitle_ui_controls: { family: "Inter", weights: [400, 500, 600] }
  chapter_pill_timecode: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-bleed 100vw x 100vh pure stage; optical glass speaker tag sized at realistic broadcast proportions (640px x 124px on 1440x900 desktop, fluid calc(100vw - 32px) compact stack on 390x844 mobile) with 22px internal horizontal padding; floating bottom-right pill inset 16px."
radius: "24px optical lens radius on the main speaker glass slab, 14px radius on the left monogram prism block, 9999px pill radius on the chapter tag and bottom-right stage chrome capsule."
---

# Kinetic Glass Speaker Tag Intro FX — Design System

## Overview
A pure full-viewport 100vw x 100vh frosted-daylight studio motion block showcasing a refractive optical-glass speaker lower-third and chapter intro tag for [BRAND], featuring real offscreen-blur glass diffusion, diagonal specular rim sweep, critically-damped spring choreography at deterministic 60fps via window.__vfRenderAt(t), switchable studio/chroma/alpha backdrops, offline 60fps WebM and transparent 2x PNG export, optional crystalline Web Audio, and Web/HyperFrames/Remotion code tabs.

- Audience: YouTube creators, tech podcasters, conference producers, and SaaS founders adding polished speaker lower-thirds and chapter cards to video edits.
- Tone: Luminous, precision-milled optical daylight minimalism with refined broadcast typography and physical spring poise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Alabaster Studio** `#EDF2F8` — Default frosted-daylight canvas base with luminous architectural light wash
- **Glacial Caustic Mist** `#CFE0F7` — Soft drifting optical caustic ribbons refracted smoothly behind the glass lens
- **Refractive Glass Frost** `#FFFFFF` — Translucent multi-layer frosted glass surface fill (64% alpha) and crisp specular top bevel
- **Precision Cobalt Accent** `#2563EB` — Leading spring spine, monogram prism highlight, chapter live bars, and specular rim tint
- **Specular Cyan Glint** `#38BDF8` — Iridescent prismatic edge reflection along diagonal light sweeps
- **Broadcast Ink Slate** `#0D1321` — WCAG AAA high-contrast speaker name typography and crisp hairline icons
- **Muted Graphite Role** `#475569` — Secondary presenter role subtitle and studio divider metadata

## Typography
- **Speaker Name Display** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Role Subtitle & UI Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Chapter Pill & Timecode** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh pure stage; optical glass speaker tag sized at realistic broadcast proportions (640px x 124px on 1440x900 desktop, fluid calc(100vw - 32px) compact stack on 390x844 mobile) with 22px internal horizontal padding; floating bottom-right pill inset 16px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas 2D optical graphics: animated daylight light caustics, subtle architectural studio grid, genuine offscreen-blurred refractive glass panel with layered prismatic bevel strokes, soft multi-stop drop shadows, and a geometric monogram prism — zero external photos or raster assets.

## Shapes
- Border radius: 24px optical lens radius on the main speaker glass slab, 14px radius on the left monogram prism block, 9999px pill radius on the chapter tag and bottom-right stage chrome capsule. (token: `full`)

## Components
- Pure Full-Viewport Frosted Daylight & Optical Glass Stage (Full-screen DPR-aware `<canvas>` (`100vw x 100vh`). On 1440x900 desktop, the glass tag spans ~640px wide centered in the focal composition with ample daylight negative space. On 390x844 mobile portrait, automatically adapts to a crisp 354px wide layout with scaled 22px speaker headline, compact 48px monogram prism, and clean line-wrapped or stacked brand badge so ZERO glyphs clip, overlap, or crowd the bottom-right control pill.)
- Minimal Floating Bottom-Right Control Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-slate-900/12 bg-white/85 text-slate-900 backdrop-blur-md px-3 py-1.5 shadow-xl, fitting cleanly inside `calc(100vw - 32px)` on 390px mobile.)
- Collapsible Live Customize & Transparent Export Drawer (Anchored above the bottom-right pill (`w-[348px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-slate-900/12 bg-white/95 text-slate-900 backdrop-blur-xl p-4 shadow-2xl`).)
- Collapsible Web, HyperFrames & Remotion Code Drawer (Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-slate-900/12 bg-[#0F172A]/96 text-slate-100 backdrop-blur-xl overflow-hidden shadow-2xl`).)

## Do's and Don'ts
- Don't: Do not surround the studio stage with persistent headers, sidebars, marketing paragraphs, testimonials, or footers.
- Don't: Do not omit `data-vf-stage-chrome` on the outer wrapper enclosing the floating bottom-right control pill and all collapsible drawers.
- Don't: Do not start on an empty or hidden frame at t=0; t=0 must open directly on the crisp, full-visibility settled optical-glass speaker tag.
- Don't: Do not use any real people's names, third-party portraits, real conference/brand names, competitor names, calendar dates/years, or external CDN URLs.
- Don't: Do not include checkerboard squares inside the exported transparent PNG when Transparent Alpha mode is selected; clear the export canvas cleanly so the PNG preserves true alpha transparency.
- Don't: Do not auto-play Web Audio on initial load; never emit source maps or backend calls; verify zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 5.0-second seamless broadcast cycle anchored at full high-recognition settled state right at t=0.00s so thumbnails and first paint look immediately iconic.
- Phase 1 (0.00s–2.20s): Hero Settled Dwell — glass card rests poised with +/-2.5px gentle vertical buoyancy, diagonal prismatic specular light beam sweeps cleanly across the glass surface from left to right (0.4s–1.6s), and 4 mini audio-level equalizer bars pulse smoothly inside the chapter badge.
- Phase 2 (2.20s–2.95s): Staggered Wipe Exit — role and name text mask neatly inward with 40ms stagger, glass capsule contracts fluidly along X into the vertical cobalt accent spine, then glides gracefully downward-out.
- Phase 3 (2.95s–3.28s): Clean Daylight Caustic Breath — 330ms visual punctuation showing only the drifting frosted studio caustics.
- Phase 4 (3.28s–5.00s): Critically-Damped Spring Entrance & Settle — accent spine pops upward with tactile physical overshoot (damping ratio 0.72, frequency 14 rad/s), expands horizontally into the refractive glass slab with an edge refraction flare, and reveals the monogram prism, chapter pill, speaker name, role subtitle, and brand lockup cleanly back into exact t=0.00s state.

## Imagery
100% procedural HTML5 Canvas 2D optical graphics: animated daylight light caustics, subtle architectural studio grid, genuine offscreen-blurred refractive glass panel with layered prismatic bevel strokes, soft multi-stop drop shadows, and a geometric monogram prism — zero external photos or raster assets.

## Tone
Luminous, precision-milled optical daylight minimalism with refined broadcast typography and physical spring poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-glass-speaker-tag-intro-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
