---
name: "Global Payroll Contractor EOR SaaS"
rounded: "full"
colors:
  warm_alabaster_canvas: "#F8F6F1"
  pure_porcelain_surface: "#FFFFFF"
  luminous_cobalt: "#1E40AF"
  settlement_teal: "#0D9488"
  warm_amber_ochre: "#D97706"
  deep_midnight_ink: "#101828"
  warm_graphite_ink: "#475467"
  soft_sand_hairline: "#E4E0D8"
typography:
  warm_humanist_editorial_serif_for_hero_headline_section_titles_and_executive_pull_quotes: { family: "Fraunces", weights: [500, 600, 700] }
  crisp_modern_sans_serif_for_navigation_controls_feature_prose_and_faq: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_salaries_fx_rates_statutory_tax_percentages_and_settlement_timing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1320px container with 24px desktop / 16px mobile outer padding, crisp 1px #E4E0D8 borders, subtle luminous radial mesh behind the hero simulator, generous 92px desktop / 56px mobile vertical section spacing, and strictly 0px horizontal overflow at 1440px and 390px."
radius: "Warm humanist softness: 16px on primary showcase cards and the payout simulator shell, 12px on inner metric tiles, 10px on buttons and inputs, 999px on rail badges and country chips."
---

# Global Payroll Contractor EOR SaaS — Design System

## Overview
A warm humanist B2B fintech SaaS landing page for [BRAND], a global contractor payout, unified payroll, and Employer-of-Record platform operating across [COUNTRY_COUNT] countries. Includes an interactive above-the-fold multi-currency batch payout simulator, an 8-country statutory tax and employment cost calculator, a localized compliance readiness checklist, and a transparent per-seat headcount pricing estimator.

- Audience: VP of Finance, Controllers, Heads of People Operations, and remote-first startup founders hiring full-time employees and contractors internationally.
- Tone: Warm, trustworthy, executive, and numerically transparent — confident modern fintech without cold corporate jargon or crypto clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Canvas** `#F8F6F1` — Primary warm humanist page background
- **Pure Porcelain Surface** `#FFFFFF` — Elevated calculator cards, payout simulator ledger, pricing cards, and modal panels
- **Luminous Cobalt** `#1E40AF` — Primary fintech brand accent for CTA buttons, active tabs, gross salary bars, and trust highlights
- **Settlement Teal** `#0D9488` — Secondary luminous accent for settled rail badges, compliance verification rings, and statutory social bars
- **Warm Amber Ochre** `#D97706` — Warm humanist third accent for FX savings callouts, benefit accruals, and luminous hero mesh highlight
- **Deep Midnight Ink** `#101828` — Primary display headings, bold currency figures, and high-contrast labels (WCAG AAA)
- **Warm Graphite Ink** `#475467` — Body copy, helper notes, and table descriptions (WCAG AA compliant)
- **Soft Sand Hairline** `#E4E0D8` — 1px warm structural card borders, table row dividers, and control outlines

## Typography
- **Warm humanist editorial serif for hero headline, section titles, and executive pull quotes** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Crisp modern sans-serif for navigation, controls, feature prose, and FAQ** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular monospace for salaries, FX rates, statutory tax percentages, and settlement timing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1320px container with 24px desktop / 16px mobile outer padding, crisp 1px #E4E0D8 borders, subtle luminous radial mesh behind the hero simulator, generous 92px desktop / 56px mobile vertical section spacing, and strictly 0px horizontal overflow at 1440px and 390px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn responsive inline SVG financial breakdown charts, compliance readiness rings, world payment-corridor schematic, geometric [BRAND] emblem, and Lucide icons. Zero external images or CDN requests.

## Shapes
- Border radius: Warm humanist softness: 16px on primary showcase cards and the payout simulator shell, 12px on inner metric tiles, 10px on buttons and inputs, 999px on rail badges and country chips. (token: `full`)

## Components
- Warm Humanist Sticky Navigation (Sticky 68px header on #F8F6F1/95 with backdrop-blur and 1px bottom hairline (#E4E0D8).)
- Hero & Live Multi-Currency Batch Payout Simulator (12-column asymmetric split (5 cols editorial pitch + 7 cols interactive fintech simulator) on desktop; clean vertical stack on mobile with responsive ledger cards so zero horizontal overflow occurs at 390px.)
- Interactive Country Employment Cost & Statutory Tax Calculator (12-column split (5 cols inputs + 7 cols live SVG chart & itemized statutory table) inside one bordered porcelain card; stacks vertically on mobile with tabular-nums alignment.)
- Country Compliance Checklist & Global Rail Corridor Map (12-column split (7 cols interactive compliance checklist + 5 cols corridor card) on warm porcelain cards.)
- Unified Global Operations Workflow Showcase (Segmented tab bar above a 2-column porcelain feature stage (narrative bullets on left, interactive mini-workspace preview on right).)
- Transparent Per-Seat Pricing & Headcount Estimator (Interactive estimator rail above a 3-column pricing grid (1-column on mobile) and 4-column compliance strip.)

## Do's and Don'ts
- Don't: No backend, API endpoints, live FX API calls, or real form submissions — all payouts, statutory calculations, downloads, and demo confirmations run strictly client-side.
- Don't: No external CDN links, Google Fonts <link> tags, external bank logos, or stock photographs — zero external HTTP requests at runtime.
- Don't: No real payroll, EOR, or fintech competitor brand names, trademarks, or slogans anywhere; use only [BRAND] and invented fictional companies and employee names.
- Don't: No calendar years, copyright years, or calendar dates anywhere on the frontend UI (use pay cycle numbers like 'Pay Cycle #14' and 'Monthly Run' instead).
- Don't: No source maps in production build (build.sourcemap: false), keep Vite base: './', and keep dist/ well under 20 MB.
- Don't: Never hide page sections with clip-path or opacity: 0 waiting for IntersectionObserver; every section must remain visible by default.
- Don't: Guarantee 0px horizontal overflow at both 1440px desktop and 390px mobile viewports across all tables, ledgers, and sliders.
- Don't: Never mention VibeFather anywhere in site copy except the optional [CREDIT] footer link, and never name any competitor.

## Motion
- Staged multi-row local-rail settlement animation inside the Hero Batch Payout Simulator (rows progress sequentially from Queued -> FX Locked -> Settled in ~320ms steps with emerald check transitions)
- Smooth animated SVG stacked cost bar and donut-ring arc transitions (280ms ease-out) whenever country, salary slider, or employment mode changes
- Crisp tab transition across the 3-step Workforce Operations panel and accordion disclosures (200ms)
- Subtle luminous soft radial mesh tint behind the hero fintech simulator (pure CSS radial gradients, zero layout shift)
- Respect prefers-reduced-motion: complete staged payout simulation immediately and disable animated transitions

## Imagery
100% pure code-drawn responsive inline SVG financial breakdown charts, compliance readiness rings, world payment-corridor schematic, geometric [BRAND] emblem, and Lucide icons. Zero external images or CDN requests.

## Tone
Warm, trustworthy, executive, and numerically transparent — confident modern fintech without cold corporate jargon or crypto clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/global-payroll-contractor-eor-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
