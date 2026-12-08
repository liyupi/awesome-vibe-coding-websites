# Vertical Hydroponic Greenhouse Farm Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo Nordic hybrid sunlit vertical hydroponic greenhouse pitch deck for [BRAND] ('[ROUND_BADGE]', '[AG_THESIS]', '[HERO_METRIC]'). Pairs 4 crisp architectural greenhouse plates with an interactive 4-Crop Yield Explorer SVG and live Glasshouse Module Unit-Economics Simulator.

- Audience: Climate infrastructure funds, sustainable agriculture VCs, grocery retail supply-chain partners, and project-finance lenders.
- Goal: Contrast failed dark warehouse LED farms against profitable sunlit glass-and-waste-heat hybrid greenhouses — proving 68% lower electricity draw, 95% water recycling, and bankable 4-wall unit economics.
- Tone: Luminous Nordic architectural monograph — crisp daylight clarity, vibrant chlorophyll emerald proof, warm cedar structure, and disciplined grocery unit-economics math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real greenhouse photography plates from https://media.vibefather.ai/assets/5bb6c7e2-e323-4edd-bc7d-87049dac54af/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/instrument-serif (400), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Hydroponic greenhouse company name (default: "VerdantGlass Farms"). Invented controlled-environment ag-tech brand
- [BRAND_SLUG] — Lowercase domain handle (default: "verdantglass"). Used in investor contact email
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $52M Hybrid Glasshouse Rollout"). Confidential deck badge
- [AG_THESIS] — Energy & harvest efficiency thesis (default: "Sunlit Hybrid Glasshouses · 95% Less Water · Zero Pesticides"). Hero technical tagline
- [HERO_METRIC] — Lead unit-economics proof (default: "32% Module EBITDA · 2.8-Year CapEx Payback"). Hero financial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vertical-hydroponic-greenhouse-farm-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vertical-hydroponic-greenhouse-farm-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vertical-hydroponic-greenhouse-farm-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
