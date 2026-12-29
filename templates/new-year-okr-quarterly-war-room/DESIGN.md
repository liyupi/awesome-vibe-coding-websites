---
name: "New Year OKR Quarterly War Room"
rounded: "full"
colors:
  obsidian_slate_base: "#090C12"
  graphite_command_panel: "#10151F"
  instrument_well: "#161D2B"
  precision_hairline: "#232E42"
  champagne_gold_accent: "#E6B85C"
  precision_cyan_signal: "#38BDF8"
  emerald_on_track: "#10B981"
  amber_watch: "#F59E0B"
  coral_at_risk: "#F43F5E"
  frost_ink: "#F3F6FC"
  cool_slate_ink: "#98A6BE"
typography:
  display_objective_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  workspace_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_numerals_cycle_weeks_scores: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Dense yet calm 4px/8px grid. Desktop uses a 248px fixed left Strategy Rail, flexible central War Room workspace (max-w-none fluid up to 1600px container with 24px padding and 16px card gaps), and a 340px collapsible right Weekly Check-In column on wide screens (>= 1280px) that shifts cleanly to an in-page tab on narrower screens. Mobile (< 768px) uses 16px horizontal padding, single-column stacked cards, and a 64px fixed bottom navigation bar with safe-area bottom spacing."
radius: "Precision architectural radii: 12px for primary telemetry and objective cards, 8px for nested key result wells and input fields, 6px for compact action buttons and quarter tabs, and 9999px for status pills and confidence indicators."
---

# New Year OKR Quarterly War Room — Design System

## Overview
A flagship dark-mode quarterly OKR Strategic War Room web application for [BRAND] ([WORKSPACE] — [CYCLE_EDITION]). Opens directly into a live, preloaded personal and team Q1-Q4 strategic command workspace with an interactive Objective-to-Key-Result hierarchy tree, inline progress sliders with real-time rollup math, 0-10 confidence traffic-light LED gauges, SVG radial health rings, quarterly cadence bar charts, Q1/Q2/Q3/Q4 and Personal/Team filters, a Weekly Check-In reflection log keyed to evergreen Cycle Weeks, a full Add/Edit Objective and Key Result modal, localStorage persistence, synthesized Web Audio tactile feedback with a mute toggle, and genuine one-click Markdown and JSON file exports.

- Audience: Startup founders, engineering and product leads, small operating teams, and ambitious solo builders managing personal and company quarterly OKRs from New Year kickoff through Q4 review.
- Tone: Calm, executive, crisp, high-precision analytical clarity — zero fluff, zero motivational cliches, zero hardcoded calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Slate Base** `#090C12` — Primary viewport canvas with subtle radial midnight atmosphere
- **Graphite Command Panel** `#10151F` — Left navigation rail, telemetry cards, objective cards, and reflection rail
- **Instrument Well** `#161D2B` — Nested key result rows, range tracks, modal inputs, and recessed pill wells
- **Precision Hairline** `#232E42` — 1px architectural card borders, tree connectors, and hover highlights (#33435E)
- **Champagne Gold Accent** `#E6B85C` — Primary CTA buttons, North Star compass mark, active quarter indicator, and P0 badges
- **Precision Cyan Signal** `#38BDF8` — Secondary progress gradient, Personal-scope badge, and interactive focus outlines
- **Emerald On-Track** `#10B981` — High confidence traffic-light state (scores 8-10) and positive check-in deltas
- **Amber Watch** `#F59E0B` — Mid confidence traffic-light state (scores 5-7) and steady watch indicators
- **Coral At-Risk** `#F43F5E` — Low confidence traffic-light state (scores 0-4) and blocker callouts
- **Frost Ink** `#F3F6FC` — Primary headings, objective titles, and large tabular KPI numerals
- **Cool Slate Ink** `#98A6BE` — Secondary descriptions, metadata labels, and reflection copy (WCAG AA on #10151F)

## Typography
- **Display & Objective Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Workspace UI & Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Numerals, Cycle Weeks & Scores** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Dense yet calm 4px/8px grid. Desktop uses a 248px fixed left Strategy Rail, flexible central War Room workspace (max-w-none fluid up to 1600px container with 24px padding and 16px card gaps), and a 340px collapsible right Weekly Check-In column on wide screens (>= 1280px) that shifts cleanly to an in-page tab on narrower screens. Mobile (< 768px) uses 16px horizontal padding, single-column stacked cards, and a 64px fixed bottom navigation bar with safe-area bottom spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn precision vector visuals: custom geometric North Star compass SVG emblem in the sidebar, dual-arc SVG radial progress gauges with subtle glow filters, interactive SVG/CSS quarterly cadence bar chart, 10-segment micro-LED traffic-light confidence meters, and crisp Lucide icons. No stock photography, no raster bitmaps, and zero external image dependencies.

## Shapes
- Border radius: Precision architectural radii: 12px for primary telemetry and objective cards, 8px for nested key result wells and input fields, 6px for compact action buttons and quarter tabs, and 9999px for status pills and confidence indicators. (token: `full`)

## Components
- Strategy Navigation Rail & Command Header (Fixed 248px left rail (#10151F with 1px #232E42 right border) and sticky 64px top command bar with subtle translucent backdrop (#090C12/90 backdrop-blur-md) on desktop; zero horizontal overflow on 390px mobile.)
- Executive Telemetry & Cycle Health Band (4-column responsive CSS grid (4 cols on >= 1280px, 2x2 on tablet, 1-column compact cards on 390px mobile) with 16px gaps, #10151F cards, subtle top-edge champagne/cyan hairline sheen, and JetBrains Mono tabular-nums.)
- Interactive Objective-to-Key-Result Hierarchy Tree (Full-width stacked hierarchy cards in the central column with 24px left tree indentation and 1px #232E42 vertical/horizontal branch lines connecting parent Objectives to child Key Results. On 390px mobile, KR slider and confidence traffic-light gauge stack cleanly onto two generous touch-friendly rows with zero overflow.)
- Weekly Check-In Reflection Log & Composer (340px dedicated right-hand sticky panel on wide desktop (>= 1280px), switching cleanly into a top workspace tab ('OKR Tree' | 'Weekly Check-Ins') on tablet (768px-1279px) and bottom tab on 390px mobile.)
- Add/Edit Objective & Key Result Modal + Export Preview Drawer (Centered 560px max-width dark surface modal (#10151F with 1px #33435E border and deep shadow) over a dimmed backdrop; full-width bottom sheet behavior on 390px mobile.)

## Do's and Don'ts
- Don't: NEVER include any hardcoded calendar years or calendar dates anywhere in UI labels, headers, sample data, check-ins, exports, or code (never write 2025, 2026, 2027, 2028, Jan 1, Dec 31, or calendar month/day stamps — strictly use evergreen Q1-Q4, Cycle Week 01-12, and [CYCLE_EDITION]).
- Don't: NEVER reference any real commercial OKR, productivity, or SaaS brand names, trademarks, or logos; keep every workspace, owner, and objective 100% original and fictional.
- Don't: NEVER ship an empty initial state, disabled mock buttons, or fake export actions — every slider, confidence gauge, filter, modal form, localStorage mutation, Markdown download, and JSON backup/restore must genuinely work client-side.
- Don't: NEVER load fonts, scripts, icons, or audio from external CDNs (no fonts.googleapis.com, no unpkg, no external .mp3/.wav files); synthesize all tactile audio purely via Web Audio API with a visible mute toggle and lazy gesture unlock.
- Don't: NEVER include backend code, API calls, source maps in production dist/, or broken relative paths (Vite base must be './' and build.sourcemap must be false).
- Don't: NEVER hide elements with clip-path or opacity: 0 waiting on scroll observers, and never allow horizontal scroll overflow at 1440x900 desktop or 390x844 mobile.
- Don't: NEVER mention VibeFather anywhere inside the application UI or sample data except the optional subtle [CREDIT] footer link.

## Motion
- All content renders visible immediately on mount with zero hidden clip-path or opacity-0 scroll-locked sections.
- Smooth 180ms cubic-bezier(0.22, 1, 0.36, 1) accordion expansion on Objective-to-Key-Result hierarchy containers and crisp chevron rotation.
- Real-time 260ms stroke-dashoffset interpolation on the SVG Cycle Health radial ring and per-objective mini rings whenever a user drags a KR slider.
- Tactile 110ms scale(0.98) press detent on primary buttons, quarter tabs, and 0-10 confidence traffic-light step buttons, paired with optional Web Audio mechanical click feedback.
- Respect prefers-reduced-motion: reduce by disabling animated transitions and collapsing ring/accordion motion to instant state updates.

## Imagery
100% code-drawn precision vector visuals: custom geometric North Star compass SVG emblem in the sidebar, dual-arc SVG radial progress gauges with subtle glow filters, interactive SVG/CSS quarterly cadence bar chart, 10-segment micro-LED traffic-light confidence meters, and crisp Lucide icons. No stock photography, no raster bitmaps, and zero external image dependencies.

## Tone
Calm, executive, crisp, high-precision analytical clarity — zero fluff, zero motivational cliches, zero hardcoded calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-okr-quarterly-war-room · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
