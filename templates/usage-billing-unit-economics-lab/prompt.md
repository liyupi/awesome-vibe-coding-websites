# Usage Billing Unit Economics Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-deep Swiss institutional Usage-Based Billing & Unit Economics Simulator for [BRAND] preloaded with '[MODEL_NAME]' (Meter: '[METER_UNIT]', [CURRENCY]). Styled in luminous archival stone (`#F7F8FA`), crisp white cards, executive ink (`#0F172A`), institutional indigo (`#3730A3`), profitable emerald (`#047857`), and margin-cliff crimson (`#DC2626`), it runs a genuine deterministic seeded **1,000-Customer Heavy-Tail Log-Normal Usage Simulation** directly in TypeScript so every single slider change recalculates all 1,000 individual customer bills, exact COGS, and exact contribution margins in <10ms! Unites four deeply integrated views: (1) Rate-Card & Margin Command Deck (left rail: configure Hybrid Base Subscription `$`, Included Usage Allowance, 3 Graduated Overage Tiers with editable threshold & unit price, Annual Commit Discount %, Fixed Infra Overhead, and Variable COGS per Unit — e.g. GPU/Token cost; central stage: 5 live Executive KPI cards — Monthly ARR, Blended Gross Margin %, Unprofitable Accounts %, Net Revenue Retention NRR %, LTV:CAC — above two interactive SVG visualizations: a **1,000-Customer Revenue vs Margin % Scatter Plot** highlighting crimson Margin-Cliff heavy-tail outliers in real time, and an **MRR & NRR Expansion Waterfall** decomposing Base, Included Pool, Graduated Overage, Expansion, and Churn); (2) **5×5 Gross Margin Sensitivity & Cohort Decile Table** (interactive matrix crossing Overage Unit Price × Variable COGS/Unit, plus a P10/P50/P90/P99 customer decile breakdown revealing exactly how the top 1% whales impact blended margin); (3) **Live Buyer Self-Serve Quote Estimator** (interactive customer-facing estimator powered by your EXACT engineered rate card, letting buyers enter Seats, Monthly Meter Volume, and Annual vs Monthly term to view tier-by-tier itemized bill breakdown and effective unit rate!); and (4) **Structured Rate-Card Schema & Exports** (export production Billing Rate-Card `.json`, 1,000-Account Simulated Cohort `.csv`, JSON scenario save/load, and `@media print` CFO Board Pricing Memo PDF). Preloaded with 4 complete AI/Cloud business models (Agentic AI Credit Platform, LLM Token Inference API, Serverless Vector Database, Cloud GPU Batch Engine) and 50-step Undo/Redo.

- Audience: AI startup founders, SaaS CFOs, RevOps architects, product managers designing credit/token pricing, and venture analysts.
- Goal: Make complex AI unit economics and heavy-tail margin risks visually unmistakable and actionable in one institutional-grade workbench.
- Tone: Swiss boardroom quantitative rigor: airy daylight clarity, scannable tabular numbers, sharp red/green diagnostic discipline.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-serif (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/inter (400, 500, 600), @fontsource/ibm-plex-serif (500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (prng.ts seeded Box-Muller log-normal generator producing 1,000 realistic heavy-tail customer workloads, billingEngine.ts computing exact graduated/volume/package tier bills, included-pool burndown, variable COGS + fixed seat overhead, customer-level gross margin %, NRR & LTV:CAC, sensitivity.ts generating 5x5 Price × COGS margin matrix & P10..P99 deciles), src/presets/ (billingModels.ts with 4 distinct AI/Cloud metered models calibrated so margin cliffs become vividly visible when testing aggressive unlimited/flat plans vs smart graduated tiers!), src/store/ (billingStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, RateCardRail.tsx, MarginCommandDeck.tsx, ScatterMarginChart.tsx, NrrWaterfallChart.tsx, SensitivityDecilesView.tsx, BuyerQuoteView.tsx, SchemaExportView.tsx), and src/exporters/ (exportBilling.ts).
  - Include a one-click 'Compare Flat-Rate vs Graduated Hybrid' toggle or preset pill so founders immediately see how flat-rate unlimited tiers create crimson heavy-tail margin cliffs while graduated overage tiers rescue blended gross margin from ~54% to ~78%!
  - Ensure EVERY SVG chart (1,000-customer Scatter Plot, NRR Waterfall, Graduated Price Step Curve) includes rich interactive hover tooltips showing exact customer decile, usage volume, bill, COGS, and margin %.
  - Implement full offline exports: structured Billing Rate-Card `.json`, 1,000-customer simulated Cohort Ledger `.csv`, JSON model save/load, and `@media print` CFO Pricing Board Memo.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 models, all 4 views, rate-card slider edits, Buyer Quote estimator, and exports with zero console errors.

## Variables
- [BRAND] — Platform name (default: "MeterCraft"). Invented monetization & billing studio name
- [MODEL_NAME] — Default billing model (default: "Agentic AI Credit Model"). Initial loaded usage pricing architecture
- [METER_UNIT] — Primary billable meter (default: "1K Agent Runs"). Usage meter unit label
- [CURRENCY] — Currency code (default: "USD"). Currency code for billing & COGS math
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/usage-billing-unit-economics-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/usage-billing-unit-economics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/usage-billing-unit-economics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
