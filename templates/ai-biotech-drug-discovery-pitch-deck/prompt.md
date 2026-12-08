# AI Biotech Drug Discovery Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive investor deck for [BRAND] presenting its generative therapeutics platform [ENGINE_NAME] ([HERO_METRIC]). Built for scientific rigor and crisp visual legibility in light clinical mode, featuring live molecular docking interactivity, clinical stage-gate exploration, and a real-time IND capital-efficiency simulator alongside complete presentation ergonomics.

- Audience: Life-sciences venture partners, pharma BD executives, and computational biology institutional investors.
- Goal: Communicate breakthrough wet-lab validation, pipeline breadth, and capital efficiency with interactive scientific proof instead of static bullets.
- Tone: Clinical precision — serene, evidence-driven, peer-reviewed clarity with unmistakable bio-teal and indigo authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/instrument-serif (400), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Keep all slide narratives, candidate molecule docking metrics, 5-program pipeline records, IND model defaults, and speaker notes inside src/content.ts keyed off [BRAND], [BRAND_SLUG], [ENGINE_NAME], [ROUND_LABEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css that hides UI toolbars, modals, and speaker notes and renders all 10 slides at exact 16:9 landscape page proportions with break-after: page

## Variables
- [BRAND] — Biotech company name (default: "HelixFold Bio"). Invented AI drug discovery brand
- [BRAND_SLUG] — Lowercase domain handle (default: "helixfold"). Used in contact email
- [ENGINE_NAME] — Proprietary AI engine name (default: "FoldCraft-3 Co-Design Engine"). Computational discovery platform name
- [ROUND_LABEL] — Funding stage eyebrow (default: "Series A · Computational Therapeutics"). Confidential deck badge
- [HERO_METRIC] — Lead speed proof claim (default: "3.9x Faster Hit-to-IND"). Headline proof metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-biotech-drug-discovery-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-biotech-drug-discovery-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-biotech-drug-discovery-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
