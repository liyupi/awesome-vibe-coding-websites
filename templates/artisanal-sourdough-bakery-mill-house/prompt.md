# Artisanal Sourdough Bakery Mill House

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sunlit editorial website for [BRAND] ([CITY_NEIGHBORHOOD]), a small-batch stone-milled sourdough bakery led by [HEAD_BAKER] known for its [SIGNATURE_LOAF] ([OPEN_HOURS]). Anchored by 4 real editorial daylight photographs paired with an interactive Hourly Oven Release Schedule, a 4-grain Flour Hydration Explorer, and a Morning Pickup / Wholesale Box Order Calculator.

- Audience: Local neighborhood bread enthusiasts, specialty cafe wholesale buyers, and food-culture travelers.
- Goal: Convey irresistible crust-and-crumb craft immediately above the fold while letting customers check live oven release times and assemble morning pre-orders.
- Tone: Warm daylight culinary editorial — tactile paper, terracotta crust, honest craft, zero generic restaurant clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/9428890a-2882-4bd6-949b-aec57454b965/ into public/images/ and reference via relative ./images/... paths
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx
  - Centralize bakery story, hourly oven schedule, 4 stone-milled grains, loaf menu, and pickup slots in src/content.ts keyed off [BRAND], [CITY_NEIGHBORHOOD], [HEAD_BAKER], [OPEN_HOURS], and [SIGNATURE_LOAF], persisting the customer's pre-order basket in localStorage

## Variables
- [BRAND] — Bakery name (default: "Hearth & Mill"). Invented sourdough bakehouse name
- [CITY_NEIGHBORHOOD] — Neighborhood subtitle (default: "River Market · Stone Mill & Bakehouse"). Shown in top masthead
- [HEAD_BAKER] — Head baker names (default: "Hannah & Tomas Reed"). Fictional baker founders
- [OPEN_HOURS] — Weekly bakery hours (default: "Wed – Sun · 07:00 until sold out"). Shown in header and visit block
- [SIGNATURE_LOAF] — Flagship hearth bread (default: "36-Hour Red Fife Country Loaf"). Featured hero loaf
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisanal-sourdough-bakery-mill-house in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisanal-sourdough-bakery-mill-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisanal-sourdough-bakery-mill-house · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
