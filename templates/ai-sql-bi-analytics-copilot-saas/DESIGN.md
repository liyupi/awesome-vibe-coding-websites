---
name: "AI SQL BI Analytics Copilot SaaS"
rounded: "full"
colors:
  calm_obsidian: "#090C11"
  slate_surface: "#10151E"
  raised_panel: "#161D2A"
  hairline_slate: "#232D3F"
  porcelain_ink: "#EDF2F8"
  mist_slate: "#8E9BB0"
  luminous_mint: "#10E3A0"
  electric_periwinkle: "#6382FF"
  signal_amber: "#F59E0B"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  sql_editor_schema_tabular_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1340px with 24px desktop / 16px mobile horizontal padding. Sticky 64px dark frosted navbar above a tight high-impact hero header and full desktop workbench visible immediately above the fold; subsequent bands spaced at 92px desktop / 60px mobile with subtle 1px #232D3F dividers."
radius: "Precision desktop SaaS geometry: 16px on the flagship hero workbench window and pricing cards, 12px on inner split panes and connector cards, 8px on SQL toolbar buttons, prompt chips, and inputs, and 9999px pills solely for compact status indicators and filter tabs."
---

# AI SQL BI Analytics Copilot SaaS — Design System

## Overview
Build a high-conversion precision dark commercial SaaS landing page for [BRAND], an AI natural-language SQL and live executive BI dashboard copilot powered by [SEMANTIC_ENGINE] and zero-copy [PRIMARY_WAREHOUSE] connectivity. The centerpiece above the fold is a live interactive AI SQL and BI workbench where visitors choose sample executive questions or enter custom queries, watch syntax-highlighted SQL generate instantly with dialect switching and schema lineage, inspect live switchable SVG charts, sortable tables with local CSV download, and executive briefs, then explore governed semantic definitions, a fictional cloud warehouse connector grid, and interactive team pricing.

- Audience: Data teams, analytics engineers, SaaS founders, finance leads, and product managers evaluating an AI SQL and self-serve BI platform.
- Tone: Calm, razor-sharp, trustworthy, and engineering-led—like a modern dark IDE fused with an executive boardroom analytics suite.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Calm Obsidian** `#090C11` — Primary serene dark SaaS page canvas and hero backdrop
- **Slate Surface** `#10151E` — Interactive SQL workbench shell, semantic inspector, connector cards, and pricing panels
- **Raised Panel** `#161D2A` — Nested SQL code editor well, active visualization tabs, and KPI summary tiles
- **Hairline Slate** `#232D3F` — Crisp 1px precision window borders, data grid hairlines, and subtle dividers
- **Porcelain Ink** `#EDF2F8` — High-contrast display typography, primary KPI numerals, and active table values
- **Mist Slate** `#8E9BB0` — Calm secondary descriptions, SQL comments, axis labels, and metadata
- **Luminous Mint** `#10E3A0` — Signature hero accent for primary CTAs, verified query badges, execution speed telemetry, and positive growth series
- **Electric Periwinkle** `#6382FF` — Secondary analytical hero accent for SQL keywords, comparison chart traces, schema lineage edges, and Growth tier highlight
- **Signal Amber** `#F59E0B` — Subtle semantic accent for SQL numeric/string tokens, anomaly flags, and latency badges

## Typography
- **Display & Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **SQL Editor, Schema & Tabular Numbers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1340px with 24px desktop / 16px mobile horizontal padding. Sticky 64px dark frosted navbar above a tight high-impact hero header and full desktop workbench visible immediately above the fold; subsequent bands spaced at 92px desktop / 60px mobile with subtle 1px #232D3F dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn SaaS UI visuals: the flagship multi-pane AI SQL & live BI workbench with syntax-highlighted SQL, interactive custom SVG area/bar/cohort-heatmap charts, interactive SVG schema lineage diagram, custom geometric SVG emblems for 8 fictional warehouse connectors, and clean semantic YAML/guardrail inspector cards. Zero external images.

## Shapes
- Border radius: Precision desktop SaaS geometry: 16px on the flagship hero workbench window and pricing cards, 12px on inner split panes and connector cards, 8px on SQL toolbar buttons, prompt chips, and inputs, and 9999px pills solely for compact status indicators and filter tabs. (token: `full`)

## Components
- Sticky Precision Workspace Navbar (Sticky 64px translucent dark header (rgba(9,12,17,0.88) + backdrop-blur-md) bordered by a 1px #232D3F bottom rule.)
- Hero Header & Interactive AI SQL + Executive BI Workbench (Centered hero header above a full-width 1340px precision dark application window split 44/56 horizontally on lg/xl desktop and cleanly stacked vertically on mobile (overflow-x-auto safely contained inside the SQL code block and table wrapper only, 0px page overflow).)
- Governed Semantic Metric Layer Inspector (12-column split grid (5 cols metric selector + 7 cols declarative definition & guardrails panel) inside calm Slate Surface cards.)
- Zero-Copy Warehouse Connector Ecosystem & Trust Architecture (Filterable 4-column connector card grid above a 4-column security strip framed in crisp 1px #232D3F borders.)
- Interactive Team Pricing, Seat Estimator & SaaS FAQ (Centered billing/seat control bar above a 3-column pricing grid (1-column mobile), followed by a centered 2-column or max-w-4xl expandable FAQ accordion.)
- Closing Conversion Band & Grounded Workspace Footer (Full-width closing CTA card above a 1px #232D3F hairline rule and a 4-column desktop / 1-column mobile footer.)

## Do's and Don'ts
- Don't: No backend code, live SQL connections, API calls, external network requests, remote fonts, or CDN scripts; every query scenario, CSV export, and sandbox signup runs purely locally in the browser.
- Don't: Never mention real data warehouse, BI, cloud, or SaaS brand names (no Snowflake, Databricks, BigQuery, Redshift, Looker, Tableau, Power BI, Metabase, Stripe, Salesforce, HubSpot, Slack, Linear, AWS, etc.); use only the invented fictional connector names.
- Don't: Never display calendar dates, copyright years, or specific years (such as 2024, 2025, 2026) anywhere in SQL queries, chart axes, table rows, briefs, or the footer; use relative intervals like W1–W12, M1–M6, Last 12 Weeks, and Cohort 1–6.
- Don't: Do not emit production source maps (build.sourcemap: false); configure Vite base: './' and keep dist/ under 20 MB.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile; contain wide SQL blocks and data tables inside scrollable inner containers so the document width stays 0px overflow.
- Don't: Never hide sections with opacity: 0 or clip-path gated on IntersectionObserver; all content must be visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather or any competitor anywhere in the built site except the optional [CREDIT] footer link.
- Don't: Centralize all editable copy, query scenarios, SQL dialects, semantic metrics, connectors, pricing, and FAQs in src/content.ts and list all open-source dependencies in ASSETS.md.

## Motion
- Rapid 280ms–360ms staged SQL compilation highlight sweep and execution latency counter pop whenever a visitor selects a new business question or runs a custom prompt.
- Smooth SVG chart curve/bar height transitions and responsive hover crosshair tooltips when switching analytical scenarios or toggling chart series.
- Crisp 160ms tab indicator transitions across SQL / Schema Lineage / Explain Plan and Chart / Table / Executive Brief panes, with instant Copy SQL and Pin to Board confirmations.
- Strict prefers-reduced-motion compliance replacing staggered token reveals and animated SVG edges with instant crisp state updates.

## Imagery
100% crisp code-drawn SaaS UI visuals: the flagship multi-pane AI SQL & live BI workbench with syntax-highlighted SQL, interactive custom SVG area/bar/cohort-heatmap charts, interactive SVG schema lineage diagram, custom geometric SVG emblems for 8 fictional warehouse connectors, and clean semantic YAML/guardrail inspector cards. Zero external images.

## Tone
Calm, razor-sharp, trustworthy, and engineering-led—like a modern dark IDE fused with an executive boardroom analytics suite.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-sql-bi-analytics-copilot-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
