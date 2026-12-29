# Startup Year in Review Investor Memo

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An executive-grade interactive annual shareholder and investor memo website for [BRAND] ([SERIES_STAGE]). Built in a crisp Swiss editorial grid with frosted daylight glass cards, it pairs interactive SVG and Canvas financial visualizations (ARR trajectory with Base vs Stretch scenario toggle, Net Dollar Retention waterfall, cohort retention heatmap, and live runway sensitivity calculator) with a Q1-Q4 product shipping timeline, department gratitude wall, next-cycle strategic roadmap, JSON data export, and a publication-grade @media print PDF board packet stylesheet—all driven by a single src/content.ts file.

- Audience: Venture capital partners, board directors, institutional shareholders, and B2B SaaS founders preparing an annual cycle review.
- Goal: Deliver transparent financial proof, product shipping momentum, capital efficiency discipline, and next-cycle conviction in both an interactive browser briefing and a crisp printable board packet PDF.
- Tone: Composed, analytical, Swiss-editorial, candid, and grounded in verifiable operational numbers rather than promotional hype.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so the static bundle runs from any subpath without source maps.
  - Import @fontsource/instrument-serif/400.css, @fontsource/ibm-plex-sans (400/500/600/700), and @fontsource/ibm-plex-mono (400/500/600) in src/main.tsx so all fonts are self-hosted.
  - Centralize 100% of company copy, financial datasets, Base/Stretch projections, cohort matrices, Q1-Q4 releases, gratitude dispatches, and roadmap milestones in a single strictly typed src/content.ts file for 5-minute content swapping.
  - Persist user scenario selection (Base vs Stretch), bookmarked sections, private investor diligence notes, and milestone endorsements in localStorage under a namespace derived from BRAND.
  - Include a dedicated print.css / @media print section inside src/index.css formatting the full memo as a clean US Letter / A4 executive board packet with hidden navigation chrome and break-inside: avoid on charts and cards.

## Variables
- [BRAND] — Company name (default: "Vanguard Metrics"). Fictional B2B SaaS company publishing the annual shareholder memo.
- [SERIES_STAGE] — Funding stage & document subtitle (default: "Series B · Annual Shareholder Memorandum"). Short masthead label describing funding stage and report type, without calendar years.
- [HQ_CITY] — Headquarters locations (default: "Zurich & Boston"). One or two operating hubs shown in the memo header and confidentiality footer.
- [FOUNDER_NAME] — CEO / Founder full name (default: "Elena Lindholm"). Invented executive name for the shareholder letter signature.
- [CFO_NAME] — CFO / Finance Lead full name (default: "Marcus Okafor"). Invented finance lead co-signing the capital efficiency attestation.
- [PRIMARY_METRIC_HEADLINE] — Headline metric callout (default: "$28.4M Ending ARR · 134% Net Dollar Retention"). One concise topline figure displayed in the executive cover strip.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/startup-year-in-review-investor-memo in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/startup-year-in-review-investor-memo?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/startup-year-in-review-investor-memo · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
