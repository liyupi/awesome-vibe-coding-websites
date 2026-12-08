# Specialty Fragrance Maison Launch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo haute parfumerie launch and retail expansion deck for [BRAND] ([ORIGIN_CITY], [ROUND_LABEL], '[HERO_METRIC]'). Combines 4 cohesive editorial fragrance photographs with an interactive Olfactory Pyramid Explorer, live Omnichannel Gross Margin Simulator, and complete keyboard/PDF ergonomics.

- Audience: Consumer luxury venture funds, department-store fragrance buyers, and retail real-estate partners.
- Goal: Establish unmistakable maison prestige while giving buyers and investors interactive proof of botanical formulation craftsmanship and 80%+ luxury unit economics.
- Tone: Gallery parfumerie — tactile limestone, glowing amber resin, quiet authority, zero loud promotional tropes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/291b00e6-81d5-4950-beb5-a30ad99e5d8e/ into public/images/ and reference them via ./images/... relative paths
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive UI bars/modals/notes and outputting all 10 slides at exact 16:9 landscape dimensions with break-after: page

## Variables
- [BRAND] — Perfume house name (default: "Maison Solis"). Invented haute parfumerie brand
- [BRAND_SLUG] — Lowercase domain handle (default: "maisonsolis"). Used in contact email
- [ORIGIN_CITY] — Atelier origin line (default: "Grasse & Milan"). Crafting heritage subtitle
- [ROUND_LABEL] — Deck stage eyebrow (default: "Series A · Botanical Haute Parfumerie"). Confidential deck badge
- [HERO_METRIC] — Lead unit-economics proof (default: "82% DTC Margin · 2.9x Repeat LTV"). Anchor proof on cover slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/specialty-fragrance-maison-launch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/specialty-fragrance-maison-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/specialty-fragrance-maison-launch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
