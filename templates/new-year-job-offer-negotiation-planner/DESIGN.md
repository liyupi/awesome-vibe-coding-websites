---
name: "New Year Job Offer Negotiation Planner"
rounded: "full"
colors:
  alpine_porcelain_canvas: "#F4F6FA"
  crisp_paper_surface: "#FFFFFF"
  swiss_graphite_ink: "#0D1522"
  alpine_cobalt: "#1E40AF"
  swiss_signal_red: "#DC2626"
  mint_ledger_emerald: "#047857"
  cerulean_bonus_sky: "#0284C7"
  equity_violet: "#6D28D9"
  stipend_amber: "#D97706"
typography:
  swiss_editorial_display_ui_sans: { family: "Instrument Sans", weights: [400, 500, 600, 700] }
  tabular_financial_ledger_mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Structured max-w-[1320px] Swiss grid container with 20px-28px desktop outer padding, 16px mobile gutter, disciplined 16px card gaps, 20px-24px internal card padding, and crisp 1px horizontal rules dividing input controls from computed readouts."
radius: "Precision Swiss geometry: 18px outer workspace card radius, 12px inner metric sub-panels and input wells, 8px compact action buttons, and 9999px status pills."
---

# New Year Job Offer Negotiation Planner — Design System

## Overview
A high-utility New Year career-jump Job Offer Total-Comp Comparator and Negotiation Calculator for [BRAND] ('[TAGLINE_SUB]'), built in a Swiss frosted-daylight calm workspace with Alpine Cobalt, Swiss Signal Red, and Mint Ledger Emerald precision accents. Pre-populated with three realistic fictional offers (Veloce Cloud, Helios AI, Northbridge FinTech), users compare up to 3 offers side by side across Base Salary, Target Bonus %, Annual Equity Grant with selectable Year 1-4 vesting schedules and a global Conservative 0.7x / Base 1.0x / Upside 1.5x equity valuation toggle, Sign-On Bonus, Effective Tax Rate %, Weekly Commute Hours, and Remote/Health Stipend. The live math engine computes 4-year total compensation, true after-tax net take-home pay, commute-adjusted effective hourly rate, and net dollar delta against a selectable baseline, visualized via an interactive SVG stacked bar chart, a Year 1-4 vesting cashflow ledger, a commute-hour lens, an interactive negotiation checklist with live copyable counter-offer script builder, localStorage persistence, offline CSV download, and a crisp @media print executive decision memo—all centralized in one src/content.ts file with zero calendar years.

- Audience: Software engineers, product designers, engineering managers, and senior operators comparing multiple New Year job offers and preparing data-backed compensation negotiations.
- Tone: Analytical, calm, transparent, Swiss-editorial, and empowering—like a private wealth worksheet built with architectural grid discipline.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alpine Porcelain Canvas** `#F4F6FA` — Primary frosted-daylight workspace canvas accented with a faint 24px Swiss architectural hairline dot grid.
- **Crisp Paper Surface** `#FFFFFF` — Clean elevated Swiss card and ledger surface framed by crisp 1px slate hairline borders (#D8E1EC).
- **Swiss Graphite Ink** `#0D1522` — Primary heading, numeric readout, and ledger text color ensuring WCAG AAA legibility.
- **Alpine Cobalt** `#1E40AF` — Primary analytical accent representing Base Salary in the SVG stacked bar chart, active toggles, and baseline offer highlight.
- **Swiss Signal Red** `#DC2626` — Sharp Swiss editorial accent for the New Year Edition index pill, primary Print/Export action emphasis, and negative net-delta or commute-drag warnings.
- **Mint Ledger Emerald** `#047857` — Positive net-dollar delta winner badge, highest effective hourly rate crown indicator, and negotiation readiness progress bar.
- **Cerulean Bonus Sky** `#0284C7` — Target Bonus segment color in the interactive SVG stacked bar chart and ledger key.
- **Equity Violet** `#6D28D9` — Valuation-adjusted Annual Equity Grant segment color in the SVG stacked bar chart and 0.7x/1.0x/1.5x multiplier badge.
- **Stipend Amber** `#D97706` — Sign-On Bonus and Remote/Health Stipend segment color in the stacked bar chart.

## Typography
- **Swiss Editorial Display & UI Sans** — Instrument Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Financial Ledger Mono** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Structured max-w-[1320px] Swiss grid container with 20px-28px desktop outer padding, 16px mobile gutter, disciplined 16px card gaps, 20px-24px internal card padding, and crisp 1px horizontal rules dividing input controls from computed readouts.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure Swiss vector craftsmanship with zero external photos or stock assets: a geometric CompLens optical aperture monogram SVG, an interactive multi-layer SVG stacked compensation bar chart with hover/focus tooltips, horizontal SVG commute-vs-nominal hourly rate comparison bars, and crisp 1.5px Lucide vector icons.

## Shapes
- Border radius: Precision Swiss geometry: 18px outer workspace card radius, 12px inner metric sub-panels and input wells, 8px compact action buttons, and 9999px status pills. (token: `full`)

## Components
- Sticky Frosted Swiss Command Header (Sticky top-0 z-40 frosted-glass top bar (rgba(255,255,255,0.86), backdrop-blur-xl, 1px bottom hairline border #D8E1EC). On 390px mobile, stacks cleanly into a compact top brand + export row and a full-width 3-button Equity Scenario pill bar below with zero horizontal overflow.)
- Executive Verdict Strip & Assumption Controls (4-column Swiss grid on desktop (grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4) with 1px borders and subtle top accent rules (Cobalt, Emerald, Violet, Graphite) visible immediately above the fold.)
- Side-by-Side 3-Offer Comparator Deck (3-column equal-width Swiss grid on desktop (grid-cols-1 lg:grid-cols-3 gap-4) with aligned input row heights so figures scan cleanly horizontally across columns, stacking cleanly to single-column cards on 390px mobile.)
- Interactive SVG Stacked Bar Chart & Year 1-4 Vesting Analytics (lg:col-span-7 + lg:col-span-5 balanced Swiss analytics grid (single column on 390px mobile) with generous padding and crisp horizontal table rules; SVG charts use responsive viewBox with zero clipping.)
- Negotiation Playbook Checklist & Live Counter-Offer Script Builder (lg:col-span-6 + lg:col-span-6 Swiss two-column split (stacked on 390px mobile) with crisp monospace script well and high-contrast copy feedback.)
- Print Executive Decision Memo & Compact Swiss Footer (Screen footer uses compact single-row flex alignment with 1px top hairline rule. Print view enforces 12mm margins, crisp monochrome tables with 1px borders, tabular numbers, and page-break-inside: avoid.)

## Do's and Don'ts
- Don't: Never write any hardcoded calendar year or specific calendar date anywhere in UI labels, vesting tables, CSV headers, counter-offer scripts, or code comments (no 2024, 2025, 2026, 2027, 2028, Jan 1, Dec 31); strictly use evergreen 'Year 1', 'Year 2', 'Year 3', 'Year 4', 'Year 1-4 Vesting', and 'New Year Edition'.
- Don't: Never reference real commercial companies, tech giants, or job boards (no Apple, Google, Meta, Stripe, Linear, Notion, Amazon, Netflix, Levels.fyi, or LinkedIn); use only fictional employers (Veloce Cloud, Helios AI, Northbridge FinTech) from src/content.ts.
- Don't: Never open with blank zeroed-out forms; always load pre-populated with three realistic fictional offers and persist edits to localStorage with a clean Reset Demo option.
- Don't: Never depend on any backend API, external font CDN, third-party analytics, or proprietary charting package; build all SVG charts natively in React/TypeScript and configure Vite with base: './' and sourcemap: false.
- Don't: Never hide visible sections behind opacity: 0 or clip-path reveal traps; render every metric card, offer column, and SVG chart visible immediately on first paint and ensure zero horizontal overflow at 1440x900 and 390x844.
- Don't: Never mention VibeFather inside the calculator copy or default variables except the optional [CREDIT] footer link.

## Motion
- All dashboard cards, charts, and inputs render immediately visible on first paint (opacity: 1, zero clip-path hiding traps).
- Smooth 300ms cubic-bezier(0.22, 1, 0.36, 1) SVG bar height and stacked segment transitions whenever the user toggles Conservative 0.7x, Base 1.0x, or Upside 1.5x equity valuation or adjusts any offer input.
- Crisp 180ms pill highlight transitions on view switchers, baseline selectors, and checklist toggles, plus tactile active:scale-[0.98] button press feedback.
- Respect prefers-reduced-motion across all SVG transitions and micro-interactions.

## Imagery
Pure Swiss vector craftsmanship with zero external photos or stock assets: a geometric CompLens optical aperture monogram SVG, an interactive multi-layer SVG stacked compensation bar chart with hover/focus tooltips, horizontal SVG commute-vs-nominal hourly rate comparison bars, and crisp 1.5px Lucide vector icons.

## Tone
Analytical, calm, transparent, Swiss-editorial, and empowering—like a private wealth worksheet built with architectural grid discipline.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-job-offer-negotiation-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
