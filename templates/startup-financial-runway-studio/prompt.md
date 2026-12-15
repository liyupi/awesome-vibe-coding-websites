# Startup Financial Runway Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an executive Swiss-modernist Startup Financial Operating Model & 36-Month Runway Scenario Studio for [BRAND] preloaded with '[COMPANY_STAGE]' ('[STARTING_CASH]', [CURRENCY]). Styled in crisp boardroom alabaster (`#F8F9FB`), pure white ledger cards, executive graphite (`#0F172A`), Base cobalt (`#2563EB`), Upside/Default-Alive emerald (`#059669`), and Downside/Burn-Alert crimson (`#DC2626`), it runs a genuine month-by-month 36-month deterministic financial model (`M1..M36`, zero calendar dates!): (1) **Live Executive Runway & Default-Alive Header Deck** — 5 high-signal KPIs computed dynamically: **Cash Runway (`22.5 mo` or `Default Alive ✓`)**, **Ending M36 ARR**, **Current Net Burn/mo**, **Burn Multiple (`Net Burn / Net New ARR`)**, and **Break-Even Month**; (2) **Simultaneous 3-Scenario Comparison Stage (`Base`, `Upside`, `Downside`)** — crisp interactive SVG dual-charts: (A) **36-Month Cash Balance & Zero-Cash Cliff Trajectory** overlaying all 3 scenario curves simultaneously with a glowing shaded Fundraising Injection marker and vertical Zero-Cash / Break-Even callouts, and (B) **Monthly MRR vs Total Operating Expenses & Net Burn** waterfall/area chart showing the exact Default-Alive crossover month!; (3) **Interactive Departmental Hiring Plan Gantt** — 12+ editable roles grouped by `Engineering`, `Product & Design`, `Sales & GTM`, and `G&A` where founders toggle roles on/off, drag/shift Hire Start Month (`M1–M30`), edit Annual Base Salary + Employer Burden %, or click `+ Add Role`, watching Cash Runway and Payroll % of Burn shift instantaneously!; (4) **Fundraising & Dilution Simulator + Full 36-Month P&L Ledger** — toggle an optional Series Round (`Raise Amount $`, `Close Month M1–M24`, `Pre-Money Valuation $`) to immediately inspect Post-Money Ownership Dilution % and Runway Extension months, alongside a full scrollable M1–M36 P&L & Cashflow Table (New MRR, Expansion, Churned MRR, Gross Profit, Payroll, Cloud/AI COGS, Marketing, Net Burn, Ending Cash); (5) 4 Complete Startup Presets (Seed AI DevTool, Series A B2B SaaS, High-Growth PLG Consumer, Profitable Bootstrapped Studio), 50-step Undo/Redo, and true offline exports (36-Month Operating Model `.csv`, JSON scenario save/load, and `@media print` Quarterly Board Update PDF).

- Audience: Startup founders, CFOs, heads of finance, venture investors, and indie SaaS operators.
- Goal: Give founders instant, crystal-clear visual intuition over how every new hire, CAC shift, or bridge round changes their cash runway and path to Default-Alive.
- Tone: Calm Swiss investor-boardroom authority: uncluttered, high-contrast, trustworthy quantitative precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-serif (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/inter (400, 500, 600), @fontsource/ibm-plex-serif (500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (runwayTypes.ts, operatingModel.ts running exact 36-month cashflow, MRR cohort waterfall, payroll with benefits burden, cloud/AI gross margin, Burn Multiple, Default-Alive detection, Zero-Cash month interpolation & fundraising dilution across Base/Upside/Downside multiplier profiles), src/presets/ (startups.ts with 4 richly detailed startup archetypes using M1–M36 / Q1–Q12 labels and zero calendar years!), src/store/ (runwayStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, DriversRail.tsx, RunwayOverviewView.tsx, CashRunwayChart.tsx, MrrBurnChart.tsx, HiringGanttView.tsx, LedgerTableView.tsx, BoardMemoView.tsx), and src/exporters/ (exportRunway.ts).
  - Make the interactive Hiring Gantt bars genuinely draggable/adjustable across months M1–M36 (plus direct +/- month step buttons for touch/keyboard accessibility) so founders feel real tactile control over hiring pace.
  - Provide interactive hover crosshairs on BOTH SVG charts showing exact M1–M36 Base/Upside/Downside Cash Balance, MRR, Net Burn, and Headcount at the hovered month.
  - Implement full offline exports: 36-Month Operating Model `.csv`, JSON scenario save/load, and `@media print` Executive Board Update PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 startup presets, Hiring Gantt edits, Fundraising round toggle, 36-Month Ledger table, and exports with zero console errors.

## Variables
- [BRAND] — Finance platform name (default: "RunwayCraft"). Invented founder finance studio name
- [COMPANY_STAGE] — Default startup archetype (default: "Seed AI DevTool"). Initial loaded startup model
- [STARTING_CASH] — Starting treasury badge (default: "$3.4M Treasury"). Initial cash balance display label
- [CURRENCY] — Operating currency (default: "USD"). Currency code for financial model
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/startup-financial-runway-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/startup-financial-runway-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/startup-financial-runway-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
