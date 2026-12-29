---
name: "AI Reasoning Chain Accordion Card"
rounded: "full"
colors:
  studio_obsidian: "#080A0F"
  card_slate: "#0F131C"
  sub_surface_ink: "#151B28"
  hairline_graphite: "#232B3E"
  electric_indigo: "#6366F1"
  cyan_pulse: "#22D3EE"
  emerald_verified: "#34D399"
  pure_chalk: "#F4F6FB"
  muted_steel: "#94A3B8"
typography:
  display_headings_and_model_badge: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_copy_and_reasoning_body: { family: "Inter", weights: [400, 500, 600] }
  timers_tool_payloads_sql_code_snippets: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered studio stage with min-h-screen flex centering and 16px mobile / 32px desktop outer padding; single component container capped at max-w-[640px] w-full; internal card padding 20px–24px with 10px–12px vertical rhythm between timeline step pills."
radius: "Outer component card 20px, nested reasoning accordion container 14px, individual step/tool pills 10px, inline status badges and corner chrome pill 9999px."
---

# AI Reasoning Chain Accordion Card — Design System

## Overview
A standalone pure-stage AI deep-reasoning trace accordion component centered on a uniform deep obsidian studio canvas. It opens directly in its signature active state with an expanded chronological chain of collapsible thought and tool-call pills, a live streaming thinking timer, directional shimmer highlight, and a crisp synthesized conclusion card beneath.

- Audience: Frontend engineers, AI product designers, and indie founders building agentic interfaces, reasoning chat streams, or copilot diagnostics.
- Tone: Precision dark engineering craft: calm, technical, sharp-edged, and high-contrast.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#080A0F` — Flat uniform pure studio canvas backdrop filling the entire viewport
- **Card Slate** `#0F131C` — Primary elevated reasoning card surface with 1px hairline border
- **Sub-Surface Ink** `#151B28` — Nested accordion trace well, tool-call pills, and code snippet block
- **Hairline Graphite** `#232B3E` — Crisp 1px structural borders, timeline rail, and dividers
- **Electric Indigo** `#6366F1` — Primary active accent for thinking pulse, active step dot, and interactive highlights
- **Cyan Pulse** `#22D3EE` — Secondary luminous accent for shimmer sweep, tool badges, and telemetry numbers
- **Emerald Verified** `#34D399` — Completed reasoning step checkmarks and verification status pills
- **Pure Chalk** `#F4F6FB` — Primary headline, query text, and answer body text (WCAG AAA on #0F131C)
- **Muted Steel** `#94A3B8` — Secondary step summaries, latency labels, and subtle metadata

## Typography
- **Display headings and model badge** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI copy and reasoning body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Timers, tool payloads, SQL/code snippets** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered studio stage with min-h-screen flex centering and 16px mobile / 32px desktop outer padding; single component container capped at max-w-[640px] w-full; internal card padding 20px–24px with 10px–12px vertical rhythm between timeline step pills.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector UI craft: custom geometric SVG brand emblem, Lucide icons (Sparkles, ChevronDown, Terminal, Database, CheckCircle2, RotateCcw, Copy, Check, Volume2, VolumeX, Code2, SlidersHorizontal, X), CSS hairline glow accents, and zero raster bitmaps.

## Shapes
- Border radius: Outer component card 20px, nested reasoning accordion container 14px, individual step/tool pills 10px, inline status badges and corner chrome pill 9999px. (token: `full`)

## Components
- Pure Studio Stage Shell (Full-viewport flexbox stage (min-h-screen w-full bg-[#080A0F] flex items-center justify-center p-4 sm:p-8) holding strictly one centered component shell plus the detached corner chrome pill.)
- Query Header & Live Reasoning Accordion (Vertical stack inside the 640px card: compact prompt row, rounded-14px #151B28 trace container with a crisp 1px #232B3E vertical timeline rail connecting 10px status nodes to interactive full-width step pills. On 390px mobile, tool badges wrap cleanly onto a second line with zero truncation or overflow.)
- Synthesized Answer & Copyable Snippet Reveal (Seamless lower compartment separated by a crisp 1px #232B3E hairline inside the main card; mono code block uses overflow-x-auto inside its own rounded-10px container so mobile viewports never overflow horizontally.)
- Corner Stage Chrome & TSX Code Drawer (Floating bottom-right pill (`fixed bottom-4 right-4`, height 36px, rounded-full, bg-[#121723]/90 backdrop-blur-md border border-[#263047]) plus conditional right-hand slide-over code drawer (`max-w-[520px] w-[calc(100vw-2rem)]`) that stays closed by default.)

## Do's and Don'ts
- Don't: Do not add any top navigation bar, marketing hero headline, explanatory paragraphs, feature grid, sidebar, or footer outside the single centered component.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating control pill wrapper or on the optional slide-over TSX code drawer.
- Don't: Do not load any remote fonts, CDN scripts, analytics, external APIs, or hotlinked images.
- Don't: Do not mention any real AI company, proprietary model brand, real software company, or competitor name anywhere in copy, traces, or code.
- Don't: Do not include any calendar years or real-world dates anywhere in copy, logs, or metadata.
- Don't: Do not use clip-path or zero-height IntersectionObserver traps that could render the initial card blank or half-hidden on load.
- Don't: Do not emit source maps in dist/ or cause horizontal overflow at 390x844 mobile viewport.
- Don't: Do not auto-play Web Audio sounds before a user click or omit a visible mute toggle inside the corner pill.

## Motion
- Directional metallic shimmer gradient sweeping across the active reasoning header label over 1800ms linear infinite while streaming is active.
- Smooth CSS grid-template-rows (0fr to 1fr) and opacity spring transition (320ms cubic-bezier(0.22, 1, 0.36, 1)) for both the outer reasoning chain accordion and individual tool-step detail drawers.
- Live tabular-nums elapsed timer ticking smoothly in 100ms increments during streaming or replay, settling with a gentle emerald checkmark pop (240ms cubic-bezier(0.34, 1.56, 0.64, 1)).
- Subtle 1px indigo-to-cyan top specular edge highlight and tactile scale(0.985) press detent on interactive pills and replay buttons.
- Full prefers-reduced-motion media query disabling shimmer translation, pulsing rings, and spring overshoot for crisp instant transitions.

## Imagery
100% code-drawn vector UI craft: custom geometric SVG brand emblem, Lucide icons (Sparkles, ChevronDown, Terminal, Database, CheckCircle2, RotateCcw, Copy, Check, Volume2, VolumeX, Code2, SlidersHorizontal, X), CSS hairline glow accents, and zero raster bitmaps.

## Tone
Precision dark engineering craft: calm, technical, sharp-edged, and high-contrast.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-reasoning-chain-accordion-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
