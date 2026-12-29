---
name: "Cloud GPU Inference Cluster SaaS"
rounded: "none"
colors:
  obsidian_canvas: "#06070A"
  graphite_panel: "#0D1016"
  carbon_recessed: "#131822"
  hairline_grid: "#1F2633"
  active_hairline: "#303B4F"
  volt_lime: "#C8FF2E"
  signal_cyan: "#22E3FF"
  thermal_amber: "#FFB020"
  titanium_white: "#F4F7FB"
  slate_mist: "#94A3B8"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_interface_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  telemetry_code_pricing_figures: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Precision 1440px max-width architectural container with 24px horizontal padding on desktop (16px on mobile), 1px structural hairline frame borders between major bands, 88px–112px vertical rhythm on desktop (56px on mobile), and crisp 16px–24px internal panel padding."
radius: "Industrial sharp geometry: 2px–6px subtle corner chamfers on cards, buttons, and inputs; full pill radius strictly reserved for tiny live status indicators and metric chips."
---

# Cloud GPU Inference Cluster SaaS — Design System

## Overview
A flagship commercial AI infrastructure SaaS marketing website for [BRAND], a sub-second serverless GPU inference and autoscaling model cluster platform. Built with precision dark architectural grids, electric volt-lime and high-frequency cyan telemetry visuals, an above-the-fold interactive cluster throughput canvas, a live GPU tier selector and per-second cost/throughput benchmark calculator, a clickable global edge cold-start latency map, a tabbed CLI/SDK quickstart workbench with simulated deployment logs, and a slide-over sandbox provisioning drawer.

- Audience: ML infrastructure leads, AI startup founders, systems engineers, and CTOs evaluating serverless GPU inference latency, throughput economics, and developer ergonomics.
- Tone: Technical, surgical, confident, metrics-first, zero marketing fluff; crisp engineering language backed by concrete tabular figures.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Canvas** `#06070A` — Primary full-page background
- **Graphite Panel** `#0D1016` — Elevated surface for bento cards, calculators, and modals
- **Carbon Recessed** `#131822` — Code console inset, slider tracks, and table headers
- **Hairline Grid** `#1F2633` — 1px structural grid borders and section dividers
- **Active Hairline** `#303B4F` — Hover and focused panel outlines
- **Volt Lime** `#C8FF2E` — Primary conversion CTA, active telemetry pulses, and key benchmark highlights
- **Signal Cyan** `#22E3FF` — Secondary hero accent, edge routing arcs, and throughput graph series
- **Thermal Amber** `#FFB020` — Burst spike alerts, latency warnings, and active traffic indicators
- **Titanium White** `#F4F7FB` — Primary headings and high-contrast numeric readouts
- **Slate Mist** `#94A3B8` — Body copy, descriptions, and secondary labels (WCAG AA on Obsidian)

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Interface Copy** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry, Code & Pricing Figures** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Precision 1440px max-width architectural container with 24px horizontal padding on desktop (16px on mobile), 1px structural hairline frame borders between major bands, 88px–112px vertical rhythm on desktop (56px on mobile), and crisp 16px–24px internal panel padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn visual craft: custom HTML5 Canvas 2D isometric GPU cluster telemetry visualizer, high-precision dot-matrix SVG world edge mesh map, inline SVG benchmark charts, schematic capability diagrams, and crisp Lucide icons. Zero external image requests, zero stock photography, zero vendor logos.

## Shapes
- Border radius: Industrial sharp geometry: 2px–6px subtle corner chamfers on cards, buttons, and inputs; full pill radius strictly reserved for tiny live status indicators and metric chips. (token: `none`)

## Components
- Sticky Precision Navigation Bar (Fixed 68px full-width bar over translucent Obsidian Glass (rgba(6,7,10,0.86) + backdrop-blur-md) with a crisp 1px #1F2633 bottom hairline. Flex row space-between inside max-w-[1440px] container.)
- Hero & Live Cluster Telemetry Console (Full-bleed precision grid backdrop with subtle radial Volt and Cyan atmospheric glow (never overpowering text contrast). 12-column asymmetric split above the fold at 1440x900 (5 cols left copy + KPIs, 7 cols right interactive telemetry console), stacking cleanly to single-column with zero overflow at 390x844.)
- Architectural Bento Capability Grid (Asymmetric 12-column architectural bento layout on desktop (row 1: 7 cols + 5 cols; row 2: 4 cols + 4 cols + 4 cols; row 3: full-width split 6 + 6 or 5 + 7) separated by razor-sharp 1px #1F2633 hairlines; single-column stacked grid on mobile.)
- Interactive GPU Tier Selector & Cost/Throughput Benchmark Calculator (12-column split workbench (5 cols stacked accelerator cards on left, 7 cols interactive calculator console + live SVG comparison chart on right) framed in #0D1016 with recessed #131822 metric wells. Fully responsive stack on mobile with comfortable slider thumbs.)
- Global Edge Cold-Start Latency Map (Asymmetric 12-column showcase: 8-column responsive 16:9 SVG map canvas on the left (cleanly scaled on mobile via viewBox with clickable node chips underneath for easy thumb selection) and a 4-column docked Telemetry Inspector card on the right.)
- Developer Quickstart CLI & SDK Workbench (12-column balanced split (5 cols interactive step rail, 7 cols tabbed code editor + simulated terminal console) with crisp syntax token colors (Volt Lime strings, Signal Cyan keywords, Amber flags, Slate comments).)

## Do's and Don'ts
- Don't: Never mention any real cloud GPU providers, commercial hardware vendors, or trademarked accelerator SKUs; use strictly the fictional [BRAND] and fictional accelerator SKUs (Pulse-48L, Aether-80X, Aether-144S, Quasar-192Q).
- Don't: Never display any calendar dates, years, copyright years, or dated blog/changelog entries anywhere in the frontend UI.
- Don't: Never make external network requests: no Google Fonts, no CDN scripts, no stock photo hotlinks, no external map tiles, and no backend form submissions.
- Don't: Never mention VibeFather (except optional [CREDIT]) or any third-party template marketplace or competitor name anywhere in copy, comments, or metadata.
- Don't: Never output source maps (build.sourcemap: false) or ship files outside dist/.
- Don't: Never hide sections with clip-path or opacity:0 gated exclusively on IntersectionObserver; keep all content visible by default and enhance with subtle motion that respects prefers-reduced-motion.
- Don't: Never allow horizontal scroll overflow on either 1440x900 desktop or 390x844 mobile viewports; verify responsive grids, code blocks, and tables wrap or scroll strictly within bounded containers.

## Motion
- Hero HTML5 Canvas runs a smooth 60fps isometric GPU mesh and real-time streaming token waveform in Volt Lime (#C8FF2E) and Signal Cyan (#22E3FF), visibly accelerating replica activity when the visitor clicks 'Simulate Traffic Spike'.
- Interactive calculator sliders and accelerator tier cards smoothly interpolate tabular monospace figures and animate SVG comparison bars via 240ms cubic-bezier(0.22, 1, 0.36, 1) transitions.
- Global edge latency map renders subtle continuous packet pulses along SVG Bezier arcs between PoP nodes and expands crisp radar ping rings when the user triggers 'Run Latency Probe'.
- Subtle tactile press detents (scale 0.985) on primary Volt buttons and clean hairline glow transitions on hover; all content renders visible by default with zero clip-path hiding and full prefers-reduced-motion fallback.

## Imagery
100% pure code-drawn visual craft: custom HTML5 Canvas 2D isometric GPU cluster telemetry visualizer, high-precision dot-matrix SVG world edge mesh map, inline SVG benchmark charts, schematic capability diagrams, and crisp Lucide icons. Zero external image requests, zero stock photography, zero vendor logos.

## Tone
Technical, surgical, confident, metrics-first, zero marketing fluff; crisp engineering language backed by concrete tabular figures.

---
— Prompt by VibeFather · https://vibefather.ai/t/cloud-gpu-inference-cluster-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
