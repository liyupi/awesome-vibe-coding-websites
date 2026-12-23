---
name: "Animated Data Charts Motion Kit"
rounded: "lg"
colors:
  editorial_cream: "#F6F1E7"
  broadcast_ink: "#0B1018"
  charcoal_type: "#18181B"
  signal_teal: "#0D9488"
  editorial_coral: "#E1523D"
  ochre_gold: "#D97706"
typography:
  display: { family: "Instrument Serif", weights: [400] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Balanced 3-pane motion studio with 24px chart margin safe zones."
radius: "14px monitor frame, 8px inspector fields and data rows."
---

# Animated Data Charts Motion Kit — Design System

## Overview
Build a crisp, publication-grade **12-Block Deterministic Animated Data Visualization Studio** for '[STUDIO_NAME]' titled '[CHART_HEADLINE]' (hero callout '[HERO_STAT]'). Features a 3-pane motion workstation with **12 deterministic 60fps animated chart blocks** rendered cleanly on high-DPI HTML5 Canvas: (1) **Animated Bar Race** (smooth rank swapping & value counters); (2) **Multi-Series Line Draw-In** with animated tip badges; (3) **Stacked Area Growth Curve**; (4) **Radial Concentric Progress Rings**; (5) **Editorial Donut Breakdown** with leader callouts; (6) **Big Hero KPI Milestone Counter** (`[HERO_STAT]` with odometer roll + sparkline); (7) **Before / After Waterfall Delta Chart**; (8) **Scatter Bubble Correlation Reveal**; (9) **Animated Slope Comparison Graph**; (10) **100-Dot Waffle Percentage Grid**; (11) **Horizontal Diverging Benchmark Bars**; (12) **Timeline Milestone Node Sequence**. Includes live inline Data Editor (edit labels & numeric values and watch the animated chart update instantaneously), Theme Switcher (`Editorial Warm Paper` / `Obsidian Broadcast` / `Transparent Alpha`), `16:9 / 9:16` toggle, scrubbable 0–4s playhead, **Export 60fps WebM & 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy tabs.

- Audience: Data journalists, YouTube science/finance explainers, founders making pitch videos, and Remotion/HyperFrames creators.
- Tone: Financial Times & Economist editorial clarity meets precision motion engineering.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Editorial Cream** `#F6F1E7` — Warm publication paper stage theme
- **Broadcast Ink** `#0B1018` — Dark workstation frame and dark stage mode
- **Charcoal Type** `#18181B` — Crisp chart titles and axis ticks on light paper
- **Signal Teal** `#0D9488` — Primary data series fill
- **Editorial Coral** `#E1523D` — Highlight benchmark comparison series
- **Ochre Gold** `#D97706` — Tertiary series accent

## Typography
- **Display** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced 3-pane motion studio with 24px chart margin safe zones.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp Canvas data graphics, tabular numerals, and editorial hairlines; zero external images.

## Shapes
- Border radius: 14px monitor frame, 8px inspector fields and data rows. (token: `lg`)

## Components
- 12-Chart Block Selector (260px left sidebar)
- Live Canvas Monitor & Timeline (Fluid center monitor)
- Editable Data Table, Export & Code Tabs (310px right inspector)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Never write overlapping axis text or unformatted floating decimals; format every tick cleanly with tabular numerals.

## Motion
- Pure deterministic eased growth curves, staggered bar launches, and smooth interpolated numeric counters

## Imagery
Pure crisp Canvas data graphics, tabular numerals, and editorial hairlines; zero external images.

## Tone
Financial Times & Economist editorial clarity meets precision motion engineering.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-data-charts-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
