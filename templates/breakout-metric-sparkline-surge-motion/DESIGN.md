---
name: "Breakout Metric Sparkline Surge Motion"
rounded: "full"
colors:
  deep_obsidian_stage: "#070B12"
  elevated_bento_card: "#0D131F"
  inset_telemetry_tile: "#111928"
  technical_grid_hairline: "#1E293D"
  luminous_emerald_core: "#10B981"
  electric_mint_beacon: "#34D399"
  cyan_velocity_accent: "#38BDF8"
  peak_gold_spark: "#FBBF24"
  tabular_ivory_ink: "#F8FAFC"
  muted_steel_axis: "#94A3B8"
typography:
  hero_kpi_figures_bento_section_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  tabular_counters_axis_ticks_milestone_stamps_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
  milestone_badges_popover_controls_presets: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian (#070B12) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the precision technical bento card sits dead-center occupying ~84% width x ~80% height with generous obsidian studio margins, cleanly organized into three crisp bands: KPI Header (top 22%), Generous Luminous Sparkline Chart Canvas (middle 62% with wide uncluttered headroom for the 3 popping milestone badges), and a 3-tile Executive Telemetry Strip (bottom 16%). On 390x844 mobile and 9:16 portrait mode, the bento card scales vertically to occupy ~92% width x ~82% height with stacked large KPI typography, generous vertical chart height, staggered non-overlapping milestone callouts (>= 12px effective text), and a clean 3-column mini telemetry footer with zero clipping or empty dead bands. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "20px precision outer corners on the technical bento traction card; 12px on the 3 bottom inset KPI telemetry tiles; 10px on frosted milestone annotation badges, theme swatches, and code tabs; 999px full-pill growth delta badge ('↑ 4.1× QoQ') and bottom-right floating action capsule; 16px on the dark frosted Controls/Export popover."
---

# Breakout Metric Sparkline Surge Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian (#070B12) 60fps deterministic pitch-deck traction chart motion block showcasing a luminous breakout sparkline surge inside a precision-engineered dark technical bento card. Right from t = 0.00s, the crisp tabular KPI header ([HEADLINE_METRIC] '+312% ARR', [RUN_RATE] '$4.82M Run Rate', growth delta badge '↑ 4.1× QoQ'), coordinate gridlines, bottom KPI telemetry tiles, and the initial surging 35% arc of the luminous emerald gradient curve are ALREADY sharp, illuminated, and unmistakable; across a deterministic 7.5-second seamless loop exposed via window.__vfSeek(t), the curve surges smoothly upward with a pulsing electric-mint beacon dot, popping three non-overlapping milestone annotation badges ([MILESTONE_1] 'Self-Serve Launch', [MILESTONE_2] 'API v2', [MILESTONE_3] 'Enterprise') and erupting into celebratory emerald/gold micro-sparks at peak breakout, accompanied by gesture-gated subtle rising harmonic pitch ticks Web Audio SFX (mute toggle). On initial load, only the live looping 60fps traction bento stage occupying >= 80% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Startup founders, fundraising leaders, product marketers, and growth analysts building high-conversion pitch-deck traction clips, release trailers, and investor update visuals.
- Tone: Executive, technical, luminous, quantitative, and kinetic — deep obsidian bento precision illuminated by emerald growth plasma and crisp tabular typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#070B12` — Full-bleed 100dvh pitch-deck canvas backdrop behind the bento traction card
- **Elevated Bento Card** `#0D131F` — Primary technical traction container with subtle top specular sheen and hairline border
- **Inset Telemetry Tile** `#111928` — Subtle recessed bottom KPI sub-cards and frosted milestone annotation pills
- **Technical Grid Hairline** `#1E293D` — 1px outer bento stroke, horizontal dashed Y-axis rules, and vertical milestone stem guides
- **Luminous Emerald Core** `#10B981` — Primary surging sparkline gradient stroke, translucent area wash beneath curve, and delta pill
- **Electric Mint Beacon** `#34D399` — Glowing leading chart dot, expanding inflection radar rings, and upper spline specular glow
- **Cyan Velocity Accent** `#38BDF8` — Milestone pin core glow and secondary technical telemetry ticks
- **Peak Gold Spark** `#FBBF24` — Celebratory peak breakout micro-spark accents bursting deterministically at apex lock
- **Tabular Ivory Ink** `#F8FAFC` — Crisp high-contrast headline KPI metrics (+312% ARR, $4.82M Run Rate) and milestone titles
- **Muted Steel Axis** `#94A3B8` — Relative period axis ticks (M1–M12), Y-axis tabular figures ($0M–$5M), and secondary captions

## Typography
- **Hero KPI Figures & Bento Section Title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Tabular Counters, Axis Ticks, Milestone Stamps & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.
- **Milestone Badges, Popover Controls & Presets** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian (#070B12) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the precision technical bento card sits dead-center occupying ~84% width x ~80% height with generous obsidian studio margins, cleanly organized into three crisp bands: KPI Header (top 22%), Generous Luminous Sparkline Chart Canvas (middle 62% with wide uncluttered headroom for the 3 popping milestone badges), and a 3-tile Executive Telemetry Strip (bottom 16%). On 390x844 mobile and 9:16 portrait mode, the bento card scales vertically to occupy ~92% width x ~82% height with stacked large KPI typography, generous vertical chart height, staggered non-overlapping milestone callouts (>= 12px effective text), and a clean 3-column mini telemetry footer with zero clipping or empty dead bands. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D dark technical bento traction visualization on deep obsidian (#070B12): hairline-bordered bento card with subtle ambient emerald top-right glow, crisp dashed coordinate grid, multi-stop luminous emerald gradient cubic spline with additive outer bloom and smooth vertical area fill, pulsing radial beacon dot, frosted-glass milestone annotation badges with circular anchor pins and stems, deterministic celebratory spark particles, and crisp 3-tile bottom executive telemetry bar. Zero external images, bitmaps, or trademarked finance logos.

## Shapes
- Border radius: 20px precision outer corners on the technical bento traction card; 12px on the 3 bottom inset KPI telemetry tiles; 10px on frosted milestone annotation badges, theme swatches, and code tabs; 999px full-pill growth delta badge ('↑ 4.1× QoQ') and bottom-right floating action capsule; 16px on the dark frosted Controls/Export popover. (token: `full`)

## Components
- Full-Bleed Obsidian Bento 60fps Sparkline Surge Stage (Fixed 100vw x 100dvh deep obsidian (#070B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas bento card at >= 80% focal dominance across 1440x900 desktop and 390x844 portrait mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Traction Metrics, Theme & Export Popover (Fixed bottom-16 right-4 z-40 dark technical glass panel (bg-[#0D131F]/95 backdrop-blur-2xl border border-[#1E293D] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080C15]/96 backdrop-blur-2xl border-l border-[#1E293D] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian (#070B12) 100dvh stage must center the bento traction sparkline card at >= 80% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty or blank chart at t = 0.00s–0.80s: the tabular KPI header ('+312% ARR', '$4.82M Run Rate'), dashed coordinate gridlines, bottom telemetry tiles, and the initial 35% illuminated emerald curve with glowing leading dot MUST ALREADY be crisp and vivid from frame 0.
- Don't: NEVER display ANY calendar dates or years (no 2024/2025/2026) anywhere on chart axes, headers, badges, or copy — use relative period labels only (M1, M3, M6, M9, M12).
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real fintech, SaaS, or competitor brand names (no Stripe, Ramp, Brex, Linear, ChartMogul, Baremetrics, Bloomberg).
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero overlapping milestone badges, bespoke vertical mobile framing (>= 12px effective text, zero empty dead bands), zero console errors, and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderSparklineFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so the spline progress, live rolling readout, milestone spring pop-ins, pulsing beacon halo, and all 24 peak spark trajectories are 100% reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): The bento traction card opens ALREADY luminous, balanced, and investor-ready at t = 0.00s—displaying crisp tabular '+312% ARR', '$4.82M Run Rate', '↑ 4.1× QoQ', dashed coordinate gridlines, relative M1–M12 axis ticks (zero calendar years), bottom retention/payback/margin tiles, AND the first 35% of the emerald gradient sparkline curve already illuminated with its pulsing leading glow dot reaching [MILESTONE_1] ('Self-Serve Launch') so frame 0 is immediately high-impact.
- Three-Stage Inflection Surge (0.00s–4.80s): Using an exponential-acceleration spline progression, the glowing emerald ribbon sweeps cleanly past Milestone 1 (0.40s, 'Self-Serve Launch' · $1.1M), inflects sharply upward through Milestone 2 (2.10s, 'API v2' · $2.6M), and rockets steeply to Milestone 3 (4.00s, 'Enterprise' · $4.82M). Each milestone triggers a crisp concentric sonar ring along the curve, draws a hairline vertical stem, and springs a frosted obsidian annotation pill into place with careful geometric clearance so no two badges ever overlap on desktop or mobile.
- Celebratory Peak Breakout Sparks (4.00s–5.80s): The instant the glowing beacon locks onto the apex at t = 4.00s, 24 deterministic Mulberry32-seeded emerald (#10B981), electric mint (#34D399), and peak gold (#FBBF24) micro-sparks burst radially outward with smooth ballistic drag and gentle fade, while the apex halo pulses softly and the live ticker locks cleanly onto '$4.82M Run Rate'.
- Executive Hold & Smooth Loop Return (5.80s–7.50s): From 5.80s–6.75s the complete breakout curve, all 3 milestone badges, and emerald plasma wash hold crisply for effortless reading; from 6.75s–7.50s a smooth optical sheen glides across the chart while smoothly cross-morphing back to the 35% opening surge pose at t = 0.00s (never flashing blank). Under prefers-reduced-motion: reduce, pause deterministically at the complete peak breakout hero frame (t = 4.75s) while keeping live inputs, scrubbing, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D dark technical bento traction visualization on deep obsidian (#070B12): hairline-bordered bento card with subtle ambient emerald top-right glow, crisp dashed coordinate grid, multi-stop luminous emerald gradient cubic spline with additive outer bloom and smooth vertical area fill, pulsing radial beacon dot, frosted-glass milestone annotation badges with circular anchor pins and stems, deterministic celebratory spark particles, and crisp 3-tile bottom executive telemetry bar. Zero external images, bitmaps, or trademarked finance logos.

## Tone
Executive, technical, luminous, quantitative, and kinetic — deep obsidian bento precision illuminated by emerald growth plasma and crisp tabular typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/breakout-metric-sparkline-surge-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
