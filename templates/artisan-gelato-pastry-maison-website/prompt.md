# Artisan Gelato Pastry Maison Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sunlit Milanese artisanal gelato and pastry maison DTC website crafted in an Alabaster Sculptural aesthetic. It combines bespoke macro culinary photography, an interactive 4- or 6-flavor seasonal box builder with live calorie and allergen breakdowns, a regional ingredient provenance dossier, a slide-out tasting bag drawer, and a tasting salon table reservation flow.

- Audience: Design-conscious culinary buyers, neighborhood regulars, gourmet gift shoppers, and travelers booking an afternoon gelato and pastry tasting salon.
- Goal: Convert visitors into seasonal tasting-box orders and salon seating reservations while conveying small-batch ingredient provenance and sculptural luxury craft.
- Tone: Warm, sensory, unhurried, and tactile—like a curated Milanese design gallery crossed with a morning pastry counter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve under any subdirectory.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and map them to font-serif, font-sans, and font-mono in tailwind.config.ts.
  - Centralize all brand copy, flavors, nutrition/allergen metadata, provenance entries, salon slots, FAQs, and local image paths in src/content.ts.
  - Persist tasting-bag items and the latest salon booking receipt in localStorage under a key derived from [BRAND], pre-seeded cleanly with zero empty-state failures.

## Variables
- [BRAND] — Maison name (default: "Casa Soralto"). Fictional artisanal gelato and pastry house name
- [CITY] — City and neighborhood (default: "Brera District, Milan"). Location shown in header meta, hero stamp, and salon footer
- [TAGLINE] — Hero editorial subtitle (default: "Small-batch pozzetti gelato and warm morning viennoiserie sculpted from single-orchard Italian harvests."). 1–2 concise sentences
- [FOUNDER] — Head pastry maestro (default: "Lorenzo Ferretti"). Fictional head chef credited in the craft manifesto
- [PRIMARY_CTA] — Primary hero button label (default: "Build a Seasonal Box"). Scrolls to the interactive flavor box configurator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-gelato-pastry-maison-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-gelato-pastry-maison-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-gelato-pastry-maison-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
