# Precision Agrivoltaic Solar Farm Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A viewport-locked 16:9 interactive agrivoltaics climate-infrastructure pitch deck ([BRAND], land efficiency '[LAND_EFF]', water savings '[WATER_SAVE]', stilt clearance '[CANOPY_HEIGHT]', target raise '[FUND_TARGET]'). Pairs sunlit botanical limestone and deep olive-canopy slides with an interactive solar-tilt microclimate SVG and live dual-yield per-hectare calculator.

- Audience: Climate infrastructure funds, agricultural land trusts, utility PPA buyers, and family offices investing in dual-use renewable energy.
- Goal: Prove that elevated bifacial solar canopies multiply per-hectare farm revenue while shielding specialty crops from extreme heatwaves and drought.
- Tone: Botanical Swiss engineering monograph — sunlit warm limestone paper, deep olive orchard canopy chapters, photovoltaic amber gold rays, and water-saving teal telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a viewport-locked 16:9 presentation engine at 1440x900 desktop (zero clipping or inner scrollbars) with responsive stacked presentation cards at 390x844 mobile, supporting ArrowLeft/ArrowRight, Space, G (9-slide overview grid), N (speaker notes drawer), F (fullscreen), and clickable progress pips.
  - Craft all engineering schematics in deterministic precision SVG: interactive sun-angle & bifacial solar tracker microclimate cross-section, dual-yield hectare economics chart, 4.2m tractor clearance elevation, and seasonal cooling curve.

## Variables
- [BRAND] — Agrivoltaic developer name (default: "HelioGrove"). Invented solar-agriculture infrastructure brand
- [LAND_EFF] — Combined land productivity metric (default: "164% Land Equivalent Ratio"). Combined crop + energy productivity gain
- [WATER_SAVE] — Irrigation evaporation reduction (default: "-28% Irrigation Water"). Microclimate moisture savings metric
- [CANOPY_HEIGHT] — Elevated solar structure clearance (default: "4.2 m Tractor Clearance"). Allows full farm equipment passage
- [FUND_TARGET] — Financing target label (default: "$42M Project Equity"). Displayed on closing syndicate slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/precision-agrivoltaic-solar-farm-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/precision-agrivoltaic-solar-farm-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/precision-agrivoltaic-solar-farm-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
