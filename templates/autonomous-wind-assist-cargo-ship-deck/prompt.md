# Autonomous Wind-Assist Cargo Ship Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 maritime climate-tech Series B investor deck for [BRAND] ('[ROUND_BADGE]', '[VESSEL_SPEC]', '[HERO_METRIC]'). Pairs crisp naval-architecture hydrographic diagrams with an interactive Transoceanic Wind-Route Fuel Simulator and live Charter EU ETS Project IRR Calculator.

- Audience: Maritime infrastructure funds, climate Series B VCs, global commodity charterers, green shipping lenders, and naval fleet operators.
- Goal: Demonstrate how autonomous folding composite wing-sails paired with AI weather-routing cut ocean bunker burn by 40–55% immediately — paying back retrofit or newbuild CapEx in under 4 years under tightening EU ETS & IMO carbon rules.
- Tone: Nautical hydrographic monograph — crisp ivory Admiralty chart clarity, deep ocean navy authority, vermilion buoy callouts, and bankable shipping charter economics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/instrument-serif (400), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build all hydrographic ocean-corridor charts, 3-wing rigid-foil cargo vessel orthographic hull profiles, aerodynamic polar plots, and EU ETS cost waterfalls in crisp deterministic inline SVG.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Wind-assist maritime company name (default: "Borealis Sail"). Invented maritime climate-tech brand
- [BRAND_SLUG] — Lowercase domain handle (default: "borealissail"). Used in investor contact email
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $72M Maritime Decarbonization"). Confidential deck badge
- [VESSEL_SPEC] — Lead vessel wing-sail spec (default: "3 × 40m Folding Rigid Wing-Sails · 45% Avg Fuel Cut"). Hero engineering subtitle
- [HERO_METRIC] — Lead charter savings proof (default: "$3.4M Annual Fuel & Carbon Savings / Hull"). Hero commercial metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/autonomous-wind-assist-cargo-ship-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/autonomous-wind-assist-cargo-ship-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-wind-assist-cargo-ship-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
