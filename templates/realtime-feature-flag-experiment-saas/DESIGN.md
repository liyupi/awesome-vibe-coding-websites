---
name: "Realtime Feature Flag Experiment SaaS"
rounded: "full"
colors:
  obsidian_ground: "#06090F"
  carbon_console_surface: "#0C121D"
  elevated_slate_panel: "#131C2B"
  signal_cyan: "#22D3EE"
  emerald_lift: "#10B981"
  crimson_rollback: "#F43F5E"
  guardrail_amber: "#F59E0B"
  frost_primary_ink: "#F1F5F9"
  steel_secondary_ink: "#94A3B8"
  precision_hairline: "#1E293B"
typography:
  precision_geometric_display_sans_for_headlines_section_titles_and_pricing_numbers: { family: "Space Grotesk", weights: [500, 600, 700] }
  crisp_ui_and_editorial_body_sans_for_copy_controls_and_faq: { family: "Inter", weights: [400, 500, 600, 700] }
  technical_monospace_for_flag_keys_hash_buckets_latency_metrics_json_rules_and_sdk_snippets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1320px engineering container with 24px desktop / 16px mobile outer padding, crisp 1px #1E293B borders, subtle 48px tactical dot-grid backdrop behind the hero, 96px desktop / 60px mobile vertical section rhythm, and strictly 0px horizontal overflow at 1440px and 390px."
radius: "Precision instrumentation radii: 14px on primary interactive console frames, 10px on cards and code windows, 8px on buttons and inputs, 999px on status pills and environment chips."
---

# Realtime Feature Flag Experiment SaaS — Design System

## Overview
A high-conversion precision-dark developer SaaS landing page for [BRAND], a real-time feature flag, progressive canary rollout, and statistical A/B experimentation platform. Features an interactive above-the-fold rollout and kill-switch simulator with live telemetry charts, a deterministic targeting evaluator, Bayesian experiment explorer, multi-language SDK tabs, and an interactive MAU pricing calculator.

- Audience: VP of Engineering, staff platform engineers, product engineers, and DevOps leads shipping high-frequency web, mobile, and backend releases.
- Tone: Surgical, candid, developer-native, and telemetry-driven — zero fluff, concrete millisecond latency numbers, real hash math, and crisp code examples.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Ground** `#06090F` — Primary dark viewport canvas with deep architectural contrast
- **Carbon Console Surface** `#0C121D` — Primary cards, interactive rollout console, SDK code block, and pricing panels
- **Elevated Slate Panel** `#131C2B` — Nested telemetry readouts, active segmented controls, and modal dialog surface
- **Signal Cyan** `#22D3EE` — Primary brand luminous accent for rollout slider track, active SDK tabs, edge relay pulses, and primary CTA glow
- **Emerald Lift** `#10B981` — Healthy flag status, positive conversion lift ribbon, passing guardrails, and active kill-switch armed state
- **Crimson Rollback** `#F43F5E` — Tripped kill-switch indicator, fault-injection error spike curve, and SLA threshold alerts
- **Guardrail Amber** `#F59E0B` — Canary warning badges, sample-ratio alert threshold, and staged cohort highlights
- **Frost Primary Ink** `#F1F5F9` — High-contrast headings, code values, and KPI numerals (WCAG AAA on obsidian)
- **Steel Secondary Ink** `#94A3B8` — Descriptions, chart axis ticks, and table metadata (WCAG AA compliant)
- **Precision Hairline** `#1E293B` — 1px structural card borders, chart gridlines, and code editor dividers

## Typography
- **Precision geometric display sans for headlines, section titles, and pricing numbers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Crisp UI and editorial body sans for copy, controls, and FAQ** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Technical monospace for flag keys, hash buckets, latency metrics, JSON rules, and SDK snippets** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1320px engineering container with 24px desktop / 16px mobile outer padding, crisp 1px #1E293B borders, subtle 48px tactical dot-grid backdrop behind the hero, 96px desktop / 60px mobile vertical section rhythm, and strictly 0px horizontal overflow at 1440px and 390px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn interactive SVG telemetry charts, Bayesian density plots, edge-streaming topology diagrams, deterministic hash flowcharts, and Lucide icons. Zero external images or CDN requests.

## Shapes
- Border radius: Precision instrumentation radii: 14px on primary interactive console frames, 10px on cards and code windows, 8px on buttons and inputs, 999px on status pills and environment chips. (token: `full`)

## Components
- Precision Sticky Navigation (Sticky 64px top bar on #06090F/90 with backdrop-blur-md and 1px bottom border (#1E293B).)
- Hero & Live Canary Rollout + Kill-Switch Console (12-column asymmetric split (5 cols editorial value prop + 7 cols live interactive console) inside max-w-[1320px] container; stacks cleanly on mobile with full-width slider and responsive SVG chart viewBox.)
- Deterministic Rule Targeting & Hash Evaluation Workbench (12-column split (5 cols context builder + 7 cols ordered rule evaluation stack) on #0C121D bordered cards; stacks cleanly on mobile.)
- Statistical A/B Experimentation & Guardrails Bay (Bordered #0C121D experimentation card with 7/5 desktop split and clean horizontal-scroll-free stacked cards on mobile.)
- Zero-Dependency SDKs & Edge Streaming Topology (12-column equal 6/6 split on desktop; stacked vertically on mobile with clean scrollable code block (`overflow-x-auto` strictly inside the `<pre>` container so the page never overflows).)
- Interactive MAU Pricing Calculator & Security Strip (Centered control rail above a 3-column pricing grid (1-column on mobile) and a 4-column compact compliance strip.)

## Do's and Don'ts
- Don't: No backend, API routes, real telemetry network polling, or real form endpoints — all charts, hash evaluations, sandbox key generation, and form confirmations run strictly client-side.
- Don't: No external CDN links, Google Fonts <link> tags, external scripts, or stock images — zero external HTTP requests at runtime.
- Don't: No real feature-flag or experimentation company names, logos, or trademarks anywhere; use only [BRAND], [BRAND_SLUG], and fictional customer companies.
- Don't: No calendar years, copyright years, or dates anywhere on the frontend UI (use rolling relative ticks like -30s, -15s, Now and quarterly/cycle labels).
- Don't: No source maps in production build (build.sourcemap: false), keep Vite base: './', and keep dist/ well under 20 MB.
- Don't: Never hide page sections with clip-path or opacity: 0 waiting for IntersectionObserver; every section must remain visible by default.
- Don't: Guarantee 0px horizontal overflow at both 1440px desktop and 390px mobile viewports (confine code block horizontal scroll strictly inside the <pre> element).
- Don't: Never mention VibeFather anywhere in site copy except the optional [CREDIT] footer link, and never name any competitor.

## Motion
- Subtle luminous cyan-to-emerald radial atmospheric mesh behind the hero console with zero visual clutter over copy
- Continuous 600ms live telemetry ticker scrolling the SVG conversion-lift and error-rate sparklines smoothly, with instant interactive response when dragging the rollout slider, injecting a fault spike, or tripping the kill switch (plus Pause/Live button)
- Tactile kill-switch toggle transition (200ms) switching console border ring and status pulse between Emerald (#10B981) and Crimson (#F43F5E) with an 18ms rollback confirmation banner
- Smooth tab indicator glide across SDK language tabs and Bayesian metric selectors (180ms ease-out)
- Animated data-packet pulse dots flowing along SVG paths in the Edge Streaming Architecture diagram (disabled cleanly under prefers-reduced-motion)

## Imagery
100% crisp code-drawn interactive SVG telemetry charts, Bayesian density plots, edge-streaming topology diagrams, deterministic hash flowcharts, and Lucide icons. Zero external images or CDN requests.

## Tone
Surgical, candid, developer-native, and telemetry-driven — zero fluff, concrete millisecond latency numbers, real hash math, and crisp code examples.

---
— Prompt by VibeFather · https://vibefather.ai/t/realtime-feature-flag-experiment-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
