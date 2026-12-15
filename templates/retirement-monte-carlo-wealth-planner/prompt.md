# Retirement Monte Carlo Wealth Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A calm, trustworthy editorial-finance Retirement & Net Worth Monte Carlo Planner PWA for [BRAND] ('[PLAN_TITLE]', currency '[CURRENCY_SYM]', '[TARGET_SWR]'). Styled in warm parchment ivory, deep forest spruce, muted sage, antique gold, and soft terracotta risk bands—with ZERO fake phone frames—it adapts seamlessly from a spacious desktop left-rail multi-pane workbench to a crisp mobile bottom-tab app (`Overview`, `Events`, `Portfolio`, `Stress`, `Debt`). Powered by a real seeded 1,000-trial client-side Monte Carlo engine across relative ages (Age 32 → Age 95, strictly ZERO calendar years!), it displays: (1) Hero Survival Probability Gauge ('92.4% Plan Success · 1,000 Trials'), Median Legacy Wealth, FIRE Target Age, and Monthly Safe Spend; (2) Dominant High-DPI Canvas2D Monte Carlo Fan Chart (P10/P25/P50/P75/P90 probability cones + Scenario B dashed comparison overlay + interactive age hover scrub); (3) Interactive Draggable Life-Events Strip directly below the chart where users drag milestone chips (Home Purchase Age 36, Sabbatical Age 41, Target Retirement Age 52, Pension Age 67) left/right to recalculate all 1,000 trials live; (4) Portfolio & Tax-Bucket Allocation + Glidepath Studio; (5) Inflation / Sequence-of-Returns Crash / Safe Withdrawal Rate Stress Lab; (6) Debt Snowball vs. Avalanche Payoff Simulator; and (7) True Offline Export (`@media print` Executive Plan PDF, Age-by-Age `.csv` table, and `.json` save/load).

- Audience: Tech professionals, indie founders, households planning financial independence, and personal finance educators.
- Goal: Replace intimidating retirement spreadsheets with a serene, deeply interactive Monte Carlo wealth workbench that works effortlessly on both laptop and phone.
- Tone: Private-wealth editorial serenity, crisp transparent math, warm reassuring restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Implement a genuine seeded 1,000-trial Box-Muller Monte Carlo retirement simulator (src/engine/monteCarlo.ts) modeling real vs. nominal inflation-adjusted returns, asset-class expected return & volatility matrix (Equities, Bonds, Real Estate, Cash), annual savings contributions, tax-bucket withdrawal order (Taxable → Tax-Deferred → Tax-Free), one-time and recurring life events, optional early-retirement crash shock (Sequence-of-Returns stress), and P10/P25/P50/P75/P90 percentiles for every age from Current Age to Age 95.
  - Implement a pure-TypeScript Debt Snowball vs. Avalanche month-by-month amortization comparator (src/engine/debtPayoff.ts) computing total interest saved and payoff-months saved.
  - Follow track-standards.md Mobile-First PWA discipline: NEVER draw a fake phone bezel; `<768px` uses a crisp native bottom tab bar (5 destinations, >=44px touch targets) and zero horizontal overflow; `>=768px` uses a clean left navigation rail + spacious split workbench.
  - Strictly avoid real calendar years (no 2026–2089); label every chart axis, event chip, and CSV row by Age (`Age 32` → `Age 95`) and Relative Year (`Yr +0` → `Yr +63`).
  - Pre-populate 3 realistic household profiles in src/content.ts (Early-FIRE Engineer Age 32, Dual-Income Family Age 38, Pre-Retiree Optimizer Age 54) with localStorage persistence, Scenario A vs B snapshot comparison, and offline CSV + JSON + `@media print` Executive Financial Plan PDF export.
  - Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Wealth app brand name (default: "HarborPlan"). Invented personal wealth planner name
- [PLAN_TITLE] — Default plan profile title (default: "Age 32→95 FIRE Blueprint"). Initial active household scenario
- [CURRENCY_SYM] — Display currency symbol (default: "$"). Currency symbol for all balances
- [TARGET_SWR] — Default withdrawal rate note (default: "3.75% SWR"). Safe withdrawal rate pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/retirement-monte-carlo-wealth-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/retirement-monte-carlo-wealth-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/retirement-monte-carlo-wealth-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
