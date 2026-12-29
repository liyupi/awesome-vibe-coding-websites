---
name: "Serverless Edge Database Cloud Platform"
rounded: "full"
colors:
  void_obsidian: "#06080D"
  graphite_console: "#0E131D"
  elevated_slate: "#151C2B"
  luminous_cyan: "#22D3EE"
  signal_emerald: "#10B981"
  lineage_violet: "#818CF8"
  snow_ink: "#F1F5F9"
  hairline_border: "#1F293B"
typography:
  display_headlines_and_technical_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_ui_controls_and_feature_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  sql_editor_cli_commands_latencies_and_pricing_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered max-w-7xl container with 24px horizontal padding (16px on 390px mobile), 88px section vertical rhythm, and crisp 16px–24px internal console padding."
radius: "12px outer console & bento frames, 8px inner code blocks and buttons, 999px status pills and branch badges."
---

# Serverless Edge Database Cloud Platform — Design System

## Overview
A flagship Precision Dark SaaS platform website for [BRAND], a global serverless edge SQL database. Combines a live luminous edge-circuit topology hero, an interactive SQL branching & sub-15ms global region latency playground, an architectural bento showcase, a live usage-based pricing calculator, and a multi-language developer docs quickstart.

- Audience: Backend engineers, technical founders, full-stack teams, and platform architects evaluating modern serverless SQL infrastructure.
- Tone: Precision-engineered, ultra-crisp, calm, technical, zero marketing fluff, and deeply responsive to user interaction.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#06080D` — Primary page background and deep infrastructure canvas
- **Graphite Console** `#0E131D` — Cards, SQL playground shell, pricing calculator container, and sticky header
- **Elevated Slate** `#151C2B` — Code editors, active tabs, telemetry readouts, and interactive rows
- **Luminous Cyan** `#22D3EE` — Primary hero glow, animated circuit signal packets, selected PoP nodes, and active controls
- **Signal Emerald** `#10B981` — Second strong hero color for active production SQL branches, sub-15ms latency badges, and operational telemetry
- **Lineage Violet** `#818CF8` — Secondary accent for experimental preview branches and storage tier chart segments
- **Snow Ink** `#F1F5F9` — Primary headings, tabular metrics, and high-contrast body text
- **Hairline Border** `#1F293B` — Precision 1px dividers separating bento cards, SQL tables, and navigation

## Typography
- **Display headlines and technical section titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, UI controls, and feature descriptions** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **SQL editor, CLI commands, latencies, and pricing telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered max-w-7xl container with 24px horizontal padding (16px on 390px mobile), 88px section vertical rhythm, and crisp 16px–24px internal console padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-rendered interactive HTML5 Canvas luminous circuit topology, custom inline SVG architecture schematics, latency bar charts, and Lucide icons — zero external image URLs.

## Shapes
- Border radius: 12px outer console & bento frames, 8px inner code blocks and buttons, 999px status pills and branch badges. (token: `full`)

## Components
- Precision Sticky Header (Sticky 64px bar on #06080D/88 with backdrop blur and 1px #1F293B bottom border. On 390px mobile, folds center anchor links into a crisp toggleable drawer while keeping brand mark, menu toggle, and primary CTA aligned with zero overflow.)
- Luminous Edge-Circuit Topology Hero (12-column desktop grid (5 cols copy / 7 cols luminous circuit topology card) with 56px top padding so the entire hero + interactive circuit canvas fits crisply in 1440×900. Collapses cleanly to stacked 1-column layout on 390px mobile with touch-friendly PoP selector pills.)
- Interactive Live SQL Branching & Edge Latency Playground (Full-width rounded-xl #0E131D console with 1px #1F293B border; 2-column split (48% SQL editor / 52% live results & latency telemetry) on desktop, cleanly stacked with scrollable data tables on 390px mobile.)
- Serverless Architecture Bento Showcase (12-column responsive bento grid (col-span-7 / col-span-5 / col-span-4 mixes) collapsing cleanly to single column on mobile 390px with consistent 16px gaps.)
- Transparent Usage Pricing Calculator & Tiers (2-column calculator grid (60% sliders / 40% live estimate summary) above a 3-column tier card row; collapses smoothly to single column on 390px mobile.)
- Developer Quickstart & SDK Showcase (2-column asymmetric layout (5 cols checklist / 7 cols interactive tabbed code console) stacking cleanly on mobile 390px with horizontal overflow confined safely inside `<pre>` blocks.)

## Do's and Don'ts
- Don't: Never mention real cloud database or infrastructure brands anywhere in copy, code snippets, comparisons, or CLI prefixes.
- Don't: Never load external images, fonts, scripts, icons, or telemetry endpoints from remote CDNs.
- Don't: Never display calendar years or dates anywhere in query rows, logs, footers, or headers (use relative timestamps like '12ms ago' or LSN offsets).
- Don't: Never use bare href='./' links; use valid fragment anchors (#playground, #pricing) or button actions.
- Don't: Never include backend APIs, live database connections, analytics scripts, or production source maps.
- Don't: Never hide sections with clip-path or opacity: 0 waiting for IntersectionObserver triggers.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer link.

## Motion
- Continuous 60fps luminous cyan and emerald signal pulses flowing along precision PCB circuit traces from the Primary Write Core to 6 global edge PoPs
- Instant 180ms telemetry transitions when switching SQL branches, executing queries, or clicking edge region nodes
- Smooth tabular number updates and stacked cost bar transitions as pricing calculator sliders move
- Subtle radial spotlight hover border highlight on architecture bento cards
- Respect prefers-reduced-motion by pausing traveling circuit packets while preserving crisp glowing static traces

## Imagery
100% code-rendered interactive HTML5 Canvas luminous circuit topology, custom inline SVG architecture schematics, latency bar charts, and Lucide icons — zero external image URLs.

## Tone
Precision-engineered, ultra-crisp, calm, technical, zero marketing fluff, and deeply responsive to user interaction.

---
— Prompt by VibeFather · https://vibefather.ai/t/serverless-edge-database-cloud-platform · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
