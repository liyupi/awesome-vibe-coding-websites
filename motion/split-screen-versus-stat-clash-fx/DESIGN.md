---
name: "Split-Screen Versus Stat Clash FX"
rounded: "none"
colors:
  tactical_void: "#06080C"
  carbon_tactical_panel: "#0D121B"
  stark_grid_wire: "#1A2535"
  electric_cyan: "#00E5FF"
  ice_volt_specular: "#8CF6FF"
  molten_amber: "#FF7A00"
  crown_gold_flare: "#FFD166"
  broadcast_white: "#F5F8FC"
  tactical_steel: "#8395AB"
typography:
  contestant_titles_vs_emblem: { family: "Chakra Petch", weights: [600, 700] }
  control_dock_customization_drawer: { family: "Inter", weights: [400, 500, 600] }
  tabular_stat_counters_code_tabs: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "Zero-chrome 100vw x 100vh studio viewport (overflow-hidden). The responsive 16:9 broadcast canvas fills at least 90% of the stage with generous visual margins around both contestants and the 4-bar central clash matrix; the corner chrome pill sits 16px from bottom-right."
radius: "Sharp 45-degree chamfered broadcast polygons on contestant plaques, VS hex badge, and metric rail frames; compact 10px glass pills for the corner control dock."
---

# Split-Screen Versus Stat Clash FX — Design System

## Overview
A pure-stage 60fps diagonal split-screen versus and four-metric stat clash motion FX studio powered by a deterministic Canvas 2D broadcast graphics engine, synthesized Web Audio whoosh/impact foley, real local 60fps WebM and 2x PNG alpha export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Tech reviewers, hardware analysts, sports/esports video producers, and explainer creators who want instant broadcast-quality head-to-head stat clash overlays directly in the browser.
- Tone: Razor-sharp tactical broadcast HUD meets kinetic arena showdown — high contrast, crisp geometric edges, energetic impact timing, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Tactical Void** `#06080C` — Primary full-viewport stage canvas and solid dark broadcast backdrop
- **Carbon Tactical Panel** `#0D121B` — Elevated stat rack chassis, contestant plaques, and frosted corner dock
- **Stark Grid Wire** `#1A2535` — Crisp background tactical coordinate grid, divider notches, and corner reticles
- **Electric Cyan** `#00E5FF` — Default Side A team accent, left split energy glow, and Side A performance bars
- **Ice Volt Specular** `#8CF6FF` — Side A bar leading-edge plasma flare and diagonal blade inner highlight
- **Molten Amber** `#FF7A00` — Default Side B team accent, right split energy glow, and Side B performance bars
- **Crown Gold Flare** `#FFD166` — Procedural metallic Winner Crown vector emblem, victory halo, and crown sparks
- **Broadcast White** `#F5F8FC` — High-contrast contestant display names, VS emblem lettering, and tabular scores
- **Tactical Steel** `#8395AB` — Secondary metric labels, coordinate ticks, and subtle corner UI controls

## Typography
- **Contestant Titles & VS Emblem** — Chakra Petch (OFL), weights 600/700. Self-host the font files.
- **Control Dock & Customization Drawer** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular Stat Counters & Code Tabs** — JetBrains Mono (OFL), weights 500/700. Self-host the font files.

## Layout
- Spacing system: Zero-chrome 100vw x 100vh studio viewport (overflow-hidden). The responsive 16:9 broadcast canvas fills at least 90% of the stage with generous visual margins around both contestants and the 4-bar central clash matrix; the corner chrome pill sits 16px from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn HTML5 Canvas 2D broadcast graphics: stark architectural coordinate grid, angled diagonal energy beam, chamfered geometric contestant emblems (abstract vector prism/core marks, never real hardware silhouettes), segmented glowing stat bars, metallic vector Winner Crown, and directional particle sparks. Zero external images or CDN requests.

## Shapes
- Border radius: Sharp 45-degree chamfered broadcast polygons on contestant plaques, VS hex badge, and metric rail frames; compact 10px glass pills for the corner control dock. (token: `none`)

## Components
- Pure Full-Viewport Diagonal Versus Motion Stage (Full-screen locked viewport (w-screen h-screen overflow-hidden relative bg-[#06080C] flex items-center justify-center). Logical 1920x1080 canvas coordinates scaled cleanly with devicePixelRatio and responsive containment so every contestant header, stat label, numeric counter, and Winner Crown remains bold and unobstructed at both 1440x900 desktop and 390x844 mobile.)
- Corner Broadcast Control Dock (data-vf-stage-chrome) (Compact frosted carbon glass pill (rgba(13,18,27,0.84) with 1px rgba(255,255,255,0.12) border, backdrop-blur-md, max-h-11 on desktop), folding cleanly into two tidy rows on 390px mobile with zero horizontal overflow.)
- Collapsible Live Versus Editor Drawer (inside data-vf-stage-chrome) (Fixed floating panel (w-[340px] max-w-[calc(100vw-32px)] max-h-[calc(100vh-96px)] overflow-y-auto right-4 bottom-16) with clean dark inputs, color swatch chips, and compact paired numeric sliders.)
- Copyable Web / HyperFrames / Remotion Code Drawer (inside data-vf-stage-chrome) (Floating panel (w-[580px] max-w-[calc(100vw-32px)] max-h-[75vh]) with crisp segmented tabs, JetBrains Mono scrollable code viewer, and copy action button.)

## Do's and Don'ts
- Don't: Do NOT wrap the motion stage in permanent headers, marketing hero sections, feature grids, or footers — at least 90% of the viewport must remain pure broadcast animation canvas.
- Don't: Do NOT omit data-vf-stage-chrome='true' from the corner control dock or its collapsible customization/code drawers so preview thumbnails and hover videos remain completely clean.
- Don't: Do NOT mention or depict any real tech companies, smartphones, CPUs, GPUs, game consoles, esports leagues, or video/social platforms anywhere in defaults, UI, or exported code.
- Don't: Do NOT render any calendar dates, years, or historical timestamps anywhere in the UI or canvas.
- Don't: Do NOT make any external network requests — zero CDN fonts, zero external images, zero remote scripts, zero external audio files.
- Don't: Do NOT fake PNG or WebM downloads — 2x PNG must genuinely render and save a 3840x2160 PNG (with transparent alpha when Backdrop = Alpha) and 60fps WebM must genuinely record all 360 frames via MediaRecorder and save a playable .webm video.
- Don't: Do NOT emit source maps in production (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Do NOT open on an empty or black frame — start initial live playback at t = 0.68 so the split slash, 4 filled stat bars, and Winner Crown are immediately visible, and render crisp climax frame t = 0.78 under prefers-reduced-motion.

## Motion
- Deterministic 6.0-second (360-frame at 60fps) renderAt(t) loop with frame-exact scrubbing and zero drift.
- Start initial live mount playback at t = 0.68 (and freeze at crisp victory frame t = 0.78 when prefers-reduced-motion is active) so the landing screen immediately exhibits the electric diagonal slash, Side A vs Side B titles, all 4 filled stat bars, and the glowing Winner Crown flash before looping cleanly from t = 0.00.
- t = 0.00 to 0.16: Diagonal plasma blade slashes top-to-bottom at a crisp 10-degree tilt separating Side A cyan atmosphere from Side B amber atmosphere, emitting directional spark streaks along the seam.
- t = 0.12 to 0.26: Chamfered hexagonal VS emblem slams to center with spring overshoot, diamond shockwave ring, and 3-frame damped impact micro-shake while contestant headers slide outward into opposing upper bays.
- t = 0.24 to 0.62: Four comparative performance bars (THROUGHPUT 96 vs 84, THERMAL EFFICIENCY 92 vs 79, FRAME LATENCY 94 vs 88, ENDURANCE 81 vs 95) race outward from the center divider in staggered waves with segmented tactical ticks, rolling tabular score counters, and winning-bar edge pings.
- t = 0.62 to 0.88: Aggregate total locks dynamically (auto-calculated from the 4 scores, e.g. 363 vs 346), triggering a metallic vector Winner Crown stamp with golden radial shimmer beams and an OVERALL WINNER ribbon on the leading contestant's side.

## Imagery
100% procedural code-drawn HTML5 Canvas 2D broadcast graphics: stark architectural coordinate grid, angled diagonal energy beam, chamfered geometric contestant emblems (abstract vector prism/core marks, never real hardware silhouettes), segmented glowing stat bars, metallic vector Winner Crown, and directional particle sparks. Zero external images or CDN requests.

## Tone
Razor-sharp tactical broadcast HUD meets kinetic arena showdown — high contrast, crisp geometric edges, energetic impact timing, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-screen-versus-stat-clash-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
