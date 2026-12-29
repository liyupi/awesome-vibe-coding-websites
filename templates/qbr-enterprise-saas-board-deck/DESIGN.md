---
name: "QBR Enterprise SaaS Board Deck"
rounded: "none"
colors:
  boardroom_obsidian: "#090C12"
  elevated_slate_surface: "#111622"
  architectural_porcelain: "#F7F8FA"
  pure_paper_card: "#FFFFFF"
  swiss_hairline_ink: "#0B0F19"
  precision_cobalt: "#3B82F6"
  signal_cyan: "#06B6D4"
  growth_emerald: "#10B981"
  governance_amber: "#F59E0B"
typography:
  slide_headlines_big_kpis: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body_copy_executive_bullets: { family: "Inter", weights: [400, 500, 600] }
  tabular_metrics_sliders_slide_index: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop (1440×900) centers a crisp 16:9 stage canvas filling viewport height/width with clean 48px internal slide padding and 12-column Swiss grid with 20px gutters; mobile (390×844) adapts each slide cleanly into a responsive padded vertical card with zero horizontal overflow and touch-friendly bottom navigation bar."
radius: "Sharp architectural geometry: 2px–4px on data bars and table cells, 8px on KPI cards and interactive filter containers, 999px only on compact status pills and slider thumbs."
---

# QBR Enterprise SaaS Board Deck — Design System

## Overview
A 12-slide 16:9 interactive enterprise SaaS Quarterly Business Review and board presentation deck for [BRAND], alternating boardroom obsidian dark slides and crisp Swiss architectural white slides, complete with keyboard/swipe navigation, slide overview grid, speaker notes + live timer, interactive NRR cohort heatmap, live ARR scenario sliders, regional pipeline waterfall, customer health scatter matrix, and clean one-slide-per-page print-to-PDF.

- Audience: B2B SaaS founders, CFOs, VP of Finance, Revenue Operations, and Customer Success executives presenting quarterly performance to boards and enterprise stakeholders.
- Tone: Authoritative, disciplined, data-first Swiss boardroom minimalism with precision dark SaaS polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Boardroom Obsidian** `#090C12` — Primary background for odd-numbered dark executive and interactive modeling slides
- **Elevated Slate Surface** `#111622` — Card panels, chart wells, and interactive control rails on dark obsidian slides
- **Architectural Porcelain** `#F7F8FA` — Primary canvas for even-numbered light Swiss editorial and financial breakdown slides
- **Pure Paper Card** `#FFFFFF` — Crisp bordered KPI tiles and table containers on light Swiss slides
- **Swiss Hairline Ink** `#0B0F19` — Primary high-contrast typography and structural rules on light slides
- **Precision Cobalt** `#3B82F6` — Primary data accent for ARR curves, active segment tabs, sliders, and progress bar
- **Signal Cyan** `#06B6D4` — Secondary telemetry accent for expansion bars, architecture nodes, and cohort highlights
- **Growth Emerald** `#10B981` — Positive variance indicators, net expansion deltas, and healthy account status badges
- **Governance Amber** `#F59E0B` — Watchlist customer markers, contraction deltas, and risk severity badges

## Typography
- **Slide Headlines & Big KPIs** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Body Copy & Executive Bullets** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular Metrics, Sliders & Slide Index** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop (1440×900) centers a crisp 16:9 stage canvas filling viewport height/width with clean 48px internal slide padding and 12-column Swiss grid with 20px gutters; mobile (390×844) adapts each slide cleanly into a responsive padded vertical card with zero horizontal overflow and touch-friendly bottom navigation bar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp bespoke SVG data visualizations (ARR stacked area/bar ramp, interactive regional waterfall bridge, NRR cohort heatmap grid, 2×2 customer health scatter plot, GTM funnel chart, clickable 4-layer platform architecture diagram, live scenario projection curve, and capital allocation breakdown) plus geometric [BRAND] vector emblem and Lucide UI icons. Zero stock photography or external media.

## Shapes
- Border radius: Sharp architectural geometry: 2px–4px on data bars and table cells, 8px on KPI cards and interactive filter containers, 999px only on compact status pills and slider thumbs. (token: `none`)

## Components
- Boardroom Deck Shell, Presenter Chrome & Modals (Fixed 100vw × 100dvh presentation container on desktop centering a responsive 16:9 slide frame (`max-w-[1360px] aspect-[16/9]`), gracefully switching on mobile (`< 768px`) to a clean scrollable slide panel above a pinned 56px bottom navigation bar with >= 44px touch targets. Dedicated `@media print` renders all 12 slides stacked cleanly with chrome hidden.)
- Slide 01: Executive Cover & Headline Anchors (Dark) (12-column asymmetric Swiss grid: left 7 columns typography & metadata, right 5 columns procedural SVG precision telemetry vector graphic, full-width 4-column hairline-divided KPI band along bottom.)
- Slide 02: Quarter 4 Executive Scorecard (Light) (Top header row + 4-column equal KPI tile row + 3-column crisp executive summary row separated by 1px Swiss rules.)
- Slide 03: Multi-Year ARR Ramp (Year 1–Year 3) (Dark) (8-column SVG chart container on left + 4-column metric callout rail on right, framed cleanly inside the 16:9 Swiss grid.)
- Slide 04: Interactive Regional Pipeline & ARR Waterfall (Light) (Top header with right-aligned region filter pills; 8-column SVG waterfall chart left + 4-column pipeline metrics card stack right.)
- Slide 05: Interactive NRR Cohort Retention Heatmap (Dark) (Header + tier selector tabs top; wide structured heatmap grid occupying 9 columns left + 3-column live Cohort Inspector & Retention Benchmark card right.)

## Do's and Don'ts
- Don't: STRICT ZERO CALENDAR YEARS OR DATES: Never display any 4-digit calendar year (such as 2023, 2024, 2025, 2026) or specific calendar month/day dates anywhere on the frontend UI, charts, tables, footnotes, or speaker notes. Strictly use relative period labels such as Quarter 1–Quarter 4, Year 1–Year 4, Q1–Q8, and Cohort 01–Cohort 06.
- Don't: Never use real SaaS, cloud, CRM, or payment brand names or logos (no Salesforce, Stripe, Snowflake, Datadog, AWS, Linear, etc.); keep all company names, customer accounts, and executive names 100% fictional.
- Don't: Never pack dense paragraphs or walls of text onto presentation slides; preserve restrained boardroom Swiss typography, generous breathing room, and scannable tabular numbers.
- Don't: Never break mobile usability: ensure 390×844 viewports display clean readable slides with zero horizontal overflow, usable interactive controls, and >= 44px bottom nav touch targets.
- Don't: No backend, no external APIs, no CDN scripts or fonts, no third-party charting CDNs, and no source maps in dist/.
- Don't: Always include complete keyboard navigation (ArrowLeft, ArrowRight, Space, Home, End, G, N, F, Escape), Overview Grid modal, Speaker Notes drawer with live timer, and a working @media print one-slide-per-page PDF stylesheet.
- Don't: Never mention VibeFather anywhere inside slide content except the discreet optional [CREDIT] link on Slide 12, and never mention any competitor names.

## Motion
- Crisp 240ms cubic-bezier(0.22, 1, 0.36, 1) directional horizontal slide cross-fade (18px subtle translate) when advancing or reversing slides; degrades instantly under prefers-reduced-motion.
- Smooth 320ms SVG path/bar transitions when switching Regional Waterfall tabs, NRR Cohort segments, Architecture layers, or dragging the Year 4 Scenario Lab sliders.
- Overview Grid modal (G) opens with a 180ms backdrop fade and staggered 12-tile reveal; Speaker Notes drawer (N) slides smoothly upward from the bottom edge without clipping the active slide.
- Hovering any data point on the ARR chart, Waterfall bars, NRR heatmap cells, or Customer Health scatter matrix triggers a crisp zero-lag crosshair highlight and contextual metric callout.

## Imagery
100% crisp bespoke SVG data visualizations (ARR stacked area/bar ramp, interactive regional waterfall bridge, NRR cohort heatmap grid, 2×2 customer health scatter plot, GTM funnel chart, clickable 4-layer platform architecture diagram, live scenario projection curve, and capital allocation breakdown) plus geometric [BRAND] vector emblem and Lucide UI icons. Zero stock photography or external media.

## Tone
Authoritative, disciplined, data-first Swiss boardroom minimalism with precision dark SaaS polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/qbr-enterprise-saas-board-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
