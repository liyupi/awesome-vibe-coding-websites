# Direct Air Carbon Mineralization Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 climate deep-tech Series B deck for [BRAND] ('[ROUND_BADGE]', '[CDR_THESIS]', '[HERO_METRIC]'). Pairs crisp geological carbon-mineralization schematics with an interactive $/tCO2 Scale Cost Curve Explorer SVG and live Corporate CDR Offtake & 45Q IRR Financial Simulator.

- Audience: Climate infrastructure funds, corporate net-zero CDR buyers, sovereign transition lenders, and deep-tech Series B investors.
- Goal: Demonstrate verifiable 10,000-year geological permanence with bankable FOAK-to-NOAK $/tonne cost compression and multi-year corporate carbon-removal offtakes.
- Tone: Geological engineering monograph — crisp calcite alabaster clarity, deep volcanic basalt poise, copper thermal kiln accents, and bankable project-finance rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/instrument-serif (400), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build all basalt subsurface injection diagrams, direct-air contactor airflow loops, FOAK-to-NOAK $/tCO2 cost-down curves, and CDR IRR waterfalls in crisp deterministic inline SVG.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Carbon mineralization company name (default: "LithoLock Carbon"). Invented permanent CDR company name
- [BRAND_SLUG] — Lowercase domain handle (default: "litholock"). Used in investor contact email
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $74M Commercial Module"). Confidential deck badge
- [CDR_THESIS] — Core capture & storage chemistry (default: "Electric Sorbent Capture + Deep Basalt Mineralization"). Hero technical subtitle
- [HERO_METRIC] — Lead NOAK cost & pre-sold tonnes (default: "$138/t Target NOAK · 140 kt Signed CDR Offtakes"). Hero commercial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/direct-air-carbon-mineralization-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/direct-air-carbon-mineralization-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/direct-air-carbon-mineralization-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
