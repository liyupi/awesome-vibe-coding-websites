# Patagonian Dark-Sky Observatory Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo interactive web presentation deck for [BRAND] ('[LATITUDE]', '[RAISE_TARGET]', '[SITE_NOTE]'). Combines 4 authentic Patagonian observatory & eco-lodge photographs with keyboard/arrow slide navigation, a live interactive Canvas Southern-Hemisphere Sky Seeing & Light-Pollution Simulator, an architectural pavilion floor-plan SVG, and a live Seasonal ADR / IRR Hospitality Modeler.

- Audience: Hospitality real-estate investors, luxury eco-travel partners, observatory patrons, and architectural development committees.
- Goal: Present a museum-grade 16:9 investment and brand pitch deck that proves why Bortle-1 dark-sky hospitality commands ultra-high ADR and year-round scientific residency prestige.
- Tone: Architectural stillness beneath southern starlight — obsidian night contrast, warm hearth timber restraint, and precision astronomical cartography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/fe383c71-40c4-4e80-9dee-bea935e1536b/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a strict 16:9 locked presentation viewport at 1440x900 desktop with zero vertical clipping, supporting Left/Right arrow keys, Space, Home/End, Slide Overview Grid ('G'), Presenter Notes toggle ('N'), and clean vertical swipeable slide stack on 390x844 mobile.

## Variables
- [BRAND] — Dark-sky observatory lodge name (default: "Australis 48°S"). Invented Patagonian astrotourism sanctuary
- [BRAND_SLUG] — Lowercase domain handle (default: "australis48"). Used in investor deck contact email
- [LATITUDE] — Astronomical coordinates & sky class (default: "48° 14′ S · 1,340m Andean Steppe · Bortle Class 1"). Hero coordinate telemetry line
- [RAISE_TARGET] — Capital raise label (default: "Hospitality Development SPV · $18.0M"). Investment deck header badge
- [SITE_NOTE] — Core climate & room inventory spec (default: "304 Clear Nights · 14 Cantilevered Pavilions"). Key asset metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/patagonian-dark-sky-observatory-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/patagonian-dark-sky-observatory-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/patagonian-dark-sky-observatory-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
