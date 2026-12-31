# Surf Wave Forecast & Lesson App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A coastal surf forecast, swell telemetry, surfboard volume calculator, private coaching booking, and board quiver rental mini-app for [BRAND] on the [COAST_REGION] anchored by [HOME_BREAK], built with true mobile bottom-tab and tablet/desktop left-rail responsiveness and localStorage persistence.

- Audience: Coastal surfers checking dawn-patrol swell and tide windows, traveling surfers booking board rentals or private coaching, and independent surf club founders launching a modern web app.
- Goal: Unify real-time ocean telemetry, data-driven board liter sizing, and one-flow coaching plus quiver reservations into a single calm, high-precision mobile-first instrument.
- Tone: Editorial, salt-aired, cinematic, and precise — like a maritime tide almanac paired with a modern oceanographer's instrument deck.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works from any relative subpath with zero source maps.
  - Import @fontsource/newsreader (400, 500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and configure fontFamily tokens in tailwind.config.js.
  - Centralize all brand variables, fictional coastal breaks, 24-hour swell/tide/wind forecast tables across Today/Tomorrow/Day 3, board quiver catalog, coach roster, wetsuit add-ons, and seed reservations inside src/content.ts.
  - Encapsulate localStorage persistence (selected break, active day, unit system ft/m, board volume calculator inputs, session bag items, confirmed bookings, sound mute preference) inside src/storage.ts with defensive fallback defaults.
  - Synthesize subtle, crisp maritime dial ticks and booking confirmation chimes purely in code via the Web Audio API in src/sound.ts (lazy AudioContext started strictly after first user gesture, visible mute toggle in the navigation chrome).
  - Use hash routing (#/forecast, #/calculator, #/lessons, #/quiver) defaulting cleanly to #/forecast on bare load or unknown hash, with prefers-reduced-motion fallbacks in src/index.css.

## Variables
- [BRAND] — Surf club brand name (default: "Swellline Surf Club"). Fictional coastal surf club or coaching collective name.
- [HOME_BREAK] — Primary home surf break (default: "Saltpoint Reef"). Fictional flagship surf spot loaded first in the telemetry view.
- [COAST_REGION] — Coastal region label (default: "North Cove Coast"). Fictional coastline descriptor displayed beside the active spot.
- [PASS_PREFIX] — Check-in pass prefix (default: "SL"). Two-letter uppercase prefix for booking confirmation codes like SL-208.
- [PROMO_CODE] — Club member promo code (default: "DAWN15"). Short uppercase promo code applying 15% off inside the Session Bag drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/surf-wave-forecast-lesson-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/surf-wave-forecast-lesson-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
