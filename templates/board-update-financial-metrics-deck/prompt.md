# Board Update Financial Metrics Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Authoritative financial-monograph 12-slide 16:9 quarterly board meeting presentation for [BRAND], a fictional B2B SaaS company led by CEO [CEO_NAME] reporting [HEADLINE_ARR] ARR to its board of directors. Grounded in warm financial-ledger parchment (#F9F4EC), crisp ivory cards (#FFFDF9), deep carbon ink (#18181B), emerald growth gain (#146C43), burgundy variance (#9B2226), and muted brass rules (#B08D57) with Fraunces + DM Sans + tabular JetBrains Mono typography. Flows across 12 crisp 16:9 slides: (01) Board Packet Cover ([BRAND], Quarterly Board Review, [CEO_NAME], confidential mark, zero calendar years); (02) CEO Executive Memo (3 crisp Wins, 2 Misses, 1 Strategic Decision Needed); (03) Headline KPI Scorecard ([HEADLINE_ARR] Ending ARR, [NDR_PCT] Net Dollar Retention, 79.4% Gross Margin, 0.88x Burn Multiple, 34 Months Cash Runway); (04) Signature Interactive Slide — Live ARR Waterfall Bridge & Cash Runway Scenario Modeler (switch Bear / Base / Bull board scenarios or drag Net Dollar Retention 105%–135%, New Logo ARR $1.5M–$6.0M, and Monthly Net Burn $350K–$1.1M sliders to live-update an SVG ARR Waterfall Bridge chart — Starting ARR + New + Expansion - Contraction - Churn = Ending ARR — alongside dynamic Rule of 40 score and Cash Runway months); (05) Enterprise Cohort Retention Heatmap (pure SVG/table relative cohorts C1–C6 showing expansion over quarters); (06) Go-To-Market Pipeline & Sales Efficiency (Magic Number 1.14, 13-mo CAC Payback, Enterprise vs Mid-Market mix); (07) Gross Margin & Cloud Infrastructure Unit Economics; (08) Product & Engineering Delivery Highlights (3 shipped milestones + adoption %); (09) Organization & Hiring Plan by Function (R&D, GTM, G&A headcount bars); (10) Top Strategic Risks & Active Mitigations (Severity / Owner / Status ledger); (11) Capital Allocation & Next-Four-Quarter Operating Plan; (12) Board Discussion Prompts & Finance Desk ([FINANCE_EMAIL]) with Print-to-PDF button. Full presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, bottom progress bar, G overview grid, N speaker notes + live timer, F fullscreen, and @media print 16:9 landscape PDF export.

- Audience: B2B SaaS CEOs, CFOs, COOs, startup founders, and finance leads preparing board of directors packets.
- Goal: Replace dull spreadsheet screenshots with a publication-grade financial editorial board deck whose interactive ARR bridge and scenario modeler answer board 'what-if' questions live in the room.
- Tone: Crisp, candid, authoritative, understated — Financial Times editorial clarity meets institutional SaaS rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all 12 slides' financial tables, cohort matrices, ARR scenario formulas, and presenter speaker notes centralized in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with presenter chrome hidden.

## Variables
- [BRAND] — Company name (default: "Ledgerline Systems"). Fictional B2B SaaS company presenting to its board
- [CEO_NAME] — Presenter name & title (default: "Claire Okafor · CEO"). Fictional CEO or CFO presenter attribution
- [HEADLINE_ARR] — Ending ARR headline (default: "$28.4M ARR"). Headline recurring revenue figure
- [NDR_PCT] — Net dollar retention rate (default: "124% NDR"). Key SaaS net dollar retention figure
- [FINANCE_EMAIL] — Board packet desk email (default: "board@ledgerline.example"). Fictional board communications email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/board-update-financial-metrics-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/board-update-financial-metrics-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/board-update-financial-metrics-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
