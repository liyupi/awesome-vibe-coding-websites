---
name: "Bauhaus Kinetic Grid Opener Motion"
rounded: "none"
colors:
  warm_drafting_paper: "#F5F2EA"
  archival_stone_sheet: "#EAE4D6"
  primary_crimson: "#D62828"
  primary_cobalt: "#1D4ED8"
  cadmium_yellow: "#EAB308"
  pitch_ink_black: "#111111"
  drafting_rail_graphite: "#2B2A27"
  muted_stone_slate: "#6B665C"
  emerald_sync_confirm: "#059669"
typography:
  monumental_asymmetric_bauhaus_poster_headline: { family: "Space Grotesk", weights: [600, 700] }
  controls_popover_inputs_presets_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  construction_rail_coordinates_detent_angle_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh warm drafting paper (#F5F2EA) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the precision Bauhaus poster composition sits centered inside an asymmetric 6x4 architectural grid occupying ~84% width x ~80% height: the top-left 3x2 cells form an inviolable Typography Anchor Zone ('FORM FOLLOWS MOTION' + thick 4px pitch-black rule + subtitle), while the right 3x4 cells and bottom-left 3x2 cells form the active geometric playfield framed by crisp 1px construction rails and coordinate markers. On 9:16 and 390x844 portrait mobile, the layout reflows into a balanced vertical 4x6 modernist poster grid (top 2 full-width rows house crisp 3-line stacked Space Grotesk headline + rule + subtitle with generous breathing room; bottom 4x4 geometric matrix runs all interlocking circle/square/triangle rotations cleanly with zero overlap, >= 12px rail codes, and >= 72px bottom safe clearance above the compact capsule). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px razor-sharp architectural corners on all Bauhaus grid cells, squares, triangles, and framing rules (true geometric modernism); 999px full circles on primary discs and bottom-right floating action capsule; 14px crisp corners on the dark-ink Controls/Export popover; 8px on palette chips, inputs, and code drawer tabs."
---

# Bauhaus Kinetic Grid Opener Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed warm archival drafting paper (#F5F2EA) 60fps deterministic Bauhaus geometric kinetic grid motion opener featuring primary crimson (#D62828), cobalt (#1D4ED8), cadmium yellow (#EAB308), and pitch ink black (#111111) interlocking primitives gliding and rotating 90 degrees across crisp 1px construction rails. At t = 0.00s, the dramatic asymmetric Bauhaus poster composition is ALREADY locked, bold, and richly balanced—featuring oversized geometric Space Grotesk display typography ('[HEADLINE]', default 'FORM FOLLOWS MOTION'), a thick black architectural underline rule, crisp '[SUBTITLE]' caption, hairline construction grid lines, crosshair registration marks, and vividly colored circle, quarter-arc, square, and right-triangle blocks arranged in an iconic modernist grid. Over a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the geometric modules execute four sharp 90-degree mechanical rotations and orthogonal rail slides with spring-detent locking while strictly honoring a protected typography zone so zero shapes ever collide with the headline on desktop or mobile. On initial load, only the live 60fps Bauhaus poster stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Design studios, motion directors, creative agencies, museum exhibitions, and product founders seeking museum-grade modernist kinetic title openers.
- Tone: Museum-grade modernist precision — tactile warm drafting paper, uncompromising primary crimson/cobalt/cadmium pigments, pitch-black geometric grotesque type, hairline engineering rails, and crisp clockwork detents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Drafting Paper** `#F5F2EA` — Full-bleed 100dvh archival paper studio canvas with subtle procedural cotton fiber texture
- **Archival Stone Sheet** `#EAE4D6` — Subtle alternating drafting grid cells and matte inset poster sheet backing
- **Primary Crimson** `#D62828` — Signature Bauhaus full circle, sliding disc, and dominant warm geometric accent
- **Primary Cobalt** `#1D4ED8` — Interlocking quarter-arc, structural square module, and cold primary counterbalance
- **Cadmium Yellow** `#EAB308` — Rotating 45-degree right triangle, diagonal prism accent, and active popover highlight
- **Pitch Ink Black** `#111111` — Monumental Space Grotesk headline ink, heavy architectural divider bars, solid geometric blocks, and bottom-right capsule shell
- **Drafting Rail Graphite** `#2B2A27` — Crisp 1px construction grid rails, millimeter tick notches, and precision crosshair registration nodes
- **Muted Stone Slate** `#6B665C` — Secondary grid coordinate markings (A1–D3), angle telemetry, and folio captions
- **Emerald Sync Confirm** `#059669` — Subtle active playback dot and Code Drawer copied check indicator

## Typography
- **Monumental Asymmetric Bauhaus Poster Headline** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Controls Popover Inputs, Presets & Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Construction Rail Coordinates, Detent Angle Readout & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm drafting paper (#F5F2EA) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the precision Bauhaus poster composition sits centered inside an asymmetric 6x4 architectural grid occupying ~84% width x ~80% height: the top-left 3x2 cells form an inviolable Typography Anchor Zone ('FORM FOLLOWS MOTION' + thick 4px pitch-black rule + subtitle), while the right 3x4 cells and bottom-left 3x2 cells form the active geometric playfield framed by crisp 1px construction rails and coordinate markers. On 9:16 and 390x844 portrait mobile, the layout reflows into a balanced vertical 4x6 modernist poster grid (top 2 full-width rows house crisp 3-line stacked Space Grotesk headline + rule + subtitle with generous breathing room; bottom 4x4 geometric matrix runs all interlocking circle/square/triangle rotations cleanly with zero overlap, >= 12px rail codes, and >= 72px bottom safe clearance above the compact capsule). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D Bauhaus geometric modernist poster on warm cotton drafting paper (#F5F2EA): hairline 1px construction grid rails, corner registration crosshairs, millimeter vernier ticks, solid matte primary crimson (#D62828), cobalt (#1D4ED8), cadmium yellow (#EAB308), and pitch black (#111111) circles, quarter-arcs, half-moons, squares, and 45-degree triangles, plus razor-sharp geometric grotesque display type. Zero external photos, bitmaps, or trademarked art-school marks.

## Shapes
- Border radius: 0px razor-sharp architectural corners on all Bauhaus grid cells, squares, triangles, and framing rules (true geometric modernism); 999px full circles on primary discs and bottom-right floating action capsule; 14px crisp corners on the dark-ink Controls/Export popover; 8px on palette chips, inputs, and code drawer tabs. (token: `none`)

## Components
- Full-Bleed Drafting Paper Bauhaus Kinetic Grid Stage (Fixed 100vw x 100dvh warm drafting paper (#F5F2EA) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (balanced vertical 4x6 modernist grid with >= 72px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Palette, Headline & Export Popover (Fixed bottom-16 right-4 z-40 dark-ink architectural popover (bg-[#141413]/96 backdrop-blur-2xl border border-[#F5F2EA]/16 rounded-2xl p-4 shadow-2xl text-[#F5F2EA]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#111111]/97 backdrop-blur-2xl border-l border-[#F5F2EA]/14 text-[#F5F2EA] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed warm drafting paper (#F5F2EA) 100dvh stage must center the Bauhaus geometric poster grid at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty paper canvas or faded-in blank screen during t = 0.00s–0.80s: the asymmetric Bauhaus grid, bold 'FORM FOLLOWS MOTION' typography, hairline construction rails, and all primary crimson/cobalt/yellow/black geometric blocks MUST already be locked, crisp, and vibrant at frame 0.
- Don't: NEVER allow rotating or sliding geometric blocks to overlap, clip, or collide with the headline or subtitle typography at ANY timestamp t in [0, 8.0) on either 1440x900 desktop or 390x844 mobile.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real museums, art institutions as trademarks, design software brands, or real studios, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, balanced vertical 4x6 poster geometry on 390x844 mobile with >= 12px rail labels and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderBauhausFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), using mathematically clamped spring-detent easing so every 90-degree rotation and orthogonal rail slide lands with taut clockwork authority.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.90s): NEVER open on blank paper or faded-in shapes! At t = 0.00s, the entire asymmetric Bauhaus poster grid is ALREADY locked, vibrant, and razor-sharp: bold pitch-black 'FORM FOLLOWS MOTION' headline, thick 4px divider bar, crisp subtitle, 1px hairline construction rails with corner '+' crosshairs, and every primary crimson circle, cobalt quarter-arc, cadmium yellow right triangle, and black split-square module sitting crisply in Formation I.
- Detent 1 — 90-Degree Quarter-Turn Lock (0.90s–2.50s): Interlocking cobalt quarter-arc, cadmium yellow right-triangle, and black concentric half-moon blocks execute a synchronized crisp 90-degree clockwise mechanical rotation around their cell centers while the primary crimson disc glides one full grid column along its horizontal construction rail, snapping cleanly at t = 1.65s while the rail telemetry updates cleanly to '090° · PHASE 02'.
- Detent 2 — Orthogonal Interlock Swap (2.50s–4.20s): The cobalt square and cadmium yellow triangle exchange neighboring cells along perpendicular hairline rails with zero overlap, while the black arch rotates 180 degrees to frame the crimson disc into an iconic dual-form Bauhaus emblem, locking crisply at t = 3.35s ('180° · PHASE 03').
- Detent 3 — Diagonal Expansion & Pigment Rule Sweep (4.20s–6.10s): Geometric primitives counter-rotate 90 degrees into a stepped diagonal modernist staircase as a subtle hairline compass arc sweeps across the geometric playfield and the 4px horizontal accent bar under the headline flashes a tight crimson-cobalt-yellow pigment trim pulse ('270° · PHASE 04').
- Detent 4 — Precision Return to Frame Zero (6.10s–8.00s): Every module completes its final 90-degree rotation (360° ≡ 0°) and glides smoothly along hairline rails back into exact Formation I by t = 7.40s ('000° · PHASE 01'), holding poised through t = 8.00s for an invisible loop. Under prefers-reduced-motion: reduce, pause deterministically at t = 0.00s Formation I while scrubber, custom text inputs, and exports remain fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D Bauhaus geometric modernist poster on warm cotton drafting paper (#F5F2EA): hairline 1px construction grid rails, corner registration crosshairs, millimeter vernier ticks, solid matte primary crimson (#D62828), cobalt (#1D4ED8), cadmium yellow (#EAB308), and pitch black (#111111) circles, quarter-arcs, half-moons, squares, and 45-degree triangles, plus razor-sharp geometric grotesque display type. Zero external photos, bitmaps, or trademarked art-school marks.

## Tone
Museum-grade modernist precision — tactile warm drafting paper, uncompromising primary crimson/cobalt/cadmium pigments, pitch-black geometric grotesque type, hairline engineering rails, and crisp clockwork detents.

---
— Prompt by VibeFather · https://vibefather.ai/t/bauhaus-kinetic-grid-opener-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
