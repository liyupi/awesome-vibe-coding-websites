---
name: "New Year Freelance Proposal Rate Card"
rounded: "full"
colors:
  warm_archival_paper: "#F6F1E7"
  bright_drafting_sheet: "#FFFDF8"
  warm_stone_well: "#EBE3D3"
  espresso_carbon_ink: "#181614"
  signal_terracotta: "#C84323"
  studio_forest_emerald: "#14634A"
  warm_graphite: "#5A534A"
  archival_hairline_rule: "#D6CCB9"
typography:
  editorial_display_serif: { family: "Newsreader", weights: [400, 500, 600] }
  swiss_ui_body_sans: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tabular_rate_ledger_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Disciplined 12-column Swiss stationery grid inside a max-w-[1260px] container with 24px desktop gutters, 16px mobile padding, 64px–84px vertical section rhythm separated by crisp 1px #D6CCB9 ledger rules and 2px #181614 section dividers, ensuring zero horizontal overflow at 390px mobile."
radius: "Tactile stationery geometry: 2px on primary buttons, ledger tags, and module checkboxes; 6px on elevated drafting cards and slide-over panels; 999px exclusively on the availability status pill and segmented velocity switcher."
---

# New Year Freelance Proposal Rate Card — Design System

## Overview
An interactive Q1 independent consultant and boutique studio New Year rate card and live project scope proposal builder for [BRAND], led by [PRINCIPAL_NAME] ([STUDIO_CITY]). Set in a warm-paper Swiss editorial aesthetic, prospective clients toggle service modules (Brand Identity System, Component Design System, Marketing Flagship Website, Interactive Web App MVP), sprint velocity (Standard vs Accelerated), Q1 booking slots, and retainer add-ons to compute real-time itemized investment, milestone payment schedules, and a live SVG sprint timeline, browse a curated proof-of-work drawer, and export JSON or formal @media print PDF proposals—all powered by a single src/content.ts file.

- Audience: Founders, VP of Product, marketing directors, and procurement leads scoping Q1 brand, design system, marketing site, or web product engagements with an independent studio.
- Tone: Direct, studio-crafted, calm, financially transparent, and deeply respectful of client time.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Paper** `#F6F1E7` — Primary tactile cotton-rag page canvas with subtle 32px drafting ledger lines
- **Bright Drafting Sheet** `#FFFDF8` — Elevated proposal ledger cards, active module cards, and clean print surface
- **Warm Stone Well** `#EBE3D3` — Recessed segmented control housings, inactive slot tracks, and badge fills
- **Espresso Carbon Ink** `#181614` — Primary Newsreader headlines, 2px Swiss ledger headers, tabular prices, and body copy
- **Signal Terracotta** `#C84323` — Active service module accents, selected velocity pill, primary CTAs, and timeline highlight markers
- **Studio Forest Emerald** `#14634A` — Q1 booking availability beacon, multi-module credit savings badges, and confirmed milestone markers
- **Warm Graphite** `#5A534A` — Secondary scope descriptions, unit rates, and methodology captions (WCAG AA compliant)
- **Archival Hairline Rule** `#D6CCB9` — 1px Swiss ledger borders, invoice table dividers, and timeline gridlines

## Typography
- **Editorial Display Serif** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Swiss UI & Body Sans** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Rate Ledger Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Disciplined 12-column Swiss stationery grid inside a max-w-[1260px] container with 24px desktop gutters, 16px mobile padding, 64px–84px vertical section rhythm separated by crisp 1px #D6CCB9 ledger rules and 2px #181614 section dividers, ensuring zero horizontal overflow at 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero photographs or external stock imagery. Every visual centerpiece is drawn cleanly in inline SVG: custom Swiss studio monogram mark, live dynamic SVG sprint Gantt timeline chart, bespoke architectural and UI case-study specimen plates inside the Proof-of-Work gallery and drawer, subtle drafting grid backdrop, and a handwritten-style SVG principal signature & geometric studio seal.

## Shapes
- Border radius: Tactile stationery geometry: 2px on primary buttons, ledger tags, and module checkboxes; 6px on elevated drafting cards and slide-over panels; 999px exclusively on the availability status pill and segmented velocity switcher. (token: `full`)

## Components
- Stationery Masthead & Live Estimate Bar (Sticky full-width 64px bar with backdrop-blur-md and 1px #D6CCB9 bottom rule; horizontal desktop nav collapsing cleanly into a compact mobile bar at 390px while preserving live estimate readout and Print PDF.)
- Hero Booking Desk & Live Proposal Telemetry Card (12-column Swiss cover grid: 7 columns left availability desk + headline + CTAs, 5 columns right elevated Live Proposal Telemetry Card with 1px #D6CCB9 border. Stacks cleanly at 390px mobile with full-width telemetry card.)
- Interactive Service Module Configurator & Live Ledger (12-column workbench: 8-column structured module & velocity cards on left, 4-column sticky Bright Drafting Sheet ledger on right (unpinned neatly below configurator on mobile).)
- Dynamic SVG Sprint Timeline & Milestone Payment Schedule (Full-width elevated Bright Drafting Sheet container for the responsive SVG Gantt timeline (horizontal scroll safe on 390px) above a 3-column Swiss milestone tranche grid.)
- Curated Proof-of-Work Gallery & Slide-Over Drawer (2-column desktop (1-column mobile) Swiss specimen card grid paired with a fixed right-side 520px slide-over drawer (full-width on mobile) closable via button, backdrop click, or Escape key.)
- Client Proposal Personalization & Export Desk (12-column frosted drafting card: 7-column clean 2x2 form grid on left, 5-column export & handoff desk on right showing live proposal readiness checklist.)

## Do's and Don'ts
- Don't: NEVER include any hardcoded four-digit calendar years or specific month-day dates anywhere in copy, slot badges, proposal reference codes, charts, JSON exports, or footers; always use evergreen labels (Q1 Booking Cycle, Early Q1, Mid Q1, Late Q1, Week 01-12, Annual Rate Card).
- Don't: NEVER mention any real agencies, studios, software brands, client companies, or trademarks; all studio, client, and founder names must be 100% fictional.
- Don't: NEVER use bare initials-only circles for people or client testimonials; anchor the studio principal block with a bespoke Swiss geometric emblem seal and inline vector signature.
- Don't: NEVER open the estimator at $0 empty state; pre-select two realistic flagship modules on initial load so the hero Proposal Telemetry Card, live ledger, SVG Gantt timeline, and milestone tranches feel immediately inhabited and rich.
- Don't: NEVER use generic AI clichés like purple-blue neon gradients, floating glowing orbs, emoji icons, or generic SaaS pricing tier cards.
- Don't: NEVER load Google Fonts, CDN scripts, external images, or backend APIs; bundle every font and icon locally so dist/ works 100% offline.
- Don't: NEVER ship source maps in dist/ or root-relative asset paths (always configure Vite base: './').
- Don't: NEVER trap sections behind opacity: 0 or clip-path IntersectionObserver gates; keep content visible by default and respect prefers-reduced-motion.
- Don't: NEVER neglect @media print: the printed PDF proposal must hide interactive chrome and unselected modules, switch to crisp ink on white, preserve the SVG sprint timeline and itemized investment ledger cleanly, and append a formal signature acceptance block without mid-card page splits.

## Motion
- Live investment ledger & timeline sync: 240ms cubic-bezier(0.22, 1, 0.36, 1) transitions on SVG Gantt bar widths, milestone marker offsets, and highlighted total readouts when modules or velocity change.
- Availability status beacon: subtle 2400ms calm emerald pulse ring on the Q1 Open indicator dot (disabled automatically under prefers-reduced-motion).
- Curated Proof-of-Work drawer: 260ms smooth slide-over from the right edge with subtle backdrop scrim and focus management.
- Micro-interactions: crisp 150ms terracotta border engagement on module toggle, smooth 200ms deliverable accordion reveal, and instant toast confirmation on JSON download or summary copy.

## Imagery
Zero photographs or external stock imagery. Every visual centerpiece is drawn cleanly in inline SVG: custom Swiss studio monogram mark, live dynamic SVG sprint Gantt timeline chart, bespoke architectural and UI case-study specimen plates inside the Proof-of-Work gallery and drawer, subtle drafting grid backdrop, and a handwritten-style SVG principal signature & geometric studio seal.

## Tone
Direct, studio-crafted, calm, financially transparent, and deeply respectful of client time.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-freelance-proposal-rate-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
