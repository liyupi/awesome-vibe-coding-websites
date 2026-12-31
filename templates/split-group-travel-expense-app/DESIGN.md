---
name: "Split Group Travel Expense App"
rounded: "full"
colors:
  warm_paper_cloud: "#F6F7FB"
  boarding_ticket_white: "#FFFFFF"
  soft_ticket_tint: "#EEF2F9"
  electric_travel_cobalt: "#2563EB"
  vibrant_mint_emerald: "#10B981"
  warm_tangerine_pop: "#F97316"
  berry_violet: "#7C3AED"
  sunny_marigold: "#EAB308"
  rose_coral: "#F43F5E"
  deep_ink_slate: "#0F172A"
  passport_slate: "#52607A"
typography:
  playful_geometric_display_view_titles: { family: "Outfit", weights: [500, 600, 700] }
  primary_ui_copy_labels_cards: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_currency_figures_fx_rates_split_math: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px base rhythm. Mobile layout uses 16px horizontal padding with 96px bottom padding above the fixed bottom navigation bar; desktop workspace uses 28px–32px padding inside a fluid max-w-[1440px] container with 20px–24px grid gaps and crisp 20px card padding."
radius: "24px (rounded-3xl) for the hero trip ticket card, settlement graph card, and mobile bottom sheets; 18px (rounded-2xl) for expense ledger rows, settlement cards, and chart panels; 9999px (rounded-full) for currency switchers, filter pills, traveler chips, and tactile buttons."
---

# Split Group Travel Expense App — Design System

## Overview
Build [BRAND], a playful tactile minimal responsive mobile web application for multi-currency group travel expense splitting and minimum-transfer smart settlement. The browser viewport itself IS the application across mobile, tablet, and desktop—never framed inside a fake phone bezel. Travelers log bills across USD, EUR, JPY, GBP, and CNY with instant base-currency conversion, split expenses evenly, by exact amounts, by percentage, or by itemized shares, visualize simplified who-pays-whom transfers on an interactive SVG flow graph, explore an interactive category donut chart, and export CSV, JSON, printable receipts, and copyable chat summaries completely offline with localStorage persistence.

- Audience: Friend groups on international trips, travel organizers, digital nomads, roommates, and indie makers seeking a frictionless, zero-login group bill splitter that works instantly in any mobile or desktop browser.
- Tone: Playful, tactile, crisp, upbeat, and transparent—like a cleanly printed boarding pass paired with precision pocket fintech hardware.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Paper Cloud** `#F6F7FB` — Primary sunlit light-mode viewport canvas providing clean breathing room behind elevated tactile cards
- **Boarding Ticket White** `#FFFFFF` — Primary elevated card surfaces, bottom sheets, and paper receipt preview with crisp #E2E8F0 borders and soft tactile bottom edge shadows
- **Soft Ticket Tint** `#EEF2F9` — Secondary pill trays, segmented control tracks, inactive chips, and input wells
- **Electric Travel Cobalt** `#2563EB` — Primary hero brand accent for active nav pills, hero trip banner trim, Transport category, and tactile primary action buttons (pressed edge #1D4ED8)
- **Vibrant Mint Emerald** `#10B981` — Secondary hero accent for positive net-owed balances, creditor nodes, transfer savings badge, and settled checkmark confirmations
- **Warm Tangerine Pop** `#F97316` — Playful energy accent for debtor balances, Dining category slices, quick split badges, and highlighted transfer arrows
- **Berry Violet** `#7C3AED` — Stays category accent and traveler avatar badge color
- **Sunny Marigold** `#EAB308` — Activities category accent and subtle perforated ticket highlight
- **Rose Coral** `#F43F5E` — Shopping category accent, overage validation alerts, and delete confirmation actions
- **Deep Ink Slate** `#0F172A` — Primary high-contrast headings, expense titles, and tabular monetary amounts (WCAG AAA on white)
- **Passport Slate** `#52607A` — Secondary labels, FX sub-amounts, chart axis labels, and quiet metadata (WCAG AA compliant)

## Typography
- **Playful Geometric Display & View Titles** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **Primary UI Copy, Labels & Cards** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Currency Figures, FX Rates & Split Math** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 4px base rhythm. Mobile layout uses 16px horizontal padding with 96px bottom padding above the fixed bottom navigation bar; desktop workspace uses 28px–32px padding inside a fluid max-w-[1440px] container with 20px–24px grid gaps and crisp 20px card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn tactile vector graphics: custom split-ticket [BRAND] SVG mark, color-coded geometric traveler badge avatars, interactive SVG minimum-transfer network flow diagram, interactive SVG category breakdown donut chart, zero-baseline SVG member spend bar chart, perforated boarding-pass receipt preview, and crisp Lucide iconography. Zero external raster photos or CDN assets.

## Shapes
- Border radius: 24px (rounded-3xl) for the hero trip ticket card, settlement graph card, and mobile bottom sheets; 18px (rounded-2xl) for expense ledger rows, settlement cards, and chart panels; 9999px (rounded-full) for currency switchers, filter pills, traveler chips, and tactile buttons. (token: `full`)

## Components
- Adaptive Responsive App Shell (Mobile Top Bar + Bottom Tab Bar / Desktop Left Rail) (Full-viewport flex shell (min-h-dvh w-full bg-[#F6F7FB]). Mobile has single-column fluid main scrolling with pb-24 above the fixed bottom nav and zero horizontal overflow at 390px; desktop pairs the left rail with a clean fluid 12-column workspace up to 1440px.)
- Hero Multi-Currency Trip Summary Ticket & Quick Currency Bar (On desktop (>=1200px), sits atop the 7-column left ledger workspace inside a balanced 12-column split view (right 5 columns dock the live Crew Net Balances card and Instant Minimum-Transfer Preview card so the entire hero fold feels packed with immediate utility). Full-width compact layout on mobile.)
- Filterable Multi-Currency Expense Ledger & Add/Edit Expense Sheet (Left 7 columns on desktop with crisp spaced white cards (#FFFFFF, 1px #E2E8F0 border); clean full-width stacked cards on mobile with generous >=44px tap targets and clear right-edge fade cue if chips overflow horizontally.)
- Crew Net Balances Sidebar, FX Rate Drawer & Mini Settlement Preview (Two evenly balanced tactile cards stacked cleanly in the 5-column desktop companion panel, ensuring zero awkward empty right-column whitespace.)
- Debt Simplification Efficiency Banner & Progress Meter (Full-width elevated card at the top of the Settlement workspace with crisp tabular KPIs and progress track.)
- Interactive SVG Minimum-Transfer Network Flow Diagram (Balanced 12-column desktop split: left 7 columns house the interactive SVG flow graph card with responsive viewBox and legend; right 5 columns house the actionable Who-Pays-Whom Transfer Cards stack. Stacked vertically on mobile with crisp touch-friendly tap targets.)

## Do's and Don'ts
- Don't: Never wrap the app inside a fake smartphone bezel, device mockup frame, notch, or outer phone presentation shell; the viewport itself must be the native responsive app across mobile, tablet, and desktop.
- Don't: Never include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar dates anywhere in trips, expenses, receipts, CSV/JSON exports, or footers; use only relative trip labels such as Day 1 through Day 7.
- Don't: Never load fonts, icons, audio files, currency APIs, or scripts from any external CDN or third-party service; all exchange rates live locally in editable state and all optional UI click sounds synthesize locally via Web Audio API after a user gesture.
- Don't: Never use real bill-splitting, travel booking, banking, or payment brand names, trademarks, logos, or stock photographs.
- Don't: Never create unreadable tiny chart axis text, truncated non-zero bar chart axes, cramped mobile touch targets under 44px, clipped chip rows without scroll fade cues, or uneven orphan desktop grid slots.
- Don't: Never build with backend APIs, authentication walls, or source maps in dist/.
- Don't: Never cause horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide sections behind opacity-0 or clip-path IntersectionObserver traps.
- Don't: Never mention VibeFather inside the app UI except the optional [CREDIT] footer attribution.

## Motion
- Playful tactile button press detents (translateY(2px) with crisp 3D bottom lip compression, 140ms cubic-bezier(0.22, 1, 0.36, 1)) on primary CTAs, category chips, and Mark Settled toggles.
- Smooth spring scale-out highlight (scale 1.04 with drop shadow) on hovered or tapped SVG category donut slices and linked legend rows.
- Animated dashed flow pulse along the SVG minimum-transfer Bezier ribbons connecting debtors to creditors, pausing cleanly under prefers-reduced-motion: reduce.
- Crisp slide-up transitions (260ms) for the Add/Edit Expense bottom sheet and Crew/FX modal on mobile, fading smoothly into centered tactile dialogs on desktop.

## Imagery
100% code-drawn tactile vector graphics: custom split-ticket [BRAND] SVG mark, color-coded geometric traveler badge avatars, interactive SVG minimum-transfer network flow diagram, interactive SVG category breakdown donut chart, zero-baseline SVG member spend bar chart, perforated boarding-pass receipt preview, and crisp Lucide iconography. Zero external raster photos or CDN assets.

## Tone
Playful, tactile, crisp, upbeat, and transparent—like a cleanly printed boarding pass paired with precision pocket fintech hardware.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-group-travel-expense-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
