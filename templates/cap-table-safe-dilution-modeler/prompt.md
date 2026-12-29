# Cap Table SAFE Dilution Modeler

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Daylight Swiss interactive cap table and SAFE dilution modeling workbench ([BRAND]) pre-loaded for [COMPANY_NAME] (co-founded by [FOUNDER_PAIR], primary priced round [PRIMARY_ROUND], denominated in [CURRENCY]). Combines a live Pre-Money and Post-Money SAFE conversion calculator, round-by-round dilution workbench, option pool shuffle simulator, code-drawn SVG ownership and exit proceeds waterfalls, and working CSV plus Markdown term-sheet exporters.

- Audience: Early-stage startup founders, seed and Series A investors, startup finance operators, and indie SaaS builders modeling fundraising dilution.
- Goal: Let founders model complex SAFE stacks, priced rounds, option pool refreshes, and exit liquidation waterfalls instantaneously in the browser with clear visual feedback and exportable reports.
- Tone: Daylight Swiss financial precision — archival paper surfaces, 1px architectural hairlines, strict tabular numerals, decisive Cobalt/Emerald/Vermilion data semantics, and calm editorial clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/index.html loads relative ./assets/... bundles with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as font-display, font-sans, and font-mono.
  - Apply font-variant-numeric: tabular-nums on every currency figure, share count, valuation cap, multiple, and ownership percentage.
  - Store all variable-driven startup copy, founder allocations, default SAFE tranches, priced round assumptions, and scenario presets in a single src/content.ts file so changing BRAND, COMPANY_NAME, FOUNDER_PAIR, PRIMARY_ROUND, or CURRENCY updates the entire app consistently.
  - Implement deterministic financial calculation functions in src/lib/equityEngine.ts covering Pre-Money SAFE conversion, Post-Money SAFE conversion, valuation cap vs. discount price selection, iterative option pool shuffle solver (pre-money vs. post-money pool creation), Series A/B share issuance, and exit proceeds liquidation waterfall (1x/1.5x/2x non-participating and participating with cap).
  - Persist active model edits in localStorage under a key derived from [BRAND] with a one-click Reset to Default action, and implement working client-side Blob downloads for CSV cap table export and Markdown term-sheet export plus Copy to Clipboard feedback.
  - Use semantic <button> elements or href="#" (preventDefault) for interactive tabs, scenario presets, and modal triggers; never output bare href="./" links.

## Variables
- [BRAND] — Workbench product name (default: "LedgerGrid"). Displayed in the Swiss top ledger bar, title tag, and export headers
- [COMPANY_NAME] — Modeled startup company name (default: "Kestrel Compute Inc."). Shown as the active cap table entity and in exported CSV/Markdown files
- [FOUNDER_PAIR] — Co-founder names (default: "Nadia Okafor & Owen Lind"). Split into the initial common stock ledger rows
- [PRIMARY_ROUND] — Featured priced round label (default: "Series A"). Primary priced round highlighted in the dilution workbench
- [CURRENCY] — Reporting currency code (default: "USD"). Three-letter currency code such as USD, EUR, or GBP used to format amounts
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cap-table-safe-dilution-modeler in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cap-table-safe-dilution-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cap-table-safe-dilution-modeler · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
