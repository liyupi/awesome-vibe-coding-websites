# Browser CSV Pivot Analytics Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss zero-upload in-browser CSV pivot table & analytics workbench ([BRAND], default dataset '[DATASET_DEFAULT]', '[PRIVACY_BADGE]', '[EXPORT_SPEC]'). Parses preloaded, pasted, or uploaded local CSV files client-side, builds multi-dimensional SUM/AVG/COUNT/P95 pivot tables with conditional heatmap shading and row/column totals, renders synchronized breakdown SVG charts, and exports pivoted CSV & Markdown tables in one click.

- Audience: Founders, product analysts, RevOps leads, finance operators, and engineers doing fast ad-hoc CSV slicing without uploading private data.
- Goal: Turn messy raw CSV rows into an executive-ready heatmapped pivot table and clean Markdown summary in 5 seconds inside the browser.
- Tone: Swiss tabular accounting clarity — razor-sharp hairline borders, right-aligned tabular monospace numbers, gentle cobalt heatmaps, and zero bloated BI chrome.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement a genuine client-side CSV parser & pivot engine (`src/lib/pivotEngine.ts`) handling quoted commas, automatic categorical vs numeric column detection, true `SUM / AVG / COUNT / MIN / MAX / P95` aggregation, row & column grand totals, sorting by row label or total, and instant `.csv` Blob download + aligned Markdown pipe-table copy.
  - Preload 3 realistic 60–120 row datasets using calendar-year-free periods (`Q1`–`Q4`, `North America / EMEA / APAC`, `Starter / Pro / Enterprise`, `Compute / Storage / Egress`) and persist custom saved pivot views in localStorage.

## Variables
- [BRAND] — CSV pivot workbench brand (default: "PivotLedger"). Invented Swiss analytics console
- [BRAND_SLUG] — Lowercase domain handle (default: "pivotledger"). Used in exported CSV filename
- [DATASET_DEFAULT] — Initial sample dataset name (default: "SaaS Revenue & Cohort Ledger (96 rows)"). Preloaded interactive dataset
- [PRIVACY_BADGE] — Local processing trust pill (default: "Browser-Local Engine · Zero Cloud Upload"). Top privacy badge
- [EXPORT_SPEC] — Export capability pill (default: "CSV Download · Copy Markdown Table"). Toolbar action summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-csv-pivot-analytics-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-csv-pivot-analytics-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-csv-pivot-analytics-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
