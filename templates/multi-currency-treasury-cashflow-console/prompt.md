# Multi-Currency Treasury Cashflow Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight editorial CFO treasury and multi-currency runway console for [BRAND] managing [ENTITY_NAME] ([TOTAL_CASH_LABEL], '[RUNWAY_TARGET]'). Features live 5-currency consolidation with an FX Spot Shock slider, an interactive 13-week rolling cashflow waterfall SVG, CFO scenario stress tests, interactive AP/AR settlement simulation, and CSV export.

- Audience: Startup CFOs, finance controllers, international agency founders, and B2B fintech product builders.
- Goal: Deliver immediate balance-sheet clarity and genuinely reactive 13-week liquidity modeling without dark-mode crypto clutter.
- Tone: Swiss corporate finance precision — serene ivory surfaces, deep forest authority, razor-sharp tabular accounting columns.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine client-side CSV forecast download (`[BRAND_SLUG]-13wk-treasury.csv`) reflecting the active Base Currency, FX Spot Shock percentage, active Stress-Test Scenario, and any invoices toggled as Settled.

## Variables
- [BRAND] — Treasury platform name (default: "Coffre Treasury"). Invented CFO cash management brand
- [BRAND_SLUG] — Export filename prefix (default: "coffre"). Lowercase CSV export filename prefix
- [ENTITY_NAME] — Operating corporate entity name (default: "Vaelor Systems Global Ltd."). Displayed in workspace selector
- [TOTAL_CASH_LABEL] — Treasury coverage pill (default: "5 Currencies · 4.85% Treasury Yield"). Header status pill
- [RUNWAY_TARGET] — Headline runway summary (default: "22.8 Mo Consolidated Runway"). Baseline runway readout
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/multi-currency-treasury-cashflow-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/multi-currency-treasury-cashflow-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/multi-currency-treasury-cashflow-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
