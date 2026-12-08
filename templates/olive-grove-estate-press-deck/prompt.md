# Olive Grove Estate Press Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo Mediterranean architectural olive grove & cold-press estate investment deck for [BRAND] at [ESTATE_REGION] ([ROUND_BADGE], '[HERO_METRIC]'). Pairs 4 sunlit architectural & culinary photography plates with an interactive 5-Parcel Terroir Map SVG and live Harvest Yield & Hospitality Simulator.

- Audience: Hospitality & regenerative farmland private equity, specialty culinary investors, and luxury agriturismo developers.
- Goal: Convey sunlit Mediterranean architectural permanence alongside disciplined agricultural yield, high-polyphenol DTC pricing power, and hospitality cashflow.
- Tone: Sunlit Mediterranean monograph — tactile travertine restraint, emerald vitality, institutional underwriting clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/9d161473-51d9-4b2e-939a-d073425151fa/ into public/images/ and reference via relative ./images/... paths so every slide displays crisp local photography.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and outputting all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Olive estate brand name (default: "Tenuta Olea"). Invented Mediterranean estate name
- [BRAND_SLUG] — Lowercase domain handle (default: "tenutaolea"). Used in investor contact email
- [ESTATE_REGION] — Hillside elevation & terroir (default: "Coastal Limestone Hills · 380m"). Fictional Mediterranean location badge
- [ROUND_BADGE] — Investment memo eyebrow (default: "Estate Equity · Culinary & Hospitality"). Top deck eyebrow
- [HERO_METRIC] — Lead quality & margin metric (default: "710 mg/kg Polyphenols · 76% DTC Margin"). Hero proof metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/olive-grove-estate-press-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/olive-grove-estate-press-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/olive-grove-estate-press-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
