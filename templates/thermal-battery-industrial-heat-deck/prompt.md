# Thermal Battery Industrial Heat Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A viewport-locked 16:9 interactive industrial thermal energy storage pitch deck ([BRAND], core temperature '[PEAK_TEMP]', thermal efficiency '[ROUND_TRIP]', module size '[UNIT_MWH]', target round '[ROUND_TARGET]'). Alternates incandescent refractory charcoal and limestone daylight slides with an interactive SVG kiln core cutaway and live LCOH $/MMBtu factory calculator.

- Audience: Climate infrastructure funds, industrial decarbonization private equity, heavy manufacturing energy directors, and utility grid planners.
- Goal: Prove that solid-state refractory thermal brick batteries beat natural gas boilers on cost while delivering 24/7 zero-carbon steam and high-temperature process heat.
- Tone: Architectural kiln monograph — matte refractory charcoal, warm limestone paper, incandescent furnace amber heat lines, and crisp tabular engineering numbers.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a viewport-locked 16:9 widescreen slide engine at 1440x900 desktop (zero clipping or internal scrollbars) with responsive stacked presentation cards on 390x844 mobile, supporting ArrowLeft/ArrowRight, Space, G (9-slide overview modal), N (speaker notes drawer), F (fullscreen), and clickable progress ticks.
  - Craft all visualizations in deterministic SVG: clickable refractory thermal brick furnace cutaway, 24-hour renewable charge vs continuous steam discharge curve, interactive $/MMBtu LCOH & CO2 savings calculator, and factory capex waterfall.

## Variables
- [BRAND] — Thermal battery company name (default: "KilnVault"). Invented industrial thermal storage brand
- [PEAK_TEMP] — Peak refractory brick temperature (default: "1,500 °C Core"). Headline high-temperature heat metric
- [ROUND_TRIP] — Thermal round-trip efficiency (default: "97% Thermal Efficiency"). Heat retention performance spec
- [UNIT_MWH] — Modular storage block capacity (default: "100 MWh-th / Module"). Unit engineering sizing
- [ROUND_TARGET] — Series financing target (default: "$55M Series B"). Displayed on closing allocation slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/thermal-battery-industrial-heat-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/thermal-battery-industrial-heat-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/thermal-battery-industrial-heat-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
