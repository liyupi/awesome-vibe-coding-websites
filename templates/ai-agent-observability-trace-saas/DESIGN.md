---
name: "AI Agent Observability Trace SaaS"
rounded: "full"
colors:
  deep_obsidian_canvas: "#07080C"
  carbon_instrument_panel: "#0E1118"
  elevated_trace_surface: "#151A24"
  razor_structural_border: "#222A3A"
  luminous_ice_ink: "#F1F5F9"
  cool_telemetry_slate: "#94A3B8"
  luminous_cyan_signal: "#22D3EE"
  emerald_delta_green: "#10B981"
  amber_bottleneck_warning: "#F59E0B"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_interface_controls: { family: "Inter", weights: [400, 500, 600] }
  trace_waterfall_json_payloads_sdk_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1320px centered precision container with 20px mobile / 36px desktop gutters, razor 1px #222A3A section dividers, tight instrument-grade internal padding (16px–24px) inside debugger panels, and 80px–104px vertical spacing between major marketing sections."
radius: "Crisp developer precision: 8px radius on major panels and debugger chassis, 6px on code blocks and cards, 4px on span bars and micro-badges, 9999px strictly for status indicator dots and compact pill toggles."
---

# AI Agent Observability Trace SaaS — Design System

## Overview
Build a high-conversion commercial dark developer SaaS landing page for [BRAND], an AI agent observability, execution trace waterfall, and token-cost optimization platform. The hero centers on a genuinely interactive agent execution waterfall debugger where visitors click spans (Planner -> Tool Call -> Retrieval -> Synthesizer) to inspect prompts, latency bottlenecks, and token-cost deltas, paired with a monthly token-volume pricing slider, copyable SDK integration tabs, an enterprise security topology matrix, and a free-tier workspace signup modal.

- Audience: AI platform engineers, CTOs, LLM infrastructure leads, and founding engineers shipping production multi-step AI agents who need deterministic latency debugging and token cost control.
- Tone: Technical, razor-sharp, metric-backed, and calm: built by systems engineers for systems engineers, avoiding vague AI buzzwords.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Canvas** `#07080C` — Primary viewport background with subtle radial luminous mesh atmosphere in hero
- **Carbon Instrument Panel** `#0E1118` — Debugger chassis, bento cards, SDK code frames, pricing cards, and modal surfaces
- **Elevated Trace Surface** `#151A24` — Selected waterfall rows, active inspector tabs, dropdown pills, and hover surface lift
- **Razor Structural Border** `#222A3A` — Crisp 1px grid borders, timeline ruler ticks, table rules, and code panel dividers
- **Luminous Ice Ink** `#F1F5F9` — Primary headlines, tabular KPI readouts, active tab labels, and high-contrast values
- **Cool Telemetry Slate** `#94A3B8` — Secondary descriptions, span metadata captions, axis ticks, and code comments
- **Luminous Cyan Signal** `#22D3EE` — Primary brand accent, Planner/Retrieval waterfall bars, active focus rings, and hero mesh glow
- **Emerald Delta Green** `#10B981` — Synthesizer span bars, cost-reduction badges, passing guardrail evaluations, and savings highlights
- **Amber Bottleneck Warning** `#F59E0B` — Latency hotspot bars, redundant context alerts, and tool retry telemetry markers

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Interface Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Trace Waterfall, JSON Payloads & SDK Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1320px centered precision container with 20px mobile / 36px desktop gutters, razor 1px #222A3A section dividers, tight instrument-grade internal padding (16px–24px) inside debugger panels, and 80px–104px vertical spacing between major marketing sections.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn developer telemetry visuals: interactive Gantt trace waterfall bars, custom inline SVG token-burn area charts, encrypted VPC data-flow topology diagram, syntax-highlighted SDK snippets, geometric SVG loom-pulse monogram, and Lucide icons. Zero external images.

## Shapes
- Border radius: Crisp developer precision: 8px radius on major panels and debugger chassis, 6px on code blocks and cards, 4px on span bars and micro-badges, 9999px strictly for status indicator dots and compact pill toggles. (token: `full`)

## Components
- Precision Sticky Navigation Bar (Sticky 64px top bar on #07080C/90 with backdrop-blur and 1px bottom #222A3A border inside max-w-[1320px] container.)
- Hero & Live Interactive Agent Execution Waterfall Debugger (Centered hero header above a 12-column framed debugger application shell (7 cols waterfall list + 5 cols span inspector on desktop; stacks vertically cleanly at <1024px with zero horizontal overflow at 390px mobile).)
- Telemetry & Cost Governance Bento Grid (12-column bento grid (7+5 top row, 6+6 bottom row on desktop; clean single-column stack on 390px mobile) framed with 1px #222A3A borders.)
- Zero-Overhead SDK Integration & Ingest Benchmarks (7/5 two-column split on desktop; code block has clean horizontal inner scroll (overflow-x-auto inside min-w-0 container) so the 390px mobile page never overflows.)
- Interactive Monthly Token-Volume Pricing Slider & Tiers (Full-width slider control strip framed in #0E1118 above a 3-column tier grid; single column on mobile.)
- Enterprise Security Matrix & Deployment Topology (3x2 security grid on desktop (1-column on mobile) paired with a full-width framed SVG architecture topology card.)

## Do's and Don'ts
- Don't: Do not mention any real observability, APM, cloud, or AI lab brand names anywhere in UI copy, SDK snippets, or trace payloads; use only [BRAND] and fictional models like Aegis-4.2 and Strata-Mini.
- Don't: Do not display any calendar dates, release dates, timestamps with years, or copyright years anywhere on the frontend UI; use relative millisecond offsets (+142ms) and relative 00h–24h windows.
- Don't: Do not load external CDN fonts, scripts, icons, or images; everything must bundle locally with zero outbound network requests.
- Don't: Do not leave any section invisible behind scroll-triggered opacity:0 or clip-path traps; all sections must be visible by default and respect prefers-reduced-motion.
- Don't: Do not emit source maps or make backend API calls; build static files to dist/ with Vite base: './' and zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Do not allow horizontal page overflow at 390px mobile or 1440px desktop; ensure code panels and waterfall lists wrap or scroll cleanly within min-w-0 containers.
- Don't: Do not mention VibeFather in site copy except the optional [CREDIT] footer link, and never mention any competitor names.

## Motion
- Smooth width and position transitions (260ms cubic-bezier(0.22, 1, 0.36, 1)) on waterfall Gantt bars when switching trace scenarios or toggling Simulated Cache Optimization.
- Subtle luminous cyan/emerald radial background gradient drift (18s slow loop, paused under prefers-reduced-motion) behind the hero debugger.
- Crisp 160ms border-luminance highlight on span rows, SDK tabs, and pricing cards with tabular-nums counter transitions on live slider recalculation.
- 200ms modal fade-and-scale entrance with Escape key and backdrop dismissal.

## Imagery
100% code-drawn developer telemetry visuals: interactive Gantt trace waterfall bars, custom inline SVG token-burn area charts, encrypted VPC data-flow topology diagram, syntax-highlighted SDK snippets, geometric SVG loom-pulse monogram, and Lucide icons. Zero external images.

## Tone
Technical, razor-sharp, metric-backed, and calm: built by systems engineers for systems engineers, avoiding vague AI buzzwords.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-agent-observability-trace-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
