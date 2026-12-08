# Sourdough Hydration & Bulk Ferment Timer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel offline-first artisan sourdough hydration calculator & bulk fermentation timer PWA for [BRAND] ('[BATCH_TAG]', starting formula '[DEFAULT_FORMULA]', kitchen temperature '[DEFAULT_TEMP]'°C). Computes exact gram formulas, plots kitchen-temperature fermentation timing, chimes for every stretch-and-fold via Web Audio, and persists bake logs in localStorage.

- Audience: Home sourdough bakers, weekend breadmakers, pastry enthusiasts, and micro-bakery cooks seeking a fast, ad-free kitchen companion.
- Goal: Take the guesswork out of hydration math and ambient-temperature bulk fermentation — big legible gram weights you can read from across the counter, tap-off ingredient checks, and gentle fold alarms.
- Tone: Warm Scandinavian-artisan bakery — unbleached flour linen, toasted chestnut ink, tactile amber timer rings, and effortless kitchen clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render a true edge-to-edge responsive PWA shell (zero fake iPhone bezel, notch, or phone mockup frame) at both 390x844 mobile and 1440x900 desktop.
  - Implement exact baker's percentage math (accounting for 100%-hydration levain flour/water split for true effective hydration!), ambient-temperature Q10 fermentation curve estimation, Web Audio wooden-bell fold chime, and localStorage Crumb Journal persistence.

## Variables
- [BRAND] — Sourdough baker PWA name (default: "LevainClock"). Invented artisan baking companion name
- [DEFAULT_FORMULA] — Starter preloaded bread formula (default: "Country Boule · 75% Hydration"). Initial active bread preset
- [DEFAULT_TEMP] — Initial dough/kitchen temperature °C (default: "23"). Ambient temperature between 18 and 30 °C
- [BATCH_TAG] — Bake batch badge (no calendar years) (default: "BAKE #14 · WEEKEND COUNTRY LOAF"). Subtle batch counter label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sourdough-hydration-bulk-ferment-timer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/sourdough-hydration-bulk-ferment-timer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
