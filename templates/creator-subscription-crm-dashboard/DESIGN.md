---
name: "Creator Subscription CRM Dashboard"
rounded: "full"
colors:
  ceramic_canvas: "#F8FAFC"
  pure_frost_surface: "#FFFFFF"
  deep_fintech_navy: "#0B1120"
  slate_card_dark: "#131C31"
  royal_cobalt: "#2563EB"
  luminous_emerald: "#059669"
  signal_amber: "#D97706"
  deep_slate_ink: "#0F172A"
  precision_hairline: "#E2E8F0"
typography:
  workspace_titles_card_headings_and_navigation_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_prose_filter_labels_and_workflow_descriptions: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_financial_figures_mrr_deltas_percentages_and_cohort_matrices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Persistent 248px desktop left workspace rail + fluid main workspace (max-w-7xl, 24px padding on desktop, 16px on 390px mobile) with 16px–20px card gutters and 20px internal card padding."
radius: "14px dashboard cards and modals, 10px navigation items and buttons, 8px heatmap cells and inputs, 999px tier & status badges."
---

# Creator Subscription CRM Dashboard — Design System

## Overview
A Luminous Fintech multi-view SaaS revenue analytics and subscriber CRM workspace for [BRAND], pre-loaded for independent publication [CREATOR_STUDIO]. Features live MRR/NRR/LTV/churn charts, an 8-cohort retention heatmap, a searchable filterable subscriber ledger with slide-over member profiles and CSV export, an automated email trigger rules studio persisted to localStorage, and a crisp Light/Dark theme switcher.

- Audience: Independent newsletter writers, paid community founders, digital course creators, and solo SaaS operators tracking recurring subscriber health.
- Tone: Luminous, authoritative, clear, calm, fintech-grade precision with crisp tabular legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Ceramic Canvas** `#F8FAFC` — Primary light-mode workspace background
- **Pure Frost Surface** `#FFFFFF` — Light-mode KPI cards, chart panels, ledger rows, and left navigation rail
- **Deep Fintech Navy** `#0B1120` — Dark-mode workspace background toggled via the header theme switcher
- **Slate Card Dark** `#131C31` — Dark-mode elevated cards, sidebar rail, and drawers
- **Royal Cobalt** `#2563EB` — Primary fintech accent for MRR area curve, active navigation pills, chart highlights, and primary CTA
- **Luminous Emerald** `#059669` — Second strong hero color for NRR growth badges, peak cohort retention cells, recovered MRR, and active trigger pills
- **Signal Amber** `#D97706` — Past-due billing warnings, at-risk member badges, and churn alerts
- **Deep Slate Ink** `#0F172A` — Primary light-mode headings and high-contrast tabular financial numbers
- **Precision Hairline** `#E2E8F0` — Crisp 1px borders in light mode (paired with #23304A in dark mode)

## Typography
- **Workspace titles, card headings, and navigation labels** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body prose, filter labels, and workflow descriptions** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular financial figures, MRR deltas, percentages, and cohort matrices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Persistent 248px desktop left workspace rail + fluid main workspace (max-w-7xl, 24px padding on desktop, 16px on 390px mobile) with 16px–20px card gutters and 20px internal card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp custom inline SVG area/bar/donut charts, retention heatmap grids, deterministic jewel-toned typographic subscriber monograms, and Lucide icons — zero external image URLs.

## Shapes
- Border radius: 14px dashboard cards and modals, 10px navigation items and buttons, 8px heatmap cells and inputs, 999px tier & status badges. (token: `full`)

## Components
- Adaptive Workspace Navigation Rail & Top Header (Fixed 248px left sidebar + sticky 60px top bar on desktop (>= 1024px). On mobile (< 768px / 390px): compact top header with brand icon, view title, theme toggle, and compact '+ Rule' button, paired with a clean 4-destination fixed bottom tab bar (Overview, Cohorts, Ledger, Rules; >= 44px tap targets) and zero horizontal overflow.)
- Executive Revenue Overview View (#/overview) (4-column KPI grid (2-col on tablet, 1-col/2-col clean stack on 390px mobile), full-width hero SVG chart card (min-height 320px), and 12-column bottom split (5 cols Tier Mix / 7 cols Live Stream) collapsing cleanly to 1 column on mobile.)
- Cohort Retention Heatmap View (#/cohorts) (Scroll-safe horizontal wrapper strictly inside the heatmap card on 390px mobile so the page itself maintains zero horizontal overflow; spacious 2-column insights row below.)
- Filterable Subscriber Ledger & Member Inspector (#/subscribers) (Clean full-width data table on desktop collapsing seamlessly into high-density stacked member cards on 390px mobile; slide-over drawer (420px desktop, full-width sheet on mobile).)
- Automated Email Trigger Rules Studio (#/automations) (4-column automation summary strip above a 2-column workflow card grid collapsing cleanly to 1 column on 390px mobile.)

## Do's and Don'ts
- Don't: Never mention real payment processors, newsletter platforms, or creator membership brands anywhere in copy or sample data.
- Don't: Never display calendar years or calendar dates anywhere in charts, cohorts, subscriber tables, billing logs, or footers (use strictly relative labels like P1..P12, Cohort C1..C8, M0..M7, '14m active', '2h ago').
- Don't: Never draw a fake phone or tablet device bezel around the interface; the viewport itself is the responsive SaaS workspace.
- Don't: Never load external images, avatar photos, fonts, scripts, or analytics from any CDN or third-party URL.
- Don't: Never use bare href='./' links; use clean hash routes (#/overview, #/cohorts, #/subscribers, #/automations).
- Don't: Never include backend API calls, server auth logic, or production source maps.
- Don't: Never hide sections with clip-path or opacity: 0 waiting for IntersectionObserver triggers.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer link.

## Motion
- Crisp 180ms view transitions between Overview, Cohorts, Subscribers, and Automations
- Interactive hoverable SVG chart crosshairs and tooltips tracking pointer position smoothly across revenue periods
- Smooth color-scheme crossfade (200ms) when toggling between Luminous Light Mode and Deep Navy Dark Mode
- Slide-over 220ms cubic-out entrance for the Subscriber Profile Inspector drawer
- Respect prefers-reduced-motion across all transitions and hover highlights

## Imagery
100% crisp custom inline SVG area/bar/donut charts, retention heatmap grids, deterministic jewel-toned typographic subscriber monograms, and Lucide icons — zero external image URLs.

## Tone
Luminous, authoritative, clear, calm, fintech-grade precision with crisp tabular legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/creator-subscription-crm-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
