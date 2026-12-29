---
name: "Interactive Code Diff Patch Reveal"
rounded: "full"
colors:
  deep_obsidian_void: "#070B12"
  terminal_slate_surface: "#0D131F"
  crimson_legacy_tint: "#F43F5E"
  emerald_async_glow: "#10B981"
  phosphor_syntax_ink: "#E6EDF7"
  electric_cyan_keyword: "#38BDF8"
  gutter_steel_slate: "#64748B"
typography:
  code_diff_lines_line_numbers_diff_markers_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
  live_benchmark_flip_pill_280ms_14ms_20x_faster_patch_header: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_preset_buttons_floating_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian (#070B12) studio stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, one sleek elevated terminal code-diff card (~1120px wide x ~660px tall, occupying >= 84% focal dominance) sits centered with soft ambient emerald-and-obsidian depth glow: a clean 52px header bar displays three muted traffic dots, crisp '[FILE_PATH]' path pill, subtle '[BRAND]' tag, and the prominent live benchmark flip pill on the right; beneath it, a razor-sharp split comparison layout places the Legacy Block (left column, crimson − gutter, 6 crisp lines of sequential blocking query code with subtle crimson wash) side-by-side with the Optimized Async Block (right column, emerald + gutter, 6 crisp lines of parallel batched async code with emerald glow), unified along the bottom by a slim animated latency comparison bar contrasting '280ms' (crimson bar) shrinking smoothly to '14ms' (emerald bar) with '95% latency cut'. On 9:16 and 390x844 mobile portrait, the panel adapts seamlessly into a clean vertical stacked unified diff (Legacy − block directly above Optimized + block) at ~94% width with enlarged readable monospace code, prominent benchmark flip pill in the header, and >= 72px bottom safe clearance above the collapsed floating capsule with zero clipping or horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "16px crisp machined radius on the obsidian terminal code-diff card; 10px on internal legacy/optimized diff wells; 999px full capsule on the live benchmark badge and bottom-right floating action capsule; 14px on the dark obsidian Controls/Export popover; 8px on inputs, presets, and swatches."
---

# Interactive Code Diff Patch Reveal — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian (#070B12) 60fps deterministic developer launch-video refactor and performance-upgrade code-diff showcase for fictional infrastructure tool [BRAND] ('QUARTZ DB'). Right at t = 0.00s, a razor-sharp dark terminal code-diff panel sits centered at >= 84% focal dominance—never empty or faded out—displaying clean window chrome with '[FILE_PATH]' (default 'src/query/hydrate.ts'), gutter line numbers, a slow legacy serial loop block marked in translucent crimson (− tint), its sleek parallel async replacement block marked in glowing emerald (+ tint), and a prominent live benchmark pill ('[BEFORE_METRIC]' -> '[AFTER_METRIC]', default '280ms' -> '14ms · 20x Faster'). Across a seamless 7.0-second deterministic loop exposed via window.__vfSeek(t), a crisp cyan-to-emerald scan highlight sweeps sequentially across the legacy lines—drawing smooth crimson strikethrough bars over the old bottlenecks—then cascades brightly down the new async lines with emerald syntax glow and subtle checkmark ticks as the top benchmark badge executes a crisp vertical flip transition from '280ms' (crimson-amber) into radiant emerald '14ms · 20x Faster' (holding tack-sharp through the mid-loop poster window before smoothly cycling back to frame 0). On initial load, only the live 60fps obsidian code-diff stage and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Developer-tools startups, infrastructure engineers, DevRel video creators, open-source maintainers, and product marketers showcasing performance upgrades and API refactors.
- Tone: Razor-sharp systems engineering craft — pitch obsidian glass, disciplined crimson-vs-emerald syntax contrast, surgical latency telemetry, and zero decorative bloat.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Void** `#070B12` — Full-bleed 100dvh studio stage with faint micro-grid precision dots and ambient vignette
- **Terminal Slate Surface** `#0D131F` — Elevated code-diff window surface with crisp 1px slate hairline border (#1E293B)
- **Crimson Legacy Tint** `#F43F5E` — Legacy − diff gutter bar, animated bottleneck strikethrough rule, and pre-patch '280ms' badge
- **Emerald Async Glow** `#10B981` — Optimized + diff gutter bar, illuminated async highlight sweep, '14ms · 20x Faster' badge, and Code copied check
- **Phosphor Syntax Ink** `#E6EDF7` — High-contrast crisp JetBrains Mono code identifiers, window path header, and telemetry text
- **Electric Cyan Keyword** `#38BDF8` — Syntax keywords (async, await, const), active scan-beam edge glint, and function call highlights
- **Gutter Steel Slate** `#64748B` — Line numbers, diff hunk headers (@@ -12,6 +12,6 @@), and subtle footer latency scale ticks

## Typography
- **Code Diff Lines, Line Numbers, Diff Markers (− / +) & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.
- **Live Benchmark Flip Pill ('280ms' -> '14ms · 20x Faster') & Patch Header** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls Popover, Preset Buttons & Floating Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian (#070B12) studio stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, one sleek elevated terminal code-diff card (~1120px wide x ~660px tall, occupying >= 84% focal dominance) sits centered with soft ambient emerald-and-obsidian depth glow: a clean 52px header bar displays three muted traffic dots, crisp '[FILE_PATH]' path pill, subtle '[BRAND]' tag, and the prominent live benchmark flip pill on the right; beneath it, a razor-sharp split comparison layout places the Legacy Block (left column, crimson − gutter, 6 crisp lines of sequential blocking query code with subtle crimson wash) side-by-side with the Optimized Async Block (right column, emerald + gutter, 6 crisp lines of parallel batched async code with emerald glow), unified along the bottom by a slim animated latency comparison bar contrasting '280ms' (crimson bar) shrinking smoothly to '14ms' (emerald bar) with '95% latency cut'. On 9:16 and 390x844 mobile portrait, the panel adapts seamlessly into a clean vertical stacked unified diff (Legacy − block directly above Optimized + block) at ~94% width with enlarged readable monospace code, prominent benchmark flip pill in the header, and >= 72px bottom safe clearance above the collapsed floating capsule with zero clipping or horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D obsidian developer terminal code-diff showcase: precision dot-matrix dark studio stage (#070B12), elevated frosted obsidian card with 1px hairline border, syntax-tokenized monospace legacy (− crimson) and optimized (+ emerald) diff panes, animated strikethrough and phosphor glow sweeps, 3D vertical mechanical benchmark flip badge, and comparative latency bar. Zero external IDE screenshots or real software logos.

## Shapes
- Border radius: 16px crisp machined radius on the obsidian terminal code-diff card; 10px on internal legacy/optimized diff wells; 999px full capsule on the live benchmark badge and bottom-right floating action capsule; 14px on the dark obsidian Controls/Export popover; 8px on inputs, presets, and swatches. (token: `full`)

## Components
- Full-Bleed Obsidian 60fps Code Diff & Benchmark Flip Stage (Fixed 100vw x 100dvh deep obsidian (#070B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop (side-by-side split legacy vs optimized panes) and 390x844 portrait mobile (clean stacked unified diff with legible monospace sizing and >= 72px bottom safe clearance above the compact capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Code Diff, Metrics & Export Popover (Fixed bottom-16 right-4 z-40 dark obsidian glass panel (bg-[#0D131F]/96 backdrop-blur-2xl border border-[#334155]/40 rounded-2xl p-4 shadow-2xl text-[#E6EDF7]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#05080E]/97 backdrop-blur-2xl border-l border-[#10B981]/24 text-[#E6EDF7] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian (#070B12) 100dvh stage must center the crisp terminal code-diff card and benchmark flip badge at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty black terminal or blank diff panes during t = 0.00s–1.20s: right from t = 0.00s, both the crimson legacy (−) block and the emerald optimized (+) async block MUST already be razor-sharp and legible alongside the benchmark telemetry badge.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real developer brands, real GitHub repository URLs, or proprietary IDE trademarks (no Vercel, Linear, GitHub, VS Code, Cursor, Raycast names), and never display any calendar dates or release years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp readable stacked mobile framing at 390x844 with >= 72px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.0-second cycle (420 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderCodeDiffFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every sweep beam coordinate, strikethrough width, syntax glow alpha, and benchmark flip angle is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on an empty terminal or typing from blank lines! Right at t = 0.00s, BOTH the Legacy crimson (−) block AND the Optimized emerald (+) async block are ALREADY completely rendered, syntax-highlighted, and razor-sharp inside the obsidian diff card, with the scan-highlight sweep already gleaming across the opening legacy bottleneck line and the benchmark badge cleanly displayed.
- Legacy Bottleneck Strike Sweep (0.00s–1.60s): A vertical-to-horizontal luminous crimson highlight beam glides smoothly down the legacy lines, drawing razor-sharp horizontal crimson strikethrough lines across the slow serial blocking statements ('for (const id of ids)', 'await db.fetchOne(id)') while dimming legacy opacity slightly to 0.58 so the optimization contrast pops unmistakably.
- Async Emerald Illumination & Benchmark Flip (1.40s–2.80s): A crisp cyan-emerald light sweep cascades down the optimized async replacement lines ('Promise.all', 'batchLoader.loadMany', 'edgeCache.warm'), brightening each line with subtle emerald edge luminescence and tiny check pips while at t = 2.05s–2.45s the header benchmark pill executes a snappy 3D mechanical vertical flip from '280ms' (crimson) into glowing emerald '14ms · 20x Faster' as the lower latency comparison meter snaps smoothly from full-width crimson down to a crisp 5% emerald sliver.
- Tack-Sharp Showcase Hold & Seamless Loop Wrap (2.45s–7.00s): From 2.45s to 5.60s (ensuring every mid-cycle capture lands on peak emerald glory), the struck-through legacy block, radiant optimized async block, and glowing '14ms · 20x Faster' badge hold crystal-clear with a subtle breathing emerald rim highlight; from 5.60s to 7.00s, the strikethroughs and emerald sweep gracefully recede back to crisp frame-0 poise for an imperceptible loop. Clicking the stage cycles across the 3 engineering refactor presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 2.80s (struck bottlenecks, illuminated async patch, glowing '14ms · 20x Faster' badge) while live editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D obsidian developer terminal code-diff showcase: precision dot-matrix dark studio stage (#070B12), elevated frosted obsidian card with 1px hairline border, syntax-tokenized monospace legacy (− crimson) and optimized (+ emerald) diff panes, animated strikethrough and phosphor glow sweeps, 3D vertical mechanical benchmark flip badge, and comparative latency bar. Zero external IDE screenshots or real software logos.

## Tone
Razor-sharp systems engineering craft — pitch obsidian glass, disciplined crimson-vs-emerald syntax contrast, surgical latency telemetry, and zero decorative bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-code-diff-patch-reveal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
