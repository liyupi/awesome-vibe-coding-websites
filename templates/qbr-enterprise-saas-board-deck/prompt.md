# QBR Enterprise SaaS Board Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive enterprise SaaS Quarterly Business Review and board presentation deck for [BRAND], alternating boardroom obsidian dark slides and crisp Swiss architectural white slides, complete with keyboard/swipe navigation, slide overview grid, speaker notes + live timer, interactive NRR cohort heatmap, live ARR scenario sliders, regional pipeline waterfall, customer health scatter matrix, and clean one-slide-per-page print-to-PDF.

- Audience: B2B SaaS founders, CFOs, VP of Finance, Revenue Operations, and Customer Success executives presenting quarterly performance to boards and enterprise stakeholders.
- Goal: Deliver an authoritative, boardroom-ready interactive deck that presents KPIs with Swiss visual discipline while enabling live scenario modeling and instant clean PDF handouts.
- Tone: Authoritative, disciplined, data-first Swiss boardroom minimalism with precision dark SaaS polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds resolve cleanly on any subpath with no source maps.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource/jetbrains-mono in src/main.tsx; enforce font-variant-numeric: tabular-nums on all financial KPIs, chart axes, heatmaps, and tables.
  - Store all 12 slides' structured copy, KPI figures, regional waterfall numbers, NRR cohort matrices, 12 fictional enterprise accounts, risk register items, budget splits, and speaker notes in src/content.ts so every number can be updated in one place.
  - Support hash deep-linking (#/slide/1 through #/slide/12) while always defaulting cleanly to Slide 1 on initial load without a hash.
  - Include a dedicated @media print stylesheet in src/index.css with @page { size: 16in 9in landscape; margin: 0; } that hides all interactive chrome and renders all 12 slides cleanly one-per-page with preserved dark/light print-color-adjust: exact fidelity.

## Variables
- [BRAND] — SaaS company name (default: "StrataMetric"). Fictional B2B SaaS company presenting its quarterly business review and board update.
- [DECK_TITLE] — Presentation title (default: "Quarterly Business Review & Board Briefing"). Main headline displayed on Slide 01 and inside the slide footer header strip.
- [FISCAL_PERIOD] — Relative fiscal label (default: "Quarter 4 · Year 3"). Relative quarter and operating year label (never use calendar years like 2025 or 2026).
- [PRESENTER] — Presenter name and title (default: "Elena Vance, Chief Executive Officer"). Executive presenter credit displayed on the cover and closing governance slide.
- [HEADLINE_ARR] — Ending ARR figure (default: "$84.6M"). Top-line ARR metric anchored on the cover slide and executive scorecard.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/qbr-enterprise-saas-board-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/qbr-enterprise-saas-board-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/qbr-enterprise-saas-board-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
