# Geothermal Lithium Brine Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A viewport-locked 16:9 interactive geothermal direct lithium extraction pitch deck ([BRAND], recovery '[RECOVERY_RATE]', cycle time '[CYCLE_TIME]', purity '[PURITY_GRADE]', round '[ROUND_TARGET]'). Pairs sunlit salt-flat limestone paper and deep geothermal mineral-teal chapters with an interactive closed-loop brine schematic and live cost-per-ton LCE calculator.

- Audience: Climate infrastructure funds, battery supply-chain investors, mineral-rights partners, and industrial energy executives.
- Goal: Demonstrate how modular closed-loop geothermal extraction cuts lithium recovery from 18 months to hours with zero evaporation ponds.
- Tone: Mineral-science institutional monograph — bright limestone salt-flat grounds, deep geothermal teal accents, oxidized copper heat-exchanger highlights, and ultra-crisp Swiss tables.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a viewport-locked 16:9 slide engine at 1440x900 desktop (zero clipping or inner scrollbars) with responsive vertical slide cards at 390x844 mobile, supporting ArrowLeft/ArrowRight, Space, Home, End, touch swipe, G (10-slide thumbnail grid), N (speaker notes drawer + live presentation timer), F (fullscreen), and @media print one-slide-per-page landscape PDF export.
  - Draw all process schematics and charts in deterministic SVG: interactive 5-stage closed-loop geothermal brine flow diagram, DLE vs evaporation pond vs spodumene cost curve, purity assay ledger, and modular skid layout.

## Variables
- [BRAND] — Direct lithium extraction company name (default: "SalaraLith"). Invented clean-mineral extraction brand
- [RECOVERY_RATE] — Direct lithium recovery rate (default: "94.2% Direct Li Recovery"). Displayed on hero and schematic telemetry
- [CYCLE_TIME] — Extraction cycle advantage (default: "6 Hours vs 18 Months"). Speed contrast against solar evaporation ponds
- [PURITY_GRADE] — Battery-grade purity assay (default: "99.94% Battery Carbonate"). Highlighted on purity ledger slide
- [ROUND_TARGET] — Fundraising round label (default: "$58M Series B Equity"). Displayed on closing syndicate slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/geothermal-lithium-brine-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/geothermal-lithium-brine-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/geothermal-lithium-brine-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
