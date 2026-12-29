---
name: "AI Voice Agent Call Center SaaS"
rounded: "full"
colors:
  obsidian_pitch: "#06080E"
  glass_carbon_panel: "#0E1320"
  recessed_telemetry_well: "#151C2E"
  optical_rim_border: "#222D45"
  electric_signal_cyan: "#22D3EE"
  indigo_mesh_violet: "#818CF6"
  emerald_edge_sla: "#10B981"
  amber_latency_alert: "#F59E0B"
  signal_white: "#F8FAFC"
  telemetry_slate: "#94A3B8"
typography:
  hero_headlines_section_titles_metric_callouts: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  body_copy_feature_descriptions_transcripts_ui_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  latency_telemetry_sdk_code_snippets_json_payloads_pricing_numbers: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Generous precision-dark SaaS vertical cadence: max-w-[1220px] centered container with px-4 sm:px-6 lg:px-8 outer margins, py-16 sm:py-24 section spacing, 20px–24px bento card grid gaps, and strict 0px horizontal overflow across 390x844 mobile and 1440x900 desktop. Every interactive control, tab, slider thumb, and button meets >= 44px comfortable tap target height on mobile."
radius: "24px flagship hero console and simulator containers, 18px bento and pricing cards, 12px inner inspector wells and code blocks, 9999px status pills, voice chips, and CTA buttons."
---

# AI Voice Agent Call Center SaaS — Design System

## Overview
A high-conversion precision-dark developer and enterprise AI voice-agent platform SaaS flagship website for [BRAND] (`[BRAND_SLUG]`), headquartered in [CITY]. Features an interactive Web Audio synthesized voice-cadence & barge-in live call demo in the hero, an interactive SVG live call-flow node simulator with animated packet routing and JSON inspection, a sub-300ms latency waveform benchmark widget across global edge regions, a tabbed developer SDK quickstart, an interactive per-minute and peak-concurrency pricing calculator slider, an enterprise architecture & compliance section, and a static sandbox request modal.

- Audience: CTOs, voice engineering leads, contact-center operations directors, and SaaS founders deploying sub-300ms autonomous phone agents at enterprise scale.
- Tone: Precision dark SaaS engineering authority: obsidian optical glass, crisp telemetry monospace metrics, razor-sharp acoustic visualizations, calm enterprise confidence with zero buzzword fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Pitch** `#06080E` — Primary full-bleed precision-dark SaaS canvas background
- **Glass Carbon Panel** `#0E1320` — Translucent elevated bento cards, call console, node simulator stage, and pricing surfaces
- **Recessed Telemetry Well** `#151C2E` — Interactive input wells, code viewer backdrop, inactive tab pills, and waveform tracks
- **Optical Rim Border** `#222D45` — 1px precision hairline card borders, SVG node outlines, and subtle grid dividers
- **Electric Signal Cyan** `#22D3EE` — Primary acoustic waveform trace, live streaming packet pulses, active slider fills, and primary glow
- **Indigo Mesh Violet** `#818CF6` — Secondary optical glass bloom, agent voice channel accent, and node graph gradient accent
- **Emerald Edge SLA** `#10B981` — Sub-300ms target pass indicator, live edge operational pulse, and compliance badges
- **Amber Latency Alert** `#F59E0B` — Barge-in interrupt highlight and legacy chained-pipeline latency contrast bars
- **Signal White** `#F8FAFC` — High-contrast display headlines, active tabular numbers, and primary UI typography
- **Telemetry Slate** `#94A3B8` — Secondary architectural copy, axis labels, muted nav links, and footer captions

## Typography
- **Hero Headlines, Section Titles & Metric Callouts** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy, Feature Descriptions, Transcripts & UI Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Latency Telemetry, SDK Code Snippets, JSON Payloads & Pricing Numbers** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous precision-dark SaaS vertical cadence: max-w-[1220px] centered container with px-4 sm:px-6 lg:px-8 outer margins, py-16 sm:py-24 section spacing, 20px–24px bento card grid gaps, and strict 0px horizontal overflow across 390x844 mobile and 1440x900 desktop. Every interactive control, tab, slider thumb, and button meets >= 44px comfortable tap target height on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn precision-dark acoustic & infrastructure art: 60fps Canvas 2D dual-channel caller/agent voice waveforms, interactive connected SVG call-flow node graph with animated bezier packet streams, comparative silence-gap latency waveform visualizer, stacked breakdown charts, optical glass radial glows, and bespoke geometric vector company marks. Zero external images or raster files.

## Shapes
- Border radius: 24px flagship hero console and simulator containers, 18px bento and pricing cards, 12px inner inspector wells and code blocks, 9999px status pills, voice chips, and CTA buttons. (token: `full`)

## Components
- Sticky Translucent Obsidian Glass Header (Fixed full-width top bar (h-16, max-w-[1220px] mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between) with zero wrapping or overflow at 390px.)
- Hero Flagship & Interactive Web Audio Voice-Cadence Demo Console (Two-column balanced flagship hero (`grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center pt-28 pb-16 sm:pt-32 sm:pb-20`), with left 6 cols for headline/metrics and right 6 cols for the interactive Voice Console. Stacks cleanly on 390px mobile with full interactivity and zero clipping.)
- Enterprise Proof Strip (Horizontal hairline-bordered glass strip (`grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-4 py-6`) cleanly centered inside max-w-[1220px].)
- Interactive Live Call-Flow Node Simulator (Responsive split glass workbench (`grid-cols-1 lg:grid-cols-12 gap-6`), 8 cols for the responsive SVG call-flow node graph (scales cleanly inside a `viewBox` with crisp mobile legibility and clickable node cards) + 4 cols for the live JSON & latency stage inspector.)
- Sub-300ms Latency Waveform Benchmark Widget (Two-column precision telemetry panel (`grid-cols-1 lg:grid-cols-12 gap-6 bg-[#0E1320]/90 border border-[#222D45] rounded-[24px] p-5 sm:p-8`) adapting cleanly into a single stack on 390px mobile.)
- Developer Streaming SDK & Webhook Events Quickstart (12-column balanced split (`grid-cols-1 lg:grid-cols-12 gap-6 items-start`) with horizontally scrollable monospace code block preventing any mobile viewport overflow.)

## Do's and Don'ts
- Don't: Do NOT mention any real voice AI companies, telephony carriers, LLM providers, cloud vendors, or competitor names anywhere in copy, code samples, or comments.
- Don't: Do NOT display any calendar years, copyright years, or dates anywhere on the frontend UI (no 2024, 2025, 2026, 2027).
- Don't: Do NOT autoplay Web Audio before an explicit user click; initialize AudioContext strictly inside the Play Voice Demo or audio toggle click handler.
- Don't: Do NOT load external audio files (.mp3/.wav), external images, CDN fonts, CDN scripts, or call any external backend APIs.
- Don't: Do NOT ship source maps (build.sourcemap: false) or break relative asset paths (base: './').
- Don't: Do NOT allow horizontal overflow, clipped SVG node labels, overlapping controls, or unreadable micro-text on 390x844 mobile or 1440x900 desktop.

## Motion
- Real-time 60fps Canvas 2D dual-channel acoustic waveform in the Hero Voice Console animates smoothly in sync with the active call scenario and Web Audio synthesized prosody cadence, immediately flattening and re-triggering on user Barge-In interrupt within 120ms
- Interactive Call-Flow Node Simulator launches glowing cyan-to-violet SVG bezier light packets from node to node (Inbound SIP -> Streaming ASR -> Intent Router -> CRM/Calendar Tool -> Neural TTS -> Warm Transfer), pulsing each node border and logging exact millisecond timings as packets arrive
- Sub-300ms Latency Waveform Benchmark animates comparative acoustic response-gap traces smoothly whenever the user switches Edge Region or Network Profile, with 260ms ease-out stacked breakdown bar transitions
- Pricing Calculator sliders update tabular monthly totals, effective per-minute rates, and highlighted recommended plan card elevation smoothly in real time with zero layout jitter
- All waveform oscillations, packet animations, and reveal transitions strictly respect prefers-reduced-motion by rendering clean crisp static waveform snapshots and instant state switches

## Imagery
100% pure code-drawn precision-dark acoustic & infrastructure art: 60fps Canvas 2D dual-channel caller/agent voice waveforms, interactive connected SVG call-flow node graph with animated bezier packet streams, comparative silence-gap latency waveform visualizer, stacked breakdown charts, optical glass radial glows, and bespoke geometric vector company marks. Zero external images or raster files.

## Tone
Precision dark SaaS engineering authority: obsidian optical glass, crisp telemetry monospace metrics, razor-sharp acoustic visualizations, calm enterprise confidence with zero buzzword fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-voice-agent-call-center-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
