# Fintech Cross Border Payments Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive investor deck for [BRAND], an institutional B2B cross-border settlement network powered by [RAIL_NAME] delivering '[HERO_METRIC]'. Pairs Swiss banking authority with three live interactive slides (Global FX Corridor Simulator, Clickable Compliance & Liquidity Architecture, Live Take-Rate GMV Calculator) and full keyboard/PDF deck ergonomics.

- Audience: Fintech venture partners, institutional banking executives, and global CFOs evaluating payment-rail unit economics and regulatory moats.
- Goal: Let investors test live FX spread savings across major corridors and model enterprise TPV revenue directly inside the presentation.
- Tone: Swiss institutional clarity — crisp tabular numbers, serene forest-and-gold authority, zero hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Keep all slide copy, 6-currency FX corridor tables, liquidity architecture details, revenue calculator defaults, and speaker notes in src/content.ts keyed off [BRAND], [BRAND_SLUG], [RAIL_NAME], [ROUND_LABEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive bars/modals/notes and printing all 10 slides at exact 16:9 landscape proportions with break-after: page

## Variables
- [BRAND] — Fintech company name (default: "MeridianRail"). Invented cross-border fintech brand
- [BRAND_SLUG] — Lowercase domain handle (default: "meridianrail"). Used in contact email and API snippets
- [RAIL_NAME] — Core settlement engine name (default: "Meridian NetCore Engine"). Clearing engine featured on architecture slide
- [ROUND_LABEL] — Funding stage eyebrow (default: "Series B · Cross-Border Treasury"). Confidential deck badge
- [HERO_METRIC] — Lead settlement speed proof (default: "14s Settlement at 18 bps Spread"). Headline anchor proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fintech-cross-border-payments-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fintech-cross-border-payments-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fintech-cross-border-payments-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
