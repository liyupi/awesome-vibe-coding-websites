---
name: "Kinetic Split-Word Headline Slam Motion"
rounded: "none"
colors:
  pitch_obsidian_stage: "#08080A"
  graphite_hairline_grid: "#1A1A20"
  acid_lime_slab: "#C8FF00"
  signal_vermilion_accent: "#FF3B30"
  pure_chalk_display_ink: "#F7F7F5"
  knock_out_slab_ink: "#0B0B0E"
  carbon_panel_surface: "#131318"
  hairline_steel_stroke: "#2D2D36"
  muted_telemetry_slate: "#8E8E98"
  signal_emerald_confirm: "#10B981"
typography:
  monumental_split_word_slam_headlines: { family: "Archivo Black", weights: [400] }
  controls_popover_presets_secondary_sub_badges: { family: "Space Grotesk", weights: [500, 700] }
  swiss_grid_coordinates_beat_telemetry_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh pitch obsidian (#08080A) stage with zero page scroll and zero permanent top/side/bottom bars. The Swiss poster frame occupies ~88% width and ~82% height on 1440x900 desktop with crisp symmetrical margins and generous inner breathing room around the stacked two-line monumental headline; on 9:16 and 390x844 mobile, the poster frame reserves >= 72px safe bottom clearance above the collapsed bottom-right floating capsule and dynamically measures every headline string via ctx.measureText() so zero characters ever clip or overflow horizontally. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px razor-sharp Swiss brutalist corners on the poster border, grid hairlines, and acid lime / vermilion highlight slabs; 999px sleek pill on the collapsed bottom-right floating action capsule; 14px on the Controls/Export popover; 8px on popover controls, inputs, and code tabs."
---

# Kinetic Split-Word Headline Slam Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed pitch obsidian (#08080A) 60fps deterministic motion block showcasing a high-energy brutalist-Swiss kinetic split-word headline slam. Crisp hairline grid divisions, precision corner registration crosshairs, and high-voltage acid lime (#C8FF00) and vermilion (#FF3B30) highlight ink slabs frame four monumental two-word kinetic beats ([BEAT_1] 'BUILD FASTER', [BEAT_2] 'ZERO BOILERPLATE', [BEAT_3] '60FPS CRAFT', [BEAT_4] 'SHIP GLOBAL') across a seamless 7.2s loop. Crucially, Beat 1 ('BUILD FASTER') is ALREADY boldly visible, centered, sharp, and unclipped right from t = 0.00s through t = 1.40s so the very first frame hits like a finished Swiss launch poster before slamming through elastic whole-word mask wipes, micro-camera impact shake, gesture-gated Web Audio sub-bass thump SFX, and deterministic window.__vfSeek(t). On initial load, only the live looping 60fps typography stage occupying >= 80% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Startup founders, launch marketers, design engineers, creative directors, and developer-tool teams creating high-impact brutalist typography trailers, keynote stings, and social announcement reels.
- Tone: Brutalist, razor-sharp, Swiss-engineered, kinetic, and explosive — stark pitch obsidian canvas cut by surgical grid hairlines, acid lime and vermilion ink slabs, and heavy grotesque impact typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian Stage** `#08080A` — Full-bleed 100dvh canvas surround and void behind the Swiss structural grid frame
- **Graphite Hairline Grid** `#1A1A20` — 1px Swiss structural column divisions, horizontal baseline guides, and recessed registration boxes
- **Acid Lime Slab** `#C8FF00` — Primary high-voltage brutalist highlight block behind kinetic power words, beat progress fill, and active capsule accents
- **Signal Vermilion Accent** `#FF3B30` — Secondary Swiss kinetic slab highlight, corner registration crosshairs, impact flash ticks, and live active pulse dot
- **Pure Chalk Display Ink** `#F7F7F5` — Monumental uppercase Archivo Black headline characters on dark obsidian
- **Knock-Out Slab Ink** `#0B0B0E` — Ultra-crisp inverted dark headline ink stamped directly onto Acid Lime and Vermilion highlight blocks
- **Carbon Panel Surface** `#131318` — Collapsed bottom-right floating action capsule, Controls/Export popover, and Code drawer background
- **Hairline Steel Stroke** `#2D2D36` — Precision 1px Swiss outer poster border, corner brackets, input borders, and code drawer divider
- **Muted Telemetry Slate** `#8E8E98` — Monospace coordinate markers, beat index readouts ('01 / 04'), and secondary popover labels
- **Signal Emerald Confirm** `#10B981` — Code drawer copied check state and offline export completion indicator

## Typography
- **Monumental Split-Word Slam Headlines** — Archivo Black (OFL), weights 400. Self-host the font files.
- **Controls Popover, Presets & Secondary Sub-Badges** — Space Grotesk (OFL), weights 500/700. Self-host the font files.
- **Swiss Grid Coordinates, Beat Telemetry & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh pitch obsidian (#08080A) stage with zero page scroll and zero permanent top/side/bottom bars. The Swiss poster frame occupies ~88% width and ~82% height on 1440x900 desktop with crisp symmetrical margins and generous inner breathing room around the stacked two-line monumental headline; on 9:16 and 390x844 mobile, the poster frame reserves >= 72px safe bottom clearance above the collapsed bottom-right floating capsule and dynamically measures every headline string via ctx.measureText() so zero characters ever clip or overflow horizontally. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D brutalist-Swiss kinetic typography poster on pitch obsidian (#08080A): precision 6-column (4-column on mobile) architectural hairline grid, corner '+' registration crosshairs, razor-sharp acid lime (#C8FF00) and vermilion (#FF3B30) ink highlight slabs, bold Archivo Black knock-out display type with subtle hollow wire-stroke kinetic echo on Beat 3, crisp JetBrains Mono header/footer telemetry strip, and segmented impact timeline rule. Zero external images, zero bitmaps, and zero third-party logos.

## Shapes
- Border radius: 0px razor-sharp Swiss brutalist corners on the poster border, grid hairlines, and acid lime / vermilion highlight slabs; 999px sleek pill on the collapsed bottom-right floating action capsule; 14px on the Controls/Export popover; 8px on popover controls, inputs, and code tabs. (token: `none`)

## Components
- Full-Bleed Obsidian 60fps Kinetic Headline Slam Stage (Fixed 100vw x 100dvh pitch obsidian (#08080A) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 80% focal dominance across 1440x900 desktop and 390x844 mobile (with >= 72px bottom safe clearance above the floating capsule on mobile) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px tall and compact icon-only width on 390x844 mobile with zero horizontal overflow.)
- On-Demand Kinetic Controls & Export Popover (Fixed bottom-16 right-4 z-40 dark carbon panel (bg-[#131318]/96 backdrop-blur-2xl border border-[#2D2D36] rounded-[14px] p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0D0D11]/96 backdrop-blur-2xl border-l border-[#2D2D36] with sticky tab header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed pitch obsidian (#08080A) 100dvh stage must center the brutalist Swiss headline slam at >= 80% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER start on a blank, dark, or mid-wipe clipped frame during t = 0.00s–0.80s: Beat 1 ('BUILD FASTER') MUST be completely visible, sharp, centered, and unclipped right at t = 0.00s, and NEVER clip characters mid-glyph horizontally on any frame.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real brand names, agency trademarks, or competitors (no Nike, Apple, Linear, Stripe, Vercel, Figma), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, zero text overflow, and >= 72px bottom safe clearance above the compact floating capsule on 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 7.2-second loop (432 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderKineticSlamFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every word displacement, slab wipe, camera shake vector, and Swiss grid flash is 100% reproducible.
- Four punchy 1.80-second kinetic beats across the 7.2s loop with IMMEDIATE HERO VISIBILITY AT FRAME 0: Beat 1 (0.00s–1.80s) opens at t = 0.00s with [BEAT_1] ('BUILD FASTER') ALREADY fully landed, crisp, unclipped, and commanding the stage (performing only a tight 0.18s damped spring settle micro-bounce and kinetic lime slab shimmer while holding cleanly readable through t = 1.44s), so frame 0 and early thumbnails look like an unmistakable finished brutalist launch keyframe.
- Elastic split-word slam transitions (each transition occurs cleanly in the 0.36s window between beats: 1.44s–1.80s, 3.24s–3.60s, 5.04s–5.40s, 6.84s–7.20s): outgoing Top Word shoots left-up while Bottom Word shears right-down inside strict full-line clip boxes (NEVER slicing a letter mid-glyph during hold frames), immediately followed by the incoming Top Word and Bottom Word slamming vertically from opposing clip masks with overshoot spring easing (backOut 1.45) and staggered 48ms word offset.
- Damped micro-camera impact shake and Swiss slab snap: at each beat impact (1.68s, 3.48s, 5.28s, 7.08s, plus a crisp subtle settle pulse at 0.04s), the entire Swiss poster frame experiences a deterministic exponentially decayed translational impulse (dx/dy <= 7px * shakeIntensity over 200ms) paired with crisp expanding corner registration brackets, a 110ms vermilion reticle flash, and an overshooting acid lime or vermilion highlight ink block snapping cleanly behind the emphasized word.
- Synchronized brutalist grid telemetry: a continuous razor-sharp lime progress bar tracks each beat's 1.80s cadence along the lower Swiss rule alongside a crisp 4-segment beat indicator ('01'..'04') and live frame readout; under prefers-reduced-motion: reduce, pause deterministically at the crisp peak hero frame of Beat 1 (t = 0.35s) while keeping scrubbing, beat jump pills, presets, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D brutalist-Swiss kinetic typography poster on pitch obsidian (#08080A): precision 6-column (4-column on mobile) architectural hairline grid, corner '+' registration crosshairs, razor-sharp acid lime (#C8FF00) and vermilion (#FF3B30) ink highlight slabs, bold Archivo Black knock-out display type with subtle hollow wire-stroke kinetic echo on Beat 3, crisp JetBrains Mono header/footer telemetry strip, and segmented impact timeline rule. Zero external images, zero bitmaps, and zero third-party logos.

## Tone
Brutalist, razor-sharp, Swiss-engineered, kinetic, and explosive — stark pitch obsidian canvas cut by surgical grid hairlines, acid lime and vermilion ink slabs, and heavy grotesque impact typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-split-word-headline-slam-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
