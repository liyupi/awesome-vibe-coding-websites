# Enterprise Data Lakehouse Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive Series B investor deck for [BRAND], presenting [ENGINE_NAME] delivering '[HERO_METRIC]'. Combines high-contrast data-engineering architecture clarity with three live interactive modules (Query Latency & Scan-Cost Simulator, Clickable Decoupled Lakehouse Diagram, Warehouse Migration TCO Calculator) plus complete keyboard/PDF presentation ergonomics.

- Audience: Enterprise infrastructure VCs, Chief Data Officers, and platform engineering executives evaluating open-table lakehouse economics.
- Goal: Prove why decoupled zero-copy open-table compute breaks cloud warehouse lock-in and cuts analytical spend by over 60%.
- Tone: Systems-engineering authority — crisp tabular benchmarks, disciplined carbon-and-tangerine contrast, zero fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Centralize all 10 slides, 10TB/100TB/500TB query benchmarks, 4-layer architecture details, TCO calculator defaults, and speaker notes inside src/content.ts keyed off [BRAND], [BRAND_SLUG], [ENGINE_NAME], [ROUND_LABEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive UI bars/modals/notes and rendering all 10 slides at exact 16:9 landscape dimensions with break-after: page

## Variables
- [BRAND] — Data platform company name (default: "StrataLake"). Invented data lakehouse brand
- [BRAND_SLUG] — Lowercase domain handle (default: "stratalake"). Used in contact email and SQL CLI snippet
- [ENGINE_NAME] — Query engine core name (default: "StrataVec Rust Execution Engine"). Flagship execution engine name
- [ROUND_LABEL] — Funding stage eyebrow (default: "Series B · Open-Table Data Infrastructure"). Confidential deck badge
- [HERO_METRIC] — Lead benchmark proof (default: "5.8x Faster BI Queries · 64% Lower TCO"). Anchor metric on cover slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/enterprise-data-lakehouse-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/enterprise-data-lakehouse-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/enterprise-data-lakehouse-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
