# Green Hydrogen Steel Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 foundry-monograph green-hydrogen DRI & electric-arc steelmaking pitch deck for [BRAND] ('[MILL_SPEC]', '[RAISE_BADGE]', '[OFFTAKE_METRIC]'). Features an interactive Blast-Furnace vs H₂-DRI CO₂ Waterfall SVG, an orthographic hydrogen shaft-furnace cutaway, and a live Carbon-Border Tariff & Mill EBITDA Modeler.

- Audience: Infrastructure & climate equity funds, European automotive OEM steel buyers, sovereign green banks, and wind-turbine tower manufacturers.
- Goal: Demonstrate how co-locating green hydrogen electrolysis beside high-grade iron ore and hydro power turns 96% lower-carbon steel into a tariff-advantaged industrial compounder.
- Tone: Monumental Nordic industrial foundry clarity — dark crucible iron authority, molten amber accents, crisp metallurgical stoichiometry, and institutional finance rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Green steel mill name (default: "NordFerrum"). Invented zero-coal steelmaker
- [BRAND_SLUG] — Lowercase domain handle (default: "nordferrum"). Used in project finance email
- [MILL_SPEC] — Annual capacity & carbon intensity (default: "1.8 Mt/yr H₂-DRI + EAF · -96% Scope 1–2 CO₂"). Cover engineering telemetry
- [RAISE_BADGE] — Financing brief pill (default: "Project Finance Brief · €145M Series C"). Cover badge without calendar years
- [OFFTAKE_METRIC] — Contracted demand proof (default: "68% Multi-Year Auto & Rail Offtake Locked"). Key bankability signal
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/green-hydrogen-steel-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/green-hydrogen-steel-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/green-hydrogen-steel-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
