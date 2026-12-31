---
name: "Morphing KPI Counter Bar Race FX"
rounded: "full"
colors:
  deep_broadcast_obsidian: "#05070B"
  telemetry_frame_slate: "#0C111B"
  electric_cyan_leader: "#22D3EE"
  amber_milestone_flare: "#F59E0B"
  coral_pulse: "#FB7185"
  violet_telemetry: "#A78BFA"
  emerald_velocity: "#34D399"
  editorial_ivory: "#F8FAFC"
  axis_hairline_slate: "#334155"
typography:
  hero_odometer_kpi_counter_broadcast_metric_title_racing_series_names: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  tabular_bar_values_rank_indices_growth_deltas_phase_ruler_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
  collapsed_studio_drawer_form_labels_presets_export_controls: { family: "Inter Variable", weights: [400, 500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Centers the high-DPI 16:9 or 9:16 broadcast stage cleanly with >= 72px bottom clearance above the floating bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, maintain generous outer safe margins (6% horizontal, 6.5% vertical), a clearly separated header telemetry band (top 28% on 16:9) above the 5 evenly spaced horizontal bar tracks (56% height), and a sleek phase progress ruler anchored in the bottom 10% with zero clipped digits or overlapping labels."
radius: "14px subtle broadcast stage frame corner radius, 8px tapered right-cap racing bars with glowing specular tip, 9999px milestone callout badge and floating bottom-right control pill, 16px frosted Studio popover drawer."
---

# Morphing KPI Counter Bar Race FX — Design System

## Overview
A pure zero-chrome studio-stage 60fps deterministic data storytelling motion effect for [BRAND] showcasing '[METRIC_TITLE]' (unit format '[KPI_FORMAT]', surging champion series '[LEADER_SERIES]', primary accent [ACCENT_COLOR]) powered by an exported renderAt(ctx, width, height, tSeconds, config) Canvas 2D engine and window.__VF_RENDER_AT__(t). Pairs an oversized rolling odometer hero KPI counter with five horizontal racing bars executing damped spring rank-overtaking swaps, a glowing leader trail, dynamic gridlines, animated milestone callout banners, and a timeless phase progress ruler (zero calendar years or dates). Guarantees exact mathematical consistency between the hero odometer total and the sum of the five bar values at every t. Includes a 16:9 & 9:16 switcher, local watermark-free 60fps WebM and 2x PNG export, editable series labels & palette presets, and live Web / HyperFrames / Remotion code snippets folded inside one bottom-right data-vf-stage-chrome pill and collapsible Studio drawer.

- Audience: SaaS founders, product marketers, finance explainer creators, motion designers, and creative engineers producing high-impact launch reels, investor recaps, and data storytelling clips.
- Tone: Broadcast-grade dark editorial futurism: obsidian telemetry depth, high-contrast tabular numerals, luminous electric-cyan leader trails, razor-sharp hairline gridlines, and confident spring-damped rank choreography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Broadcast Obsidian** `#05070B` — Primary full-viewport zero-chrome studio stage canvas providing rich gallery contrast
- **Telemetry Frame Slate** `#0C111B` — Subtle elevated broadcast frame surface, ruler track, and frosted bottom-right control pill fill
- **Electric Cyan Leader** `#22D3EE` — Default [ACCENT_COLOR] illuminating the surging Rank #1 champion bar, glowing velocity trail, and hero odometer accent
- **Amber Milestone Flare** `#F59E0B` — Secondary challenger bar fill, active milestone callout accent badge, and overtake spark highlight
- **Coral Pulse** `#FB7185` — Third racing series bar gradient tint adding vivid broadcast color separation
- **Violet Telemetry** `#A78BFA` — Fourth racing series bar gradient tint for unmistakable multi-series differentiation
- **Emerald Velocity** `#34D399` — Fifth racing series bar tint and positive growth-rate delta badge readout
- **Editorial Ivory** `#F8FAFC` — High-contrast rolling odometer numerals, primary series names, and crisp tabular bar values
- **Axis Hairline Slate** `#334155` — Subtle vertical gridlines, zero-origin rule, and phase progress ruler ticks

## Typography
- **Hero Odometer KPI Counter, Broadcast Metric Title & Racing Series Names** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Tabular Bar Values, Rank Indices, Growth Deltas, Phase Ruler, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.
- **Collapsed Studio Drawer Form Labels, Presets & Export Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Centers the high-DPI 16:9 or 9:16 broadcast stage cleanly with >= 72px bottom clearance above the floating bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, maintain generous outer safe margins (6% horizontal, 6.5% vertical), a clearly separated header telemetry band (top 28% on 16:9) above the 5 evenly spaced horizontal bar tracks (56% height), and a sleek phase progress ruler anchored in the bottom 10% with zero clipped digits or overlapping labels.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D broadcast motion graphics: subtle technical dot-matrix backdrop, dynamic animated axis gridlines, specular gradient racing bars with glowing leader comet trail and velocity streak particles, vertically-clipped rolling odometer KPI digits, animated milestone callout banners, and phase progress scrubber ruler. Zero external bitmaps or SVG downloads.

## Shapes
- Border radius: 14px subtle broadcast stage frame corner radius, 8px tapered right-cap racing bars with glowing specular tip, 9999px milestone callout badge and floating bottom-right control pill, 16px frosted Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Broadcast Data Motion Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Automatically preserves exact 16:9 or 9:16 aspect ratio fitted cleanly inside the viewport with zero horizontal overflow, zero cropped bars or digits, and >= 72px clearance above the bottom-right floating control pill on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Playhead Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px slate hairline border, compact single-row non-wrapping pill controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, dark, empty, or zero-bar frame at any timestamp t in [0.0, 8.0], especially at initial load (start cleanly at hero peak frame t = 5.60s) or at loop reset; every frame must show crisp, readable bars and odometer numerals.
- Don't: Do NOT allow mathematical mismatches between the hero odometer KPI counter and the five racing bars: at every timestamp t, the hero odometer total MUST equal the exact sum of the five bar values (and any shown percentage shares must sum accurately from those same values).
- Don't: Do NOT display any calendar years (no 2023/2024/2025/2026/2027), fiscal quarters tied to years (no Q1 2026), or calendar dates anywhere on the canvas, ruler, or default inputs; use timeless stage markers like STAGE 01–STAGE 04.
- Don't: Do NOT use any real SaaS, tech, finance, AI, or media company names or logos in the brand, series labels, alt cases, or code snippets.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy sections, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right playhead pill and collapsible Studio drawer wrapper, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the expanded Studio drawer footer.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or exported `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow odometer digits, series labels, bar value readouts, or milestone banners to clip, wrap awkwardly, or collide with the bottom-right floating control pill on 1440x900 desktop or 390x844 mobile (in both 16:9 and 9:16).
- Don't: Do NOT rely on WebGL or external charting packages that taint canvas export; keep the renderer 100% pure Canvas 2D so local 60fps WebM and 2x PNG export work reliably.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed any CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 8.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts cleanly at the dramatic hero peak frame t = 5.60s (and holds locked at t = 5.60s when prefers-reduced-motion is active) so the first impression immediately showcases [LEADER_SERIES] at Rank #1 with a glowing cyan leader trail, razor-sharp odometer digits, all five bars richly proportioned, and an illuminated milestone callout banner.
- Phase 1 (t = 0.00s to 2.20s — Stage 01 Launch & Early Surge): Opens ALREADY populated with five substantial, clearly differentiated baseline bars (never zero-width or blank; total begins around 8.80 units with Vektor Cloud leading and [LEADER_SERIES] climbing briskly from #4 to #3), smooth vertical scale gridlines sliding leftward as the dynamic max-axis smoothly expands, and the odometer rolling upward in exact arithmetic sync.
- Phase 2 (t = 2.20s to 4.60s — Stage 02-03 Overtake Choreography): Executes two dramatic, silky-smooth rank-overtaking swaps as [LEADER_SERIES] accelerates past Nordic Mesh (#3 -> #2 at t ~ 2.75s) and surges past Vektor Cloud (#2 -> #1 at t ~ 4.10s). During each swap, vertical row positions interpolate via damped spring curves with a crisp horizontal overtake pulse ring, subtle luminous trail streak behind the leader's glowing end-cap, and an animated milestone callout pill ('NEW LEADER · #1 SURGE') smoothly sliding into the header telemetry bay.
- Phase 3 (t = 4.60s to 6.75s — Stage 04 Peak Velocity Hold): [LEADER_SERIES] extends its decisive lead as total KPI climbs cleanly into the 18.40+ peak band, the glowing leader trail shimmers deterministically with fine velocity streaks, the hero milestone callout banner ('PEAK RUN RATE · +112%') locks crisply with high legibility, and secondary bars settle into sharp, balanced race rankings (#1 through #5).
- Phase 4 (t = 6.75s to 8.00s — Seamless Continuous Loop Morph): Instead of cutting to black or emptying the chart, smoothly glides all five bars, axis gridlines, rank slots, and rolling odometer back to the exact Phase 1 baseline state at t = 8.00s === 0.00s so every single frame in the 8-second loop remains vivid, legible, and broadcast-ready.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D broadcast motion graphics: subtle technical dot-matrix backdrop, dynamic animated axis gridlines, specular gradient racing bars with glowing leader comet trail and velocity streak particles, vertically-clipped rolling odometer KPI digits, animated milestone callout banners, and phase progress scrubber ruler. Zero external bitmaps or SVG downloads.

## Tone
Broadcast-grade dark editorial futurism: obsidian telemetry depth, high-contrast tabular numerals, luminous electric-cyan leader trails, razor-sharp hairline gridlines, and confident spring-damped rank choreography.

---
— Prompt by VibeFather · https://vibefather.ai/t/morphing-kpi-counter-bar-race-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
