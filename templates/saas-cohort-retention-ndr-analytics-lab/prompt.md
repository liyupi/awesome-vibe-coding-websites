# SaaS Cohort Retention NDR Analytics Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss SaaS CFO cohort retention & Net Dollar Retention (NDR) analytics workbench for [BRAND] ('[COMPANY_BADGE]', '[PERIOD_LABEL]'). Visualizes 12-month triangular retention heatmaps, ARR expansion/contraction bridges, and live LTV:CAC sensitivity modeling with CSV and Markdown board-packet export.

- Audience: SaaS CEOs, VPs of Finance/CFOs, RevOps directors, and venture investors benchmarking B2B subscription durability.
- Goal: Reveal exactly where net retention expands above 120% or leaks via early onboarding churn — turning raw cohort tables into board-ready strategic clarity in seconds.
- Tone: Daylight Swiss financial precision — ultra-legible tabular numerals, restrained semantic color heatmaps, and authoritative SaaS metric rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Keep all 4 segment cohort datasets (All Segments, Enterprise, Mid-Market, Self-Serve PLG), ARR waterfall calculations, LTV:CAC sensitivity math, and CSV/Markdown generators 100% deterministic client-side TypeScript.

## Variables
- [BRAND] — SaaS cohort analytics brand name (default: "CohortLedger"). Invented SaaS finance analytics brand
- [COMPANY_BADGE] — Sample workspace ARR summary pill (default: "B2B CLOUD SAAS · $14.2M ARR"). Workspace summary badge in header
- [PERIOD_LABEL] — Cohort window label (no calendar years) (default: "COHORTS C01–C12 · 12-MONTH WINDOW"). Timeframe pill without years
- [DEFAULT_SEGMENT] — Initial active customer segment (default: "All Segments"). Default filter segment
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/saas-cohort-retention-ndr-analytics-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/saas-cohort-retention-ndr-analytics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/saas-cohort-retention-ndr-analytics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
