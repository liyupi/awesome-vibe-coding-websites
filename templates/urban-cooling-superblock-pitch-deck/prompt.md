# Urban Cooling Superblock Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 daylight Scandinavian architectural urbanism pitch deck for [BRAND] ('[DISTRICT_SPEC]', '[CLIMATE_GOAL]', '[PLAN_EDITION]'). Features a live interactive Street-Section Tree-Canopy & Heat-Island Cooling Simulator SVG, a 3x3 Superblock Traffic-Calming Plan SVG, and an interactive Municipal CAPEX & Retail Footfall Payback Modeler.

- Audience: City mayors, urban design committees, green municipal bond underwriters, architectural studios, and mixed-use civic developers.
- Goal: Visually prove how converting interior car lanes into shaded permeable pedestrian plazas cools city blocks by 4–5°C while lifting ground-floor retail sales and cutting flood damage.
- Tone: Sunlit Nordic architectural clarity — limestone paper warmth, honest forest pine canopies, warm clay paving, and clear civic metrics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and clean vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Urban architecture studio name (default: "NordPlan"). Invented Scandinavian urbanism practice
- [BRAND_SLUG] — Lowercase domain handle (default: "nordplan"). Used in civic inquiry email
- [DISTRICT_SPEC] — District footprint summary (default: "3×3 Civic Superblock · 38 Hectares · 14,200 Residents"). Cover site telemetry
- [CLIMATE_GOAL] — Headline microclimate cooling target (default: "-4.8°C Peak Street Heat · 82% Stormwater Capture"). Hero impact line
- [PLAN_EDITION] — Masterplan header tag (default: "Civic Cooling Masterplan · Edition II"). Edition pill without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/urban-cooling-superblock-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/urban-cooling-superblock-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/urban-cooling-superblock-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
