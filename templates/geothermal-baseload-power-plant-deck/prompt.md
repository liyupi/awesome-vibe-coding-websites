# Geothermal Baseload Power Plant Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 enhanced geothermal baseload power pitch deck for [BRAND] ('[ROUND_BADGE]', '[TECH_THESIS]', '[HERO_METRIC]'). Combines deep-earth geological engineering diagrams with an interactive Well-Depth Thermal Explorer and live AI Data-Center PPA LCOE Financial Simulator.

- Audience: Climate infrastructure funds, hyperscale data-center power buyers, project finance banks, and deep-tech Series B investors.
- Goal: Prove that next-generation directional drilling and binary closed-loop geothermal delivers firm, zero-carbon 24/7 baseload electricity directly beneath grid-constrained AI data-center corridors at competitive LCOE.
- Tone: Industrial earth-energy monograph — authoritative dark basalt engineering precision, glowing magma-thermal focal points, and bankable project-finance rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build all geological cross-sections, subsurface well schematics, duck-curve charts, and financial bars with crisp deterministic inline SVG (zero external image or CDN dependencies).
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides cleanly at 16:9 landscape with break-after: page.

## Variables
- [BRAND] — Geothermal energy company name (default: "CalderaCore Energy"). Invented deep-tech geothermal brand
- [BRAND_SLUG] — Lowercase domain handle (default: "calderacore"). Used in IR email address
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $125M Baseload Expansion"). Confidential deck badge
- [TECH_THESIS] — Core drilling & loop thesis (default: "5.2 km Super-Hot Rock Closed-Loop · 97% Capacity Factor"). Hero technical subtitle
- [HERO_METRIC] — Lead LCOE & contracted MW (default: "$44/MWh Levelized Cost · 380 MW Data-Center PPAs"). Hero commercial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/geothermal-baseload-power-plant-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/geothermal-baseload-power-plant-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/geothermal-baseload-power-plant-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
