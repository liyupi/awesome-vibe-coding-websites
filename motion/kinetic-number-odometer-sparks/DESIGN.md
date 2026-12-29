---
name: "Kinetic Number Odometer Sparks"
rounded: "full"
colors:
  deep_obsidian_ground: "#07090E"
  bento_instrument_slate: "#0E121B"
  drum_slot_graphite: "#0A0D14"
  swiss_hairline_rule: "#1F2636"
  signal_emerald_glow: "#10B981"
  kinetic_amber_spark: "#F59E0B"
  incandescent_gold_core: "#FDE68A"
  tabular_crisp_white: "#F8FAFC"
  swiss_telemetry_slate: "#8B95A8"
typography:
  monumental_tabular_odometer_digits_telemetry_codes: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
  milestone_headlines_bento_module_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_inputs_presets_captions: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian (#07090E) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, a balanced Swiss-bento telemetry frame sits dead-center occupying ~86% width x ~76% height, pairing a dominant central odometer-drum + luminous 240° radial arc gauge chamber above a sleek 3-column milestone selector strip ('01 · 1,250,000+ Active Deploys', '02 · 99.99% Global Uptime', '03 · 14ms Edge Latency') showing active focus progress; on 9:16 and 390x844 mobile portrait, the radial arc gauge + stacked monumental odometer drums occupy the generous upper-center focal chamber cleanly above a compact 3-pill milestone rail with >= 12px labels and >= 72px bottom safe clearance above the compact capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "22px precision Swiss bezel corners on the outer bento chamber (16px on mobile); 12px machined corners on individual odometer digit reel windows and the 3 bottom milestone tiles; 999px full capsule on active status badges, radial arc end-caps, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs."
---

# Kinetic Number Odometer Sparks — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian (#07090E) Swiss-bento 60fps deterministic milestone stat celebration motion block for fictional platform [BRAND] ('StrataEdge') combining monumental mechanical tabular odometer digit drums with a luminous precision radial arc gauge. At t = 0.00s, the complete hero telemetry stage is ALREADY monumental, balanced, and vividly illuminated—displaying the sculpted bento instrument chamber, glowing radial arc gauge swept cleanly past 85%, bold tabular odometer drums displaying [STAT_1_VALUE] ('1,250,000+') above [STAT_1_LABEL] ('Active Deploys'), crisp secondary milestone strip chips ('99.99% Global Uptime' · '14ms Edge Latency'), and live golden-emerald rim accents. Across a seamless 7.5-second deterministic loop exposed via window.__vfSeek(t), the mechanical digit wheels roll silkily across all 3 showcase milestones ('1,250,000+' Active Deploys -> '99.99%' Global Uptime -> '14ms' Edge Latency), triggering calibrated bursts of glowing emerald (#10B981) and warm amber (#F59E0B) micro-sparks on every precise lock-in before smoothly cycling back to t = 0.00s. On initial load, only the live 60fps odometer stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Startup founders, developer-tool teams, product marketers, and design engineers celebrating scale milestones in hero loops, launch videos, and investor updates.
- Tone: Swiss instrument precision, kinetic mechanical authority, and obsidian bento clarity — monumental tabular monospace drums paired with surgical radial telemetry rings and vibrant emerald-amber spark energy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Ground** `#07090E` — Full-bleed 100dvh studio backdrop surrounding the Swiss-bento odometer instrument
- **Bento Instrument Slate** `#0E121B` — Primary recessed Swiss bento telemetry card surfaces and odometer housing frame
- **Drum Slot Graphite** `#0A0D14` — Individual machined mechanical odometer reel slots with subtle cylindrical depth shadows
- **Swiss Hairline Rule** `#1F2636` — Crisp 1px architectural bento cell dividers, radial gauge tick marks, and capsule outlines
- **Signal Emerald Glow** `#10B981` — Primary radial arc fill, milestone lock-in rim pulse, emerald spark particles, and verified status dots
- **Kinetic Amber Spark** `#F59E0B` — High-energy lock-in micro-spark accents, radial arc tip flare, and active latency highlight
- **Incandescent Gold Core** `#FDE68A` — Bright inner spark filament cores and radial needle specular tip
- **Tabular Crisp White** `#F8FAFC` — Monumental JetBrains Mono odometer numerals, bold Space Grotesk milestone titles, and active counters
- **Swiss Telemetry Slate** `#8B95A8` — Inactive milestone strip readouts, gauge graduation labels, and secondary control text

## Typography
- **Monumental Tabular Odometer Digits & Telemetry Codes** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.
- **Milestone Headlines & Bento Module Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls Popover Inputs, Presets & Captions** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian (#07090E) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, a balanced Swiss-bento telemetry frame sits dead-center occupying ~86% width x ~76% height, pairing a dominant central odometer-drum + luminous 240° radial arc gauge chamber above a sleek 3-column milestone selector strip ('01 · 1,250,000+ Active Deploys', '02 · 99.99% Global Uptime', '03 · 14ms Edge Latency') showing active focus progress; on 9:16 and 390x844 mobile portrait, the radial arc gauge + stacked monumental odometer drums occupy the generous upper-center focal chamber cleanly above a compact 3-pill milestone rail with >= 12px labels and >= 72px bottom safe clearance above the compact capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D Swiss-bento dark telemetry instrument: machined deep-obsidian bento grid chamber with 1px hairline rules and corner crosshair ticks, 240° segmented luminous radial arc gauge with 48 calibrated graduation ticks and glowing tip halo, individual recessed mechanical tabular odometer drum slots with top/bottom cylindrical roll shadows, high-contrast glowing numerals, ballistic emerald/amber micro-spark trails, and 3 synchronized milestone indicator tiles. Zero external photos, bitmaps, or trademarked logos.

## Shapes
- Border radius: 22px precision Swiss bezel corners on the outer bento chamber (16px on mobile); 12px machined corners on individual odometer digit reel windows and the 3 bottom milestone tiles; 999px full capsule on active status badges, radial arc end-caps, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Obsidian Swiss 60fps Odometer & Arc Gauge Stage (Fixed 100vw x 100dvh deep obsidian (#07090E) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (with adaptive stacked odometer drums, crisp >= 12px labels, and >= 72px bottom clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Custom Numbers, Presets & Export Popover (Fixed bottom-16 right-4 z-40 frosted obsidian panel (bg-[#0E121B]/96 backdrop-blur-2xl border border-[#1F2636] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0D14]/96 backdrop-blur-2xl border-l border-[#1F2636] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian (#07090E) 100dvh stage must center the Swiss odometer drums and radial arc gauge at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on zeroes or a blank dark screen during t = 0.00s–0.80s: at t = 0.00s, the monumental tabular odometer drums ('1,250,000+' Active Deploys), glowing radial arc gauge, and 3-tile milestone strip MUST already be bold, bright, and razor-sharp.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real cloud providers, analytics vendors, or trademarked platforms (no Vercel, Cloudflare, AWS, Datadog, Stripe, Supabase, Linear), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean stacked mobile framing at 390x844 with >= 12px labels and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames = 3 equal 2.5s milestone beats, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderOdometerFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every digit drum vertical offset, radial arc angle, and ballistic micro-spark trajectory is 100% pixel-reproducible when scrubbing forward or backward.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): NEVER open on zeroes ('000,000') or a dark unlit gauge! At t = 0.00s, Milestone 1 ([STAT_1_VALUE] '1,250,000+' · [STAT_1_LABEL] 'Active Deploys') is ALREADY grandly locked in monumental tabular drums framed inside the glowing Signal Emerald (#10B981) radial arc gauge (swept cleanly at 94% with luminous glowing tip), accompanied by trailing shimmering emerald-amber spark glints and all 3 Swiss bento milestone tiles crisply readable beneath.
- Mechanical Odometer Drum Roll & Radial Arc Sweep (each 2.50s milestone beat): Within each beat, the current milestone gleams boldly with subtle radial breathing for 1.15s; then across 0.85s, each vertical digit tumbler accelerates with staggered right-to-left mechanical inertia (units wheel spinning fastest through multiple full rotations while leading wheels settle decisively with slight spring overshoot) as the 240° segmented radial arc gauge sweeps swiftly along its 48 calibrated tick marks to the next target readout ('1,250,000+' -> '99.99%' -> '14ms').
- Calibrated Emerald & Amber Micro-Spark Burst on Lock-In: At the exact lock-in instant of each milestone transition, the drum bezel flashes softly with a 1px emerald-gold specular pulse and launches 28 deterministic seeded micro-sparks (blending Signal Emerald #10B981, Kinetic Amber Spark #F59E0B, and Incandescent Gold Core #FDE68A) along analytical parabolic arcs with soft velocity streaks and smooth exponential fade-out over 0.50s.
- Seamless loop & reduced-motion fallback: Beat 3 ('14ms' Edge Latency) rolls cleanly back into Beat 1 ('1,250,000+' Active Deploys) at the end of the 7.50s cycle so frame 450 joins frame 0 invisibly with zero blink. Under prefers-reduced-motion: reduce, pause deterministically at the crisp celebratory lock-in frame (t = 0.08s, showing '1,250,000+' Active Deploys locked inside the glowing radial arc with sparkling emerald-amber burst mid-flight) while clicking milestone tiles, scrubbing, editing custom numbers, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D Swiss-bento dark telemetry instrument: machined deep-obsidian bento grid chamber with 1px hairline rules and corner crosshair ticks, 240° segmented luminous radial arc gauge with 48 calibrated graduation ticks and glowing tip halo, individual recessed mechanical tabular odometer drum slots with top/bottom cylindrical roll shadows, high-contrast glowing numerals, ballistic emerald/amber micro-spark trails, and 3 synchronized milestone indicator tiles. Zero external photos, bitmaps, or trademarked logos.

## Tone
Swiss instrument precision, kinetic mechanical authority, and obsidian bento clarity — monumental tabular monospace drums paired with surgical radial telemetry rings and vibrant emerald-amber spark energy.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-number-odometer-sparks · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
