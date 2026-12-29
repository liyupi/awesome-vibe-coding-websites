---
name: "New Year Side Hustle Launch Planner"
rounded: "full"
colors:
  obsidian_base: "#07090D"
  carbon_panel: "#0E121A"
  graphite_recessed: "#151B26"
  volt_lime: "#C8FF2E"
  signal_cyan: "#22D3EE"
  warm_amber: "#F59E0B"
  chalk_primary: "#F1F5F9"
  steel_secondary: "#94A3B8"
  hairline_border: "#1E2736"
typography:
  display_headings_and_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_copy_checklists_and_labels: { family: "Inter", weights: [400, 500, 600] }
  kpi_numbers_week_indices_funnel_math_and_code_markdown_preview: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight architectural SaaS grid: 1360px max container width, 24px horizontal desktop padding (16px on mobile), 20px–24px card padding, 16px bento gutters, and 28px–36px vertical spacing between major workspace modules."
radius: "Crisp technical geometry: 12px for primary workspace cards, 8px for inputs, Gantt bars, and buttons, 6px for status badges and filter pills, 9999px only for micro status dots and slider thumbs."
---

# New Year Side Hustle Launch Planner — Design System

## Overview
Build [BRAND], a precision dark-mode 90-day New Year side-hustle and micro-SaaS launchpad web application for shipping [PRODUCT_NAME] ([PRODUCT_PITCH]) for [TARGET_AUDIENCE]. Styled with obsidian telemetry surfaces, hairline grid borders, electric volt-lime action/revenue accents, and signal-cyan phase flow indicators, the app opens directly into a rich, pre-populated interactive workspace featuring: (1) a live Hero Sprint Telemetry Deck with a custom SVG radial launch readiness gauge and 4 dynamic KPI readouts; (2) an interactive 12-week horizontal Gantt shipping timeline (Week 1–12 across Validation, MVP, Waitlist, Public Launch, and First 10 Paying Customers) with clickable status cycling, inline editing, phase filtering, and milestone creation; (3) a real-time Reverse MRR Funnel Calculator with sliders, scenario presets, a 4-stage SVG funnel diagram, and an ARPU sensitivity matrix; (4) a filterable multi-channel Customer Acquisition Playbook checklist; (5) a Week 1–12 Weekly Revenue & Traction Log with an interactive SVG cumulative MRR vs. target curve; and (6) automatic localStorage persistence, 1-click Markdown launch plan export (copy + .md download), JSON backup/restore, and clean @media print support. All copy and seed data live in a single src/content.ts file with zero hardcoded calendar years or fixed dates.

- Audience: Indie hackers, solo developers, product designers, and side-project founders executing a disciplined 90-day sprint from raw idea to first recurring revenue.
- Tone: Architectural, crisp, pragmatic, telemetry-driven, and founder-focused — zero motivational cliches, zero fluff, every metric actionable.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Base** `#07090D` — Primary full-bleed application background canvas
- **Carbon Panel** `#0E121A` — Elevated bento cards, Gantt container, calculator deck, and ledger panels
- **Graphite Recessed** `#151B26` — Input wells, inactive pill tracks, table zebra strips, and modal inset areas
- **Volt Lime** `#C8FF2E` — Primary CTA buttons, shipped milestone bars, MRR trajectory curve, and primary telemetry ring (paired with #07090D text)
- **Signal Cyan** `#22D3EE` — Secondary hero accent, in-progress Gantt bars, active sprint week marker, funnel flow connectors, and customer bar series
- **Warm Amber** `#F59E0B` — Blocked/at-risk milestone alerts, churn drag warnings, and high-leverage callout badges
- **Chalk Primary** `#F1F5F9` — Primary headings, tabular KPI numbers, and active navigation labels
- **Steel Secondary** `#94A3B8` — Muted labels, helper captions, axis ticks, and table metadata
- **Hairline Border** `#1E2736` — Crisp 1px architectural card borders, Gantt gridlines, and section dividers

## Typography
- **Display headings and section titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface copy, checklists, and labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **KPI numbers, week indices, funnel math, and code/Markdown preview** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight architectural SaaS grid: 1360px max container width, 24px horizontal desktop padding (16px on mobile), 20px–24px card padding, 16px bento gutters, and 28px–36px vertical spacing between major workspace modules.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn vector visuals and icons: custom geometric [BRAND] SVG mark, dual-ring SVG Launch Readiness Gauge, 4-stage tapered SVG Reverse MRR Funnel diagram, responsive dual-series SVG Revenue & Customer Trajectory Chart, subtle dot-matrix telemetry surface textures, and crisp Lucide icons. Zero external raster photos or stock images.

## Shapes
- Border radius: Crisp technical geometry: 12px for primary workspace cards, 8px for inputs, Gantt bars, and buttons, 6px for status badges and filter pills, 9999px only for micro status dots and slider thumbs. (token: `full`)

## Components
- Sticky Command Bar (Sticky top bar (`h-14`, `bg-[#07090D]/90 backdrop-blur-md border-b border-[#1E2736]`) spanning full width with 1360px inner flex container. On mobile (<768px), top row holds brand mark + 'Export .md' button, with a clean horizontal scrollable sub-strip below for the 4 section links and week selector.)
- Hero Sprint Telemetry Deck (Asymmetric 12-column bento deck (`lg:grid-cols-12 gap-4`) inside a Carbon Panel card accented by a subtle radial Volt-Lime/Signal-Cyan top-right ambient hairline glow and micro dot-grid header texture. Left spans 7 columns with a 2x2 KPI subgrid (4-up on wide or 2x2 crisp cards); right spans 5 columns holding the SVG radial gauge and 5-phase breakdown. Stacks cleanly to single column on 390px mobile.)
- Interactive 12-Week Gantt Shipping Timeline (Full-width Carbon Panel (`border border-[#1E2736] rounded-xl`). Left pinned column (`280px` on desktop) lists phase badge, clickable status dot, milestone title, and edit trigger; right 12-column CSS grid renders week headers (`W01`–`W12`), subtle alternating vertical bands, positioned rounded Gantt bars (`grid-column: start / span duration`), and the active week vertical beacon line. On 390px mobile, defaults cleanly to a compact stacked Phase List view with week range badges (`W03–W05`) and clickable status pills, while still allowing users to toggle the horizontally scrollable Gantt grid with zero page overflow.)
- Reverse MRR Target Funnel Calculator (Two-column desktop split (`lg:grid-cols-12 gap-5`): Left controls take 5 columns inside a Graphite-accented panel; right funnel visual + cadence cards + ARPU matrix take 7 columns. Stacks cleanly on mobile with full-width sliders (44px touch targets) and fluid viewBox SVG funnel.)
- Customer Acquisition Playbook Checklist (Carbon Panel container with a 4-column channel progress summary strip on desktop (`grid-cols-2 lg:grid-cols-4 gap-3`), filter/search toolbar, and a crisp 2-column checklist grid (`grid-cols-1 md:grid-cols-2 gap-3`) where checked items transition cleanly to a muted completed state with strikethrough and Volt-Lime check icon.)
- Weekly Revenue & Traction Log (12-column desktop split (`lg:grid-cols-12 gap-5`): 7 columns for the fluid responsive SVG chart + active week inspector callout; 5 columns for the compact 'Log / Update Week' form, followed by the full-width clean tabular weekly ledger table (horizontally scrollable container on 390px mobile with sticky Week column).)

## Do's and Don'ts
- Don't: NEVER hardcode calendar years or calendar dates anywhere (no 2025, 2026, 2027, 2028, Jan 1, Dec 31, or calendar month names like January/December). Always use evergreen 'Week 1–12', 'W01–W12', 'Day 1–90', and '90-Day Sprint'.
- Don't: NEVER mention real commercial brands, platforms, payment processors, or trademarks (no Stripe, Product Hunt, X/Twitter, Reddit, Notion, Linear, Figma, Gumroad, GitHub, Vercel, Indie Hackers, etc.) in UI copy, sample tasks, or code.
- Don't: NEVER make network calls, include backend APIs, load remote CDN scripts/fonts/stylesheets, or emit source maps in dist/.
- Don't: NEVER mention VibeFather anywhere in the app UI, sample data, or exported Markdown except the optional [CREDIT] footer link.
- Don't: NEVER hide sections behind opacity: 0 or clip-path scroll traps; every module must render immediately visible on load with rich pre-populated data.
- Don't: NEVER allow horizontal page overflow on 390x844 mobile or 1440x900 desktop; keep tables and wide timelines inside contained overflow-x-auto wrappers or responsive card layouts.
- Don't: NEVER scatter sample copy across components; keep all variable defaults, initial milestones, funnel presets, acquisition tasks, and initial revenue entries centralized in src/content.ts.

## Motion
- Tactile micro-interactions (150ms–220ms cubic-bezier(0.22, 1, 0.36, 1)) on milestone status cycling, checkbox completions, preset toggles, and slider updates.
- Smooth SVG stroke-dashoffset transitions (450ms ease-out) on the Hero Dual-Ring Readiness Gauge and SVG cumulative MRR trajectory curve whenever data mutates.
- Subtle pulsing vertical beacon glow along the active current-week column line inside the 12-week Gantt timeline.
- All content visible immediately on mount with zero scroll-hidden opacity traps; honor prefers-reduced-motion: reduce by disabling transitions and beacon pulses.

## Imagery
100% precision code-drawn vector visuals and icons: custom geometric [BRAND] SVG mark, dual-ring SVG Launch Readiness Gauge, 4-stage tapered SVG Reverse MRR Funnel diagram, responsive dual-series SVG Revenue & Customer Trajectory Chart, subtle dot-matrix telemetry surface textures, and crisp Lucide icons. Zero external raster photos or stock images.

## Tone
Architectural, crisp, pragmatic, telemetry-driven, and founder-focused — zero motivational cliches, zero fluff, every metric actionable.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-side-hustle-launch-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
