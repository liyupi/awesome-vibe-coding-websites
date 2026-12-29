# New Year Job Offer Negotiation Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-utility New Year career-jump Job Offer Total-Comp Comparator and Negotiation Calculator for [BRAND] ('[TAGLINE_SUB]'), built in a Swiss frosted-daylight calm workspace with Alpine Cobalt, Swiss Signal Red, and Mint Ledger Emerald precision accents. Pre-populated with three realistic fictional offers (Veloce Cloud, Helios AI, Northbridge FinTech), users compare up to 3 offers side by side across Base Salary, Target Bonus %, Annual Equity Grant with selectable Year 1-4 vesting schedules and a global Conservative 0.7x / Base 1.0x / Upside 1.5x equity valuation toggle, Sign-On Bonus, Effective Tax Rate %, Weekly Commute Hours, and Remote/Health Stipend. The live math engine computes 4-year total compensation, true after-tax net take-home pay, commute-adjusted effective hourly rate, and net dollar delta against a selectable baseline, visualized via an interactive SVG stacked bar chart, a Year 1-4 vesting cashflow ledger, a commute-hour lens, an interactive negotiation checklist with live copyable counter-offer script builder, localStorage persistence, offline CSV download, and a crisp @media print executive decision memo—all centralized in one src/content.ts file with zero calendar years.

- Audience: Software engineers, product designers, engineering managers, and senior operators comparing multiple New Year job offers and preparing data-backed compensation negotiations.
- Goal: Expose the true after-tax, risk-adjusted, and commute-adjusted value of competing offers within seconds, empower candidates with a structured negotiation checklist and counter-offer script, and deliver instant CSV and print exports with zero sign-up friction.
- Tone: Analytical, calm, transparent, Swiss-editorial, and empowering—like a private wealth worksheet built with architectural grid discipline.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: lucide-react (ISC), @fontsource/instrument-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load reliably from any relative deployment subpath without emitting source maps.
  - Import @fontsource/instrument-sans (400, 500, 600, 700) and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx so all typography is 100% self-hosted with tabular-nums enabled across every numeric figure.
  - Centralize 100% of default fictional offers, equity valuation scenarios (0.7x / 1.0x / 1.5x), vesting schedule curves, workweek assumptions, negotiation checklist items, and counter-offer script templates inside a single strictly typed src/content.ts file.
  - Isolate pure total-compensation, Year 1-4 vesting, tax-drag, commute-adjusted effective hourly rate, and CSV generation functions in a clean src/lib/compMath.ts module.
  - Persist all edited offer figures, active equity scenario, baseline offer ID, workweek hours, checked negotiation items, and counter-offer ask values to localStorage under a namespace derived from BRAND, paired with a one-click Reset Demo button.
  - Include a comprehensive @media print stylesheet in src/index.css that hides all interactive sliders, editors, and button toolbars (.no-print), printing a clean black-and-graphite Swiss executive offer comparison memo with summary table, Year 1-4 vesting schedule, and negotiation checklist.

## Variables
- [BRAND] — Calculator Product Name (default: "CompLens"). Displayed in the Swiss top bar wordmark, CSV export filename prefix, print memo header, and page title.
- [TAGLINE_SUB] — Hero Workspace Subtitle (default: "New Year Total-Comp & Offer Negotiation Workbench"). Concise subtitle paired with the brand header explaining the calculator's focus.
- [CANDIDATE_TRACK] — Default Role Level Context (default: "Senior & Staff Product / Engineering Offers"). Displayed as a subtle context chip framing the pre-loaded fictional compensation benchmarks.
- [DEFAULT_CURRENCY] — Currency Display Symbol (default: "$"). Prefix symbol used across salary inputs, stacked bar chart axes, vesting ledger, and CSV outputs.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-job-offer-negotiation-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Alpine Porcelain Canvas `#F4F6FA` — Primary frosted-daylight workspace canvas accented with a faint 24px Swiss architectural hairline dot grid.
- Crisp Paper Surface `#FFFFFF` — Clean elevated Swiss card and ledger surface framed by crisp 1px slate hairline borders (#D8E1EC).
- Swiss Graphite Ink `#0D1522` — Primary heading, numeric readout, and ledger text color ensuring WCAG AAA legibility.
- Alpine Cobalt `#1E40AF` — Primary analytical accent representing Base Salary in the SVG stacked bar chart, active toggles, and baseline offer highlight.
- Swiss Signal Red `#DC2626` — Sharp Swiss editorial accent for the New Year Edition index pill, primary Print/Export action emphasis, and negative net-delta or commute-drag warnings.
- Mint Ledger Emerald `#047857` — Positive net-dollar delta winner badge, highest effective hourly rate crown indicator, and negotiation readiness progress bar.
- Cerulean Bonus Sky `#0284C7` — Target Bonus segment color in the interactive SVG stacked bar chart and ledger key.
- Equity Violet `#6D28D9` — Valuation-adjusted Annual Equity Grant segment color in the SVG stacked bar chart and 0.7x/1.0x/1.5x multiplier badge.
- Stipend Amber `#D97706` — Sign-On Bonus and Remote/Health Stipend segment color in the stacked bar chart.

### Typography
- Swiss Editorial Display & UI Sans: Instrument Sans (OFL), weights 400/500/600/700
- Tabular Financial Ledger Mono: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Structured max-w-[1320px] Swiss grid container with 20px-28px desktop outer padding, 16px mobile gutter, disciplined 16px card gaps, 20px-24px internal card padding, and crisp 1px horizontal rules dividing input controls from computed readouts.
- Radius: Precision Swiss geometry: 18px outer workspace card radius, 12px inner metric sub-panels and input wells, 8px compact action buttons, and 9999px status pills.
- Motion: All dashboard cards, charts, and inputs render immediately visible on first paint (opacity: 1, zero clip-path hiding traps).
- Motion: Smooth 300ms cubic-bezier(0.22, 1, 0.36, 1) SVG bar height and stacked segment transitions whenever the user toggles Conservative 0.7x, Base 1.0x, or Upside 1.5x equity valuation or adjusts any offer input.
- Motion: Crisp 180ms pill highlight transitions on view switchers, baseline selectors, and checklist toggles, plus tactile active:scale-[0.98] button press feedback.
- Motion: Respect prefers-reduced-motion across all SVG transitions and micro-interactions.
- Imagery: Pure Swiss vector craftsmanship with zero external photos or stock assets: a geometric CompLens optical aperture monogram SVG, an interactive multi-layer SVG stacked compensation bar chart with hover/focus tooltips, horizontal SVG commute-vs-nominal hourly rate comparison bars, and crisp 1.5px Lucide vector icons.

## Pages & Sections
### [BRAND] — New Year Job Offer Negotiation Planner (`index.html`)
1. **Sticky Frosted Swiss Command Header** — Left: geometric SVG precision crosshair monogram paired with [BRAND] wordmark, subtle '[TAGLINE_SUB]' subtitle on desktop, and a crisp Swiss Signal Red 'New Year Edition' pill badge. Center: Global Equity Valuation Scenario Segmented Control featuring three live multiplier buttons ('Conservative 0.7x' / 'Base 1.0x' / 'Upside 1.5x') with tooltip hint showing how equity risk shifts offer rankings. Right: 'Reset Demo' ghost button, 'Export CSV' outlined button (downloads a formatted UTF-8 spreadsheet), and 'Print Memo' primary Swiss Red / Obsidian button calling window.print().
   Layout: Sticky top-0 z-40 frosted-glass top bar (rgba(255,255,255,0.86), backdrop-blur-xl, 1px bottom hairline border #D8E1EC). On 390px mobile, stacks cleanly into a compact top brand + export row and a full-width 3-button Equity Scenario pill bar below with zero horizontal overflow.
   Motion: Active equity multiplier pill slides cleanly in 180ms; Export CSV shows an inline 1.8s 'CSV Downloaded' checkmark confirmation.
2. **Executive Verdict Strip & Assumption Controls** — A sharp above-the-fold Swiss summary deck anchored by four tabular readout blocks: (1) Best Net Take-Home Leader card naming the leading offer, its Annual Net Take-Home, and a Mint Ledger Emerald net dollar delta pill versus the runner-up (e.g., '+$18,450 / yr net vs. runner-up'); (2) Highest True Hourly Rate Leader card displaying the winning commute-adjusted hourly pay (e.g., '$104.80 / hr') and hourly delta ('+$14.20 / hr after commute'); (3) 4-Year Total Comp Spread card showing the gap between highest and baseline 4-year cumulative compensation under the active equity scenario; (4) Compact Assumption Bar letting the user toggle Weekly Core Work Hours ('40h' / '45h' / '50h', over 48 working weeks/yr) and Comparison Horizon ('Year 1' / '4-Yr Avg / Yr' / '4-Yr Total') with every number on the page recalculating instantaneously.
   Layout: 4-column Swiss grid on desktop (grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4) with 1px borders and subtle top accent rules (Cobalt, Emerald, Violet, Graphite) visible immediately above the fold.
   Motion: Leader badges cross-highlight smoothly when toggling Conservative 0.7x, Base 1.0x, or Upside 1.5x causes the winning offer to flip.
3. **Side-by-Side 3-Offer Comparator Deck** — Interactive side-by-side comparison grid supporting up to 3 simultaneous job offers (pre-populated with 3 distinct, realistic fictional offers engineered so different offers win under different equity/commute lenses): Offer 1 (Baseline) — 'Veloce Cloud · Staff Systems Engineer' (Hybrid, Base $205,000, Bonus 15%, Annual Equity $75,000, 25/25/25/25 Even vesting, Sign-On $20,000, Effective Tax 33%, Commute 5 hrs/wk, Remote/Health Stipend $3,600); Offer 2 — 'Helios AI · Principal AI Product Engineer' (On-Site, Base $195,000, Bonus 10%, Annual Equity $135,000, 10/20/30/40 Backloaded vesting, Sign-On $35,000, Effective Tax 36%, Commute 9.5 hrs/wk, Stipend $2,400); Offer 3 — 'Northbridge FinTech · Lead Platform Architect' (Remote-First, Base $218,000, Bonus 18%, Annual Equity $55,000, 35/30/20/15 Frontloaded vesting, Sign-On $15,000, Effective Tax 30%, Commute 0 hrs/wk, Stipend $6,200). Each offer column provides: editable company & role title, work-mode pill selector ('Remote' / 'Hybrid' / 'On-Site'), 'Baseline' toggle button, 'Remove' button (when >2 offers; when 2 offers exist, a dashed '+ Add 3rd Offer' slot appears), and cleanly grouped precision inputs for Base Salary, Target Bonus %, Annual Equity Grant + Vesting Curve dropdown ('25/25/25/25 Even', '10/20/30/40 Backloaded', '35/30/20/15 Frontloaded'), Year 1 Sign-On Bonus, Effective Tax Rate % (slider + numeric input), Weekly Commute Hours (slider + numeric input showing annual hours lost), and Remote/Health Stipend. Each card culminates in a crisp tinted Swiss Result Ledger showing Annual Gross Comp, 4-Year Total Comp, True Annual Net Take-Home, Effective Hourly Rate (commute-adjusted), and Net Dollar Delta vs. Baseline.
   Layout: 3-column equal-width Swiss grid on desktop (grid-cols-1 lg:grid-cols-3 gap-4) with aligned input row heights so figures scan cleanly horizontally across columns, stacking cleanly to single-column cards on 390px mobile.
   Motion: Input focus rings highlight in Alpine Cobalt; removing or adding the 3rd offer transitions grid spacing cleanly without layout jumps.
4. **Interactive SVG Stacked Bar Chart & Year 1-4 Vesting Analytics** — A 12-column Swiss visualization deck directly below the offer cards: Left (7 cols) — Interactive SVG Stacked Bar Chart comparing all active offers across 4 color-coded layers: Base Salary (#1E40AF), Target Bonus (#0284C7), Valuation-Adjusted Equity (#6D28D9), and Sign-On + Stipends (#D97706). Includes a mode switcher ('4-Yr Avg Breakdown' / 'Year 1 Cash & Equity' / 'Net Take-Home vs. Tax Drag'), crisp horizontal dollar gridlines, tabular totals printed directly above each bar, interactive legend, and hover/click bar segment inspection displaying exact dollar amount and percentage share in an active readout pill. Right (5 cols) — Dual-Tab Deep-Dive Panel: Tab 1 ('Year 1-4 Vesting') renders a Swiss tabular cashflow matrix across 'Year 1', 'Year 2', 'Year 3', 'Year 4', and '4-Yr Total' (strictly evergreen Year 1-4 headers, zero calendar years!) reflecting each offer's vesting curve and Year 1 sign-on spike; Tab 2 ('Commute & Hourly Lens') displays side-by-side horizontal SVG bars contrasting Nominal Hourly Pay (ignoring transit) against True Commute-Adjusted Effective Hourly Pay, highlighting total commute hours surrendered per year and implicit hourly dollar penalty.
   Layout: lg:col-span-7 + lg:col-span-5 balanced Swiss analytics grid (single column on 390px mobile) with generous padding and crisp horizontal table rules; SVG charts use responsive viewBox with zero clipping.
   Motion: Stacked SVG rectangles and hourly bar widths animate smoothly over 300ms whenever equity multipliers or offer figures update.
5. **Negotiation Playbook Checklist & Live Counter-Offer Script Builder** — A 12-column actionable negotiation workbench turning offer math into execution: Left (6 cols) — Interactive Negotiation Leverage Checklist pre-loaded with 8 concrete, high-impact checklist items grouped by priority (e.g., 'Establish Cash Floor Using Competing Base Delta', 'Bridge Unvested Equity with a Year 1 Sign-On Bump', 'Confirm Annual Equity Refresh Policy in Writing', 'Negotiate Hybrid Flex to Reclaim Commute Hours', 'Verify Historical Target Bonus Attainment', 'Clarify Leveling Band & Promotion Review Cadence', 'Lock Home-Office & Health Stipend Terms', 'Secure a 5-Business-Day Written Decision Window'), with live completion counter ('3 / 8 Completed'), Mint Emerald progress bar, interactive checkboxes persisted to localStorage, and expandable one-line tactical tips per item. Right (6 cols) — Live Counter-Offer Simulator & Copyable Script Generator: choose which offer to negotiate, adjust three tactical counter-ask dials ('Base Salary Ask +$0 to +$35k', 'Sign-On Ask +$0 to +$40k', 'Commute Reduction 0 to -4 hrs/wk'), instantly preview the exact projected 4-year net dollar lift and hourly rate gain, and copy a calm, data-backed negotiation email script automatically populated with the competing offer benchmarks via a one-click 'Copy Script' button.
   Layout: lg:col-span-6 + lg:col-span-6 Swiss two-column split (stacked on 390px mobile) with crisp monospace script well and high-contrast copy feedback.
   Motion: Checklist progress bar fills smoothly in 240ms; Copy Script button flips cleanly to 'Copied to Clipboard' for 2 seconds.
6. **Print Executive Decision Memo & Compact Swiss Footer** — On screen, a restrained Swiss footer displays [BRAND], 'New Year Edition · Local-Only Browser Calculation (Zero Data Sent)', quick 'Export CSV' and 'Print Decision Memo' links, and the optional [CREDIT] link. In @media print, all interactive controls (.no-print) hide cleanly and a dedicated Swiss Decision Memo prints cleanly on 1-2 pages showing [BRAND] header, active equity scenario (0.7x / 1.0x / 1.5x), full Offer Comparison Summary Table, Year 1-4 Vesting Cashflow Table, Commute-Adjusted Effective Hourly Rate Breakdown, and Negotiation Checklist status.
   Layout: Screen footer uses compact single-row flex alignment with 1px top hairline rule. Print view enforces 12mm margins, crisp monochrome tables with 1px borders, tabular numbers, and page-break-inside: avoid.
   Motion: Static crisp Swiss footer.

## Assets
- font: Install @fontsource/instrument-sans (OFL-1.1) and @fontsource/ibm-plex-mono (OFL-1.1) and bundle locally in src/main.tsx. Zero external font CDN links.
- icon: Install lucide-react (ISC) for crisp 1.5px stroke Swiss icons (download CSV, print, reset, copy, check, star baseline, plus/trash offer, sliders, briefcase, clock).
- image: All visual artifacts—the CompLens geometric crosshair monogram, interactive multi-layer SVG stacked bar chart, commute-adjusted hourly comparison bars, and Swiss architectural dot-grid background—are rendered purely in inline SVG and CSS with zero external images or stock libraries. Document npm dependencies and licenses in ASSETS.md.

## Don'ts
- Never write any hardcoded calendar year or specific calendar date anywhere in UI labels, vesting tables, CSV headers, counter-offer scripts, or code comments (no 2024, 2025, 2026, 2027, 2028, Jan 1, Dec 31); strictly use evergreen 'Year 1', 'Year 2', 'Year 3', 'Year 4', 'Year 1-4 Vesting', and 'New Year Edition'.
- Never reference real commercial companies, tech giants, or job boards (no Apple, Google, Meta, Stripe, Linear, Notion, Amazon, Netflix, Levels.fyi, or LinkedIn); use only fictional employers (Veloce Cloud, Helios AI, Northbridge FinTech) from src/content.ts.
- Never open with blank zeroed-out forms; always load pre-populated with three realistic fictional offers and persist edits to localStorage with a clean Reset Demo option.
- Never depend on any backend API, external font CDN, third-party analytics, or proprietary charting package; build all SVG charts natively in React/TypeScript and configure Vite with base: './' and sourcemap: false.
- Never hide visible sections behind opacity: 0 or clip-path reveal traps; render every metric card, offer column, and SVG chart visible immediately on first paint and ensure zero horizontal overflow at 1440x900 and 390x844.
- Never mention VibeFather inside the calculator copy or default variables except the optional [CREDIT] footer link.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-job-offer-negotiation-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
