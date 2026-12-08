# Coastal Oyster Farm Pavilion Brand Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo regenerative coastal oyster farm & architectural tasting pavilion investor deck for [BRAND] ('[ROUND_BADGE]', '[MERROIR_NOTE]', '[HERO_METRIC]'). Pairs 4 atmospheric Atlantic mariculture plates with an interactive 4-Bay Salinity Merroir Flavor Explorer SVG and live Harvest + Tasting Room EBITDA Simulator.

- Audience: Blue-economy regenerative funds, specialty hospitality investors, fine-dining group partners, and coastal real-estate family offices.
- Goal: Fuse poetic cold-water coastal hospitality with high-margin, zero-feed shellfish aquaculture economics — showing how an on-farm tasting pavilion captures 4.5× higher revenue per oyster than commodity wholesale.
- Tone: Nordic-Atlantic coastal monograph — crisp salt-washed chalk daylight, deep tidal slate poise, and honest regenerative mariculture underwriting.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real coastal photography plates from https://media.vibefather.ai/assets/8164ed54-a00c-4470-8577-a72a5cf85ace/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Oyster farm & pavilion name (default: "Tidehaven Shellfish"). Invented coastal oyster farm & tasting house
- [BRAND_SLUG] — Lowercase domain handle (default: "tidehaven"). Used in investor contact email
- [ROUND_BADGE] — Financing round eyebrow (default: "Series A · $8.4M Mariculture & Tasting House"). Confidential deck badge
- [MERROIR_NOTE] — Salinity & tidal lease proof (default: "32 ppt Deep Cold-Water Tides · 100% Filter-Fed"). Hero craft subtitle
- [HERO_METRIC] — Lead harvest & pavilion EBITDA metric (default: "2.8M Harvest Capacity · 38% Tasting Room EBITDA"). Hero financial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/coastal-oyster-farm-pavilion-brand-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/coastal-oyster-farm-pavilion-brand-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/coastal-oyster-farm-pavilion-brand-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
