---
name: "Personal Wealth Net Worth Tracker App"
rounded: "full"
colors:
  obsidian_vault: "#080A0D"
  graphite_surface: "#11151C"
  elevated_carbon: "#181E28"
  slate_hairline: "#232B38"
  electric_volt: "#C8FF1A"
  signal_cyan: "#26E6FF"
  amber_yield: "#FFB547"
  coral_alert: "#FF5C6C"
  pure_chalk: "#F4F7FB"
  muted_steel: "#94A3B8"
typography:
  display_headings_and_hero_net_worth_balance: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_labels_card_titles_and_body_text: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_financial_amounts_percentages_fx_rates_and_tickers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight fintech rhythm built on a 4px grid: 16px outer mobile gutter (24px–32px desktop workspace padding), 16px bento card gaps, 20px–24px internal card padding, 68px fixed mobile bottom navigation clearance (`pb-24` on `<768px`), and `max-w-[1280px]` workspace measure beside the adaptive left rail."
radius: "16px (`rounded-2xl`) primary dashboard cards and sheets, 12px (`rounded-xl`) inner account rows and input wells, 9999px (`rounded-full`) currency switcher pills, timeframe selectors, and status badges."
---

# Personal Wealth Net Worth Tracker App — Design System

## Overview
Build a true responsive mobile-first personal wealth and net worth tracker PWA for [BRAND] in an Electric Volt Dark Fintech aesthetic. The browser viewport itself is the live app with zero fake phone bezel or device frame. Users land immediately on a pre-populated multi-currency portfolio for [PORTFOLIO_NAME] featuring a scrubbable SVG net-worth area chart, an interactive asset allocation donut, a live compound growth simulator toward [WEALTH_GOAL], and a persistent localStorage quick transaction composer.

- Audience: Financially literate professionals, independent founders, and global earners tracking multi-currency assets, cash yields, and long-term compounding milestones across mobile and desktop.
- Tone: High-voltage, precise, calm under pressure, and tactile — engineered like a modern personal wealth instrument rather than a cluttered trading terminal.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Vault** `#080A0D` — Primary full-bleed viewport background canvas
- **Graphite Surface** `#11151C` — Elevated metric cards, chart containers, left rail, and bottom sheet surface
- **Elevated Carbon** `#181E28` — Interactive pill controls, hover row surfaces, and input wells
- **Slate Hairline** `#232B38` — Crisp 1px structural borders, chart reference gridlines, and dividers
- **Electric Volt** `#C8FF1A` — Primary acid-lime accent for net-worth curve, positive performance badges, active nav indicator, and primary action buttons
- **Signal Cyan** `#26E6FF` — Secondary electric accent for multi-currency FX pills, treasury yield slice, and optimistic growth trajectory
- **Amber Yield** `#FFB547` — Tertiary accent for real assets allocation slice and compound principal breakdown
- **Coral Alert** `#FF5C6C` — Liabilities indicator, outflow transaction amounts, and conservative projection markers
- **Pure Chalk** `#F4F7FB` — Primary high-contrast headings, net worth numerals, and body copy
- **Muted Steel** `#94A3B8` — Secondary captions, chart axis ticks, and tabular timestamps (WCAG AA on #11151C)

## Typography
- **Display headings and hero net worth balance** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface labels, card titles, and body text** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular financial amounts, percentages, FX rates, and tickers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight fintech rhythm built on a 4px grid: 16px outer mobile gutter (24px–32px desktop workspace padding), 16px bento card gaps, 20px–24px internal card padding, 68px fixed mobile bottom navigation clearance (`pb-24` on `<768px`), and `max-w-[1280px]` workspace measure beside the adaptive left rail.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-drawn visual craft with zero external image URLs: high-precision custom SVG scrubbable area chart with vertical volt gradient fill, interactive multi-arc SVG allocation donut, multi-curve SVG compound projection chart, geometric [BRAND] voltage-monogram SVG mark, and crisp Lucide icons.

## Shapes
- Border radius: 16px (`rounded-2xl`) primary dashboard cards and sheets, 12px (`rounded-xl`) inner account rows and input wells, 9999px (`rounded-full`) currency switcher pills, timeframe selectors, and status badges. (token: `full`)

## Components
- Adaptive PWA Navigation Shell (Bottom Tab Bar <768px / Left Rail >=768px) (Full-bleed CSS grid/flex shell (`min-h-screen w-full bg-[#080A0D]`) with fixed bottom bar on `<768px` and sticky left rail + scrollable main canvas (`max-w-[1280px] mx-auto`) on `>=768px`. All views render instantaneously with zero page reloads.)
- Net Worth Telemetry Hero & Scrubbable SVG Trajectory Chart (Primary hero bento card spanning 8 of 12 columns on desktop (`lg:col-span-8`) and full width on mobile (`p-5 sm:p-6 bg-[#11151C] border border-[#232B38] rounded-2xl`), with subtle top-edge radial volt ambient glow (`radial-gradient` at low opacity so text stays razor sharp).)
- Interactive Asset Allocation Donut & Account Breakdown (Spans 4 of 12 columns (`lg:col-span-4`) on desktop Overview and expands into a split 2-column chart + full holdings table on the dedicated `Allocation` view; stacks cleanly on mobile 390px with scrollable horizontal category chips and zero clipping.)
- Compound Growth & Milestone Simulator (2-column split on desktop (left: 4-slider control stack; right: SVG multi-curve projection chart + 3 KPI summary tiles), stacking cleanly into a single vertical column on mobile `<768px` with comfortable slider thumbs (`>= 24px` hit target).)
- Multi-Currency Accounts Watchlist & Filterable Activity Ledger (Full-width card (`bg-[#11151C] border border-[#232B38] rounded-2xl`) with responsive list rows that keep primary title + amount aligned cleanly without wrapping overflow on 390px screens.)
- Quick Transaction & Valuation Composer (Bottom Sheet / Slide-Over Drawer) (Modal bottom sheet (`rounded-t-3xl max-h-[88vh] overflow-y-auto`) on `<768px` and right-aligned slide-over panel (`w-full max-w-md`) on `>=768px` with Escape-key and backdrop-click dismissal.)

## Do's and Don'ts
- Don't: Never draw a fake phone bezel, device mockup frame, notch, or simulated phone status bar around the app — the viewport itself is the responsive PWA.
- Don't: Never include real brokerage, bank, payment card, or consumer fintech brand names, trademarks, or real public company stock tickers.
- Don't: Never use calendar years or specific dated timestamps in headings, charts, or ledger items; use relative intervals (1M, 3M, Year 1..15, Today, 2d ago).
- Don't: Never leave the initial screen empty or gated behind a login wall; pre-populate rich realistic fictional multi-currency portfolio data on first load.
- Don't: Never load external fonts, scripts, images, or live market APIs; keep 100% of assets, fonts, FX mocks, and localStorage persistence local.
- Don't: Never use bare relative links like href='./' or href='/'; use button handlers, hash navigation, or ./index.html.
- Don't: Never emit source maps in production (`build.sourcemap: false`) and never hide content behind opacity:0 or clip-path IntersectionObserver traps.
- Don't: Never mention VibeFather inside app copy or data except in the optional subtle [CREDIT] footer link, and never mention any competing product or directory.

## Motion
- Smooth 220ms cubic-bezier(0.22, 1, 0.36, 1) tab panel cross-fade and active navigation indicator slide.
- Interactive SVG net-worth crosshair scrubbing tracking pointer and touch movement with zero layout jitter.
- Allocation donut slice hover/tap radial lift (`scale(1.03)` with subtle volt/cyan glow) and synchronized legend highlight.
- Bottom-sheet slide-up drawer on mobile (<768px) and right-edge slide-over panel on desktop (>=768px) with 240ms spring ease-out.
- Optional subtle Web Audio API synthesized mechanical detent click on quick-entry submission and tab switches with a visible header mute toggle; all motion honors prefers-reduced-motion.

## Imagery
Pure code-drawn visual craft with zero external image URLs: high-precision custom SVG scrubbable area chart with vertical volt gradient fill, interactive multi-arc SVG allocation donut, multi-curve SVG compound projection chart, geometric [BRAND] voltage-monogram SVG mark, and crisp Lucide icons.

## Tone
High-voltage, precise, calm under pressure, and tactile — engineered like a modern personal wealth instrument rather than a cluttered trading terminal.

---
— Prompt by VibeFather · https://vibefather.ai/t/personal-wealth-net-worth-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
