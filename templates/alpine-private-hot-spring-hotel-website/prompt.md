# Alpine Private Hot Spring Hotel Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An architectural alpine private thermal-spring sanctuary and boutique hotel flagship in an Alabaster Sculptural aesthetic. It features bespoke sunlit stone-and-steam photography, an interactive suite comparison matrix, a live seasonal stay estimator with wellness add-ons, a curated six-chapter thermal wellness itinerary, and a local reservation inquiry folio.

- Audience: Discerning wellness travelers, architecture enthusiasts, couples seeking private hot-spring suites, and retreat planners.
- Goal: Communicate architectural calm and mineral-spring authenticity while letting guests compare private thermal suites and estimate seasonal stays effortlessly.
- Tone: Contemplative, architectural, crisp, and restorative—evoking warm travertine stone, rising steam, and quiet mountain air.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for portable static deployment.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx and configure Tailwind font families.
  - Store all hotel copy, suite specifications, seasonal rate multipliers, mineral analyses, wellness itinerary chapters, FAQs, and image paths inside src/content.ts.
  - Save stay estimator selections and generated inquiry folios in localStorage under a key derived from [BRAND].

## Variables
- [BRAND] — Sanctuary hotel name (default: "Therme Alveron"). Fictional alpine hot-spring hotel name
- [REGION] — Alpine valley and elevation (default: "Engadin Valley · 1,840m"). Location and altitude caption
- [TAGLINE] — Hero sanctuary statement (default: "Sixteen monolithic limestone suites, each with a private mountain-fed thermal basin and unbroken valley horizon."). Concise architectural introduction
- [SPRING_TEMP] — Thermal source readout (default: "40.6°C Mineral Fissure"). Displayed in hero badge and mineral telemetry strip
- [PRIMARY_CTA] — Primary hero CTA (default: "Configure Your Stay"). Scrolls to the live seasonal stay estimator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/alpine-private-hot-spring-hotel-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/alpine-private-hot-spring-hotel-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/alpine-private-hot-spring-hotel-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
