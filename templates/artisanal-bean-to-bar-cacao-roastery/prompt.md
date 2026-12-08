# Artisanal Bean-to-Bar Cacao Roastery

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A real-photo single-origin bean-to-bar cacao roastery & craft chocolate showcase for [BRAND] in [CITY] ('[CRAFT_NOTE]', '[HARVEST_BADGE]'). Pairs 4 sumptuous real studio photographs with an interactive 4-Origin Cacao Terroir Radar SVG, a live Roast & Stone-Conching Percentage Lab, and a client-side Custom 4-Bar Tasting Flight Builder.

- Audience: Fine-food connoisseurs, specialty coffee & wine collectors, luxury corporate gift buyers, and independent culinary ateliers.
- Goal: Elevate single-origin cacao to the sensory stature of grand-cru wine — letting visitors explore micro-lot terroir notes, tune roast/conching chemistry, and curate a personalized 4-bar tasting box.
- Tone: Sensory culinary editorial — dark obsidian gloss, warm terracotta cacao-husk tactility, unhurried botanical curiosity, and transparent direct-trade sourcing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/946dd550-2f07-459b-ad88-386c106dbbe8/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Persist the user's Custom 4-Bar Tasting Flight Box selections and tasting-note preferences cleanly in localStorage with zero backend requests.

## Variables
- [BRAND] — Bean-to-bar cacao roastery name (default: "Solis & Cacao"). Invented single-origin chocolate maker name
- [BRAND_SLUG] — Lowercase domain handle (default: "solisandcacao"). Used in roastery contact email
- [CITY] — Roastery city (default: "Portland & Lisbon"). Craft roastery home city
- [CRAFT_NOTE] — Core ingredients & grinding proof (default: "Cacao & Unrefined Cane Only · 68h Granite Stone-Ground"). Hero craft subtitle
- [HARVEST_BADGE] — Active micro-lot harvest badge (default: "Micro-Lot #14 · Small-Batch Direct Trade"). Scarcity release badge without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisanal-bean-to-bar-cacao-roastery in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisanal-bean-to-bar-cacao-roastery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisanal-bean-to-bar-cacao-roastery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
