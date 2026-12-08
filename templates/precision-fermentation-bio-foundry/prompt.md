# Precision Fermentation Bio-Foundry

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 warm laboratory-monograph precision fermentation bio-foundry pitch deck for [BRAND] ('[TITER_SPEC]', '[RAISE_BADGE]', '[TANK_METRIC]'). Features an interactive Bioreactor Titer & Tank-Scale Cost Parity Curve SVG, an orthographic sterile fermenter cutaway, and a live Commercial Offtake & Foundry EBITDA Modeler.

- Audience: Climate biotech funds, global dairy/confectionery ingredient buyers, industrial bioprocess financiers, and bio-engineering partners.
- Goal: Prove mathematically how high-titer secreted yeast expression and retrofit 100kL industrial tanks cross commercial $/kg parity with conventional agriculture.
- Tone: Warm scientific monograph clarity — unbleached agar ivory, stainless bioprocess ink, amber yeast warmth, and grounded chemical-engineering economics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Precision fermentation company name (default: "ZymCraft Bio"). Invented biomanufacturing startup
- [BRAND_SLUG] — Lowercase domain handle (default: "zymcraftbio"). Used in partner contact email
- [TITER_SPEC] — Core strain titer & LCA badge (default: "48 g/L Secreted Protein · -91% Water Footprint"). Cover telemetry line
- [RAISE_BADGE] — Capital raise pill (default: "Series B Bioprocess Brief · $38M"). Header badge without years
- [TANK_METRIC] — Commercial tank parity metric (default: "100 kL Retrofit Vessels · $7.90/kg COGS"). Core scale benchmark
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/precision-fermentation-bio-foundry in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/precision-fermentation-bio-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/precision-fermentation-bio-foundry · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
