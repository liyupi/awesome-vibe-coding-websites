---
name: "Terminal API Latency Race Bar Motion"
rounded: "full"
colors:
  obsidian_terminal_void: "#06090F"
  carbon_telemetry_surface: "#0D131F"
  precision_grid_hairline: "#1B263B"
  phosphor_white: "#F1F5F9"
  muted_telemetry_slate: "#8B9BB4"
  luminous_emerald: "#10B981"
  electric_cyan: "#22D3EE"
  signal_amber: "#F59E0B"
  tail_latency_rose: "#F43F5E"
typography:
  benchmark_stage_title_speedup_callouts: { family: "Space Grotesk", weights: [500, 600, 700] }
  popover_controls_descriptive_labels: { family: "Inter", weights: [400, 500, 600] }
  cli_prompt_runtime_rows_rolling_tabular_ms_counters_legend_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Full-bleed 100vw x 100dvh pure obsidian (#06090F) developer stage with zero page scroll and zero permanent top/side/bottom chrome. The 5-row telemetry race deck, CLI prompt eyebrow, calibrated millisecond axis grid, and bottom monospace legend sit cleanly centered occupying ~78% width on 1440x900 desktop (with generous dark margins) and adapt vertically with stacked labels above bars on 9:16 and 390x844 mobile with zero clipping or overlap. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "6px precision chamfered rounding on race bar tracks and luminous progress fills; 999px full capsule on the collapsed bottom-right floating action pill, winner speedup badge, and legend status dots; 16px on the dark-glass Controls/Export popover; 10px on aspect switches, inputs, and Code drawer tabs."
---

# Terminal API Latency Race Bar Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed pure obsidian (#06090F) 60fps deterministic developer motion block presenting an animated p99 API latency benchmark bar race across 5 fictional edge runtimes ([WINNER_RUNTIME] plus 4 rival runtimes) racing to completion with luminous emerald, cyan, and amber plasma glow tips, live rolling tabular millisecond counters, an emerald winner lock-in highlight pulse with automatic speedup multiplier badge, vertical delta comparison hairline, and crisp monospace telemetry legend. On initial load, only the live full-bleed 60fps benchmark stage and ONE collapsed bottom-right translucent dark-glass floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Developer-tools founders, edge infrastructure teams, DevRel engineers, open-source maintainers, and technical video creators showcasing API speed and p99 latency benchmarks.
- Tone: High-craft phosphor terminal telemetry, disciplined engineering typography, luminous high-contrast data clarity, and crisp physical race tension.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Terminal Void** `#06090F` — Full-bleed 100dvh developer stage background and primary canvas surround
- **Carbon Telemetry Surface** `#0D131F` — Recessed race bar track lanes, translucent dark-glass floating action capsule, and Controls popover base
- **Precision Grid Hairline** `#1B263B` — Calibrated vertical millisecond axis gridlines, 1px lane track borders, and popover structural hairlines
- **Phosphor White** `#F1F5F9` — Primary benchmark headline, active runtime labels, and live rolling tabular millisecond counters
- **Muted Telemetry Slate** `#8B9BB4` — Calibrated millisecond axis scale labels, delta markers, bottom monospace legend, and secondary control captions
- **Luminous Emerald** `#10B981` — Fastest winner runtime bar gradient, plasma tip bloom, winner lock-in pulse ring, speedup multiplier pill, and code-copied state
- **Electric Cyan** `#22D3EE` — Runner-up edge runtime bar fill, high-velocity cyan comet glow tip, CLI prompt chevron, and active control focus
- **Signal Amber** `#F59E0B` — Mid-tier runtime bar fill, warm amber plasma leading spark, and p99 threshold indicator
- **Tail-Latency Rose** `#F43F5E` — Slowest legacy runtime bar accent and warm crimson tail tip for unmistakable 5-bar hierarchy

## Typography
- **Benchmark Stage Title & Speedup Callouts** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Popover Controls & Descriptive Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **CLI Prompt, Runtime Rows, Rolling Tabular ms Counters, Legend & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh pure obsidian (#06090F) developer stage with zero page scroll and zero permanent top/side/bottom chrome. The 5-row telemetry race deck, CLI prompt eyebrow, calibrated millisecond axis grid, and bottom monospace legend sit cleanly centered occupying ~78% width on 1440x900 desktop (with generous dark margins) and adapt vertically with stacked labels above bars on 9:16 and 390x844 mobile with zero clipping or overlap. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D technical telemetry graphics on pure obsidian (#06090F): calibrated dashed millisecond gridlines, subtle recessed dark race tracks, multi-stop luminous emerald/cyan/amber/rose bar gradients, additive-blended radial comet glow tips with crisp leading specular cores, expanding winner pulse rings, dashed vertical delta comparison guide, and razor-sharp tabular JetBrains Mono readouts. Zero external images, zero OS window chrome, and zero third-party logos.

## Shapes
- Border radius: 6px precision chamfered rounding on race bar tracks and luminous progress fills; 999px full capsule on the collapsed bottom-right floating action pill, winner speedup badge, and legend status dots; 16px on the dark-glass Controls/Export popover; 10px on aspect switches, inputs, and Code drawer tabs. (token: `full`)

## Components
- Full-Bleed Obsidian 60fps API Latency Bar Race Stage (Fixed 100vw x 100dvh pure obsidian (#06090F) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Dark-Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40 dark obsidian glass panel (bg-[#0D131F]/95 backdrop-blur-2xl border border-[#1B263B] rounded-2xl p-4 shadow-2xl) with tabular monospace numeric inputs and >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#090D16]/96 backdrop-blur-2xl border-l border-[#1B263B] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top toolbar, NO permanent left/right inspector sidebar, NO heavy bottom timeline deck, and NO page footer on initial load; only the full-bleed pure obsidian (#06090F) 60fps latency race stage and ONE collapsed bottom-right translucent dark-glass floating action capsule (<= 40px tall, tagged with data-vf-stage-chrome) may appear on load.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, canvas, floating capsule, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote API calls, live network ping tests, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no Google Fonts, jsDelivr, unpkg, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable HyperFrames, Remotion, and Web React Motion code snippets.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real cloud providers, edge runtimes, CDNs, or developer brands (no Cloudflare, Vercel, AWS, Lambda, Fastly, Deno, Bun, Node.js, Fly.io, Netlify, Linear, Stripe, Apple, GitHub), never draw macOS traffic-light window dots or commercial hardware bezels, and never display real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Telemetry SFX toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; the full-bleed obsidian benchmark race canvas must paint immediately visible with crisp readable bars and counters on load, zero console errors, and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps seamless loop driven strictly by normalized time t in [0, 1] (default 390 frames = 6.5s base cycle, speed-scalable 0.5x–2.0x); on initial live mount, begin smoothly at t = 0.30 so viewers immediately witness the emerald winner locked in while slower bars actively streak across the calibrated ms grid with luminous comet tips, whereas manual scrubbing and WebM export always begin cleanly at t = 0.00.
- Phase 1 — Telemetry Frame Arm (t in [0.00, 0.07]): the crisp CLI prompt header ([BENCHMARK_CMD]), [BENCHMARK_TITLE], calibrated vertical millisecond scale ticks (0 ms to dynamic max rounded cleanly), and 5 recessed lane tracks snap online with a subtle left-to-right phosphor scanline reveal.
- Phase 2 — Synchronized Real-Time p99 Bar Race (t in [0.07, 0.72]): a shared virtual benchmark clock advances smoothly across [0 ms, maxRuntimeMs] so all 5 horizontal bars race simultaneously at unified millisecond velocity. Each bar grows continuously with a bright multi-layer radial plasma glow tip and crisp micro-spark trail while its right-aligned JetBrains Mono tabular counter rolls live to one decimal place (e.g. '11.4 ms'). As each runtime hits its exact target p99 ms, its tip snaps from plasma comet into a razor-clean vertical finish cap and freezes its tabular readout.
- Phase 3 — Winner Highlight Lock-In Pulse (triggered instantaneously when the lowest-ms runtime finishes): an expanding emerald highlight ripple sweeps cleanly across the winning row, illuminating a subtle emerald row border glow, an animated 'FASTEST · X.X×' multiplier pill (dynamically computed as slowestMs / fastestMs), and a crisp dashed emerald vertical comparison hairline dropping across all slower lanes with live '+XX.X ms' delta tags.
- Phase 4 — Calibrated Hold & Seamless Loop Reset (t in [0.72, 1.00]): all 5 completed bars hold sharply through t = 0.92 with a gentle breathing glow pulse on the winner's emerald badge and legend status dot, then clear via a crisp phosphor sweep across [0.92, 1.00] to loop identically at frame 0.
- Under prefers-reduced-motion: reduce, pause cleanly on the hero completion frame (t = 0.80, all 5 completed benchmark bars, emerald winner highlight pulse, speedup multiplier badge, vertical delta comparison hairline, and full monospace legend visible) while keeping editing, scrubbing, and WebM/PNG/Code export fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D technical telemetry graphics on pure obsidian (#06090F): calibrated dashed millisecond gridlines, subtle recessed dark race tracks, multi-stop luminous emerald/cyan/amber/rose bar gradients, additive-blended radial comet glow tips with crisp leading specular cores, expanding winner pulse rings, dashed vertical delta comparison guide, and razor-sharp tabular JetBrains Mono readouts. Zero external images, zero OS window chrome, and zero third-party logos.

## Tone
High-craft phosphor terminal telemetry, disciplined engineering typography, luminous high-contrast data clarity, and crisp physical race tension.

---
— Prompt by VibeFather · https://vibefather.ai/t/terminal-api-latency-race-bar-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
