# Urban Micro Mobility Proposal Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive municipal & investor proposal deck for [BRAND] proposing the [BIKE_MODEL] docked micro-mobility network for [CITY_TARGET] ([HERO_METRIC]). Features Scandinavian transit-wayfinding clarity and three genuinely interactive slides (City District Rebalancing Simulator, Clickable Hardware Cutaway, Live CO2 & Transit Economics Model) plus full presentation ergonomics.

- Audience: City transit commissioners, municipal sustainability directors, and climate-tech venture investors.
- Goal: Demonstrate clutter-free docked street integration, zero-deficit rebalancing operations, and verifiable municipal carbon reduction in one interactive presentation.
- Tone: Copenhagen civic optimism — bright, pragmatic, infrastructure-grade, and universally legible.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Centralize all slide narratives, 8-hub district dock telemetry datasets, bike cutaway specs, CO2 formula parameters, and speaker notes in src/content.ts keyed off [BRAND], [BRAND_SLUG], [CITY_TARGET], [BIKE_MODEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive UI bars/modals/notes and outputting all 10 slides at exact 16:9 landscape page dimensions with break-after: page

## Variables
- [BRAND] — Mobility operator name (default: "VeloGrid"). Invented urban micro-mobility brand
- [BRAND_SLUG] — Lowercase domain handle (default: "velogrid"). Used in contact email
- [CITY_TARGET] — Proposed deployment district (default: "Riverfront Metro Corridor"). Fictional civic district name
- [BIKE_MODEL] — Flagship e-bike fleet model (default: "VG-4 Solar-Dock Commuter"). Hardware unit showcased in deck
- [HERO_METRIC] — Lead civic impact proof (default: "38% Sub-5km Car Trip Replacement"). Headline proof point
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/urban-micro-mobility-proposal-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/urban-micro-mobility-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/urban-micro-mobility-proposal-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
