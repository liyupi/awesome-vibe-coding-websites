# Desert Thermal Bathhouse Retreat Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo architectural desert thermal bathhouse & sanctuary retreat investor deck for [BRAND] ('[ROUND_BADGE]', '[SITE_NOTE]', '[HERO_METRIC]'). Pairs 4 monolithic rammed-earth architectural plates with an interactive 5-Vessel Hydro-Circuit Masterplan SVG and live Sanctuary ADR/Day-Pass RevPAR Simulator.

- Audience: Hospitality private equity funds, architectural real-estate family offices, ultra-luxury wellness operators, and resort development partners.
- Goal: Convey breathtaking earth-carved architectural permanence alongside bankable ultra-luxury suite ADR, high-margin thermal day-pass memberships, and resilient off-peak occupancy economics.
- Tone: Architectural monograph quietude — warm mineral limestone, canyon shadow poise, and disciplined hospitality real-estate underwriting.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real architectural photography plates from https://media.vibefather.ai/assets/0b993ebd-4da9-4547-b5ce-8e8cd808179d/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Thermal bathhouse sanctuary name (default: "Solara Mesa Baths"). Invented desert architectural sanctuary name
- [BRAND_SLUG] — Lowercase domain handle (default: "solaramesa"). Used in investor contact email
- [ROUND_BADGE] — Investment memo eyebrow (default: "Sanctuary Equity · $34M Flagship"). Confidential development round badge
- [SITE_NOTE] — Site geology & pavilion key count (default: "120-Acre Natural Thermal Spring · 28 Desert Pavilions"). Hero site subtitle
- [HERO_METRIC] — Lead ADR & IRR metric (default: "$1,390 Target ADR · 23.8% Project IRR"). Hero financial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/desert-thermal-bathhouse-retreat-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/desert-thermal-bathhouse-retreat-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/desert-thermal-bathhouse-retreat-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
