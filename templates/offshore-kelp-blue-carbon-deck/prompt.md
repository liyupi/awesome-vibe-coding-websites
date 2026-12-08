# Offshore Kelp Blue-Carbon Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 hydrographic-chart offshore kelp blue-carbon farm pitch deck for [BRAND] ('[OCEAN_SITE]', '[RAISE_BADGE]', '[YIELD_METRIC]'). Pairs alternating Deep Atlantic Abyss and Nautical Ivory Paper slides with an interactive Bathymetric Nutrient-Upwelling SVG Explorer, a submerged tension-leg array diagram, and a live Dual-Revenue Carbon Credit & Biostimulant IRR Modeler.

- Audience: Climate infrastructure investors, maritime project financiers, corporate CDR buyers, and sustainable agriculture partners.
- Goal: Demonstrate how automated offshore kelp arrays powered by wave-driven deep-water nutrient upwelling achieve scalable, verifiable blue-carbon removal plus high-margin biostimulant revenue.
- Tone: Hydrographic survey monograph — crisp bathymetric contour lines, maritime brass restraint, oceanic emerald clarity, and institutional unit economics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport strictly into a zero-overflow 16:9 presentation stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Offshore kelp climate company name (default: "PelagicFrond"). Invented marine blue-carbon company
- [BRAND_SLUG] — Lowercase domain handle (default: "pelagicfrond"). Used in investor contact email
- [OCEAN_SITE] — Offshore marine coordinates & depth (default: "Faroe–Shetland Shelf · 59°N · 320m Depth"). Cover nautical telemetry
- [RAISE_BADGE] — Capital raise badge (default: "Series A Climate Facility · $26M"). Cover pill without calendar years
- [YIELD_METRIC] — Headline biomass & carbon metric (default: "165 t/ha Wet Kelp · 42 tCO₂e / ha / Cycle"). Core agronomic output
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/offshore-kelp-blue-carbon-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/offshore-kelp-blue-carbon-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/offshore-kelp-blue-carbon-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
