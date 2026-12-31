# EV Charging Station Finder Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a production-ready, dark futuristic EV fast-charging station finder, stall reservation, and live charging telemetry mini-app for [BRAND] in [CITY]. The browser viewport itself is the responsive app across all breakpoints (mobile bottom tab bar, tablet/desktop adaptive left rail + full-height split map and cockpit panels — NEVER draw a fake phone bezel). Ship 100% procedural SVG/Canvas cartography and telemetry instrumentation (zero external images or map tiles): an interactive vector city charging map with clickable 350kW and 150kW stall availability pins, a stall-by-stall bay reservation matrix, a 24-hour off-peak vs peak tariff cost estimator, a simulated scan-to-charge live cockpit with an animated radial SVG SOC battery arc gauge and real-time kW power taper curve, a corridor range-anxiety stop planner with vehicle physics, persistent session receipt history, optional Web Audio instrument tones with an obvious mute toggle, and single-file src/content.ts configuration with full localStorage persistence.

- Audience: Daily EV drivers, intercity road-trippers managing range margins, and mobility startups or charging network operators needing a sleek mobile-first driver web app.
- Goal: Enable drivers to locate high-speed open stalls instantly on a vector city map, compare off-peak savings before plugging in, hold a bay, monitor live SOC and kW power taper during a simulated charge session, plan stress-free highway charging stops, and review itemized charging receipts.
- Tone: Calm, hyper-legible, precision-engineered automotive instrumentation — uncluttered dark obsidian glass with luminous electric cyan and kinetic lime telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set `base: './'` and `build: { sourcemap: false }` in vite.config.ts so the built site runs cleanly from any static subpath with zero source maps.
  - Import self-hosted weights of `@fontsource/space-grotesk`, `@fontsource/inter`, and `@fontsource/jetbrains-mono` in `src/main.tsx` and wire `font-display`, `font-sans`, and `font-mono` in `tailwind.config.js`.
  - Centralize ALL fictional network branding, [CITY] hubs, vector map coordinates, stall bay inventories, 24-hour tariff schedules, fictional EV vehicle battery curves, highway corridors, and pre-populated session receipts inside a single strongly typed `src/content.ts` file.
  - Implement hash-based view routing (`#/`, `#/charge`, `#/route`, `#/history`) synchronized with `window.location.hash` so direct hash links and browser history navigation work reliably with zero server code.
  - Persist active stall reservation, live/paused charging session state, target SOC limit, selected EV profile, favorite hubs, completed session receipts, and audio mute preference in `localStorage` under a versioned key derived from `[BRAND]`, always seeding realistic active defaults on first load.
  - Build a deterministic physics helper (`src/lib/chargingModel.ts`) that models realistic 800V/400V DC fast-charge kW taper curves vs SOC (e.g. peak ramp, plateau, exponential taper above 65% SOC), tariff cost estimation across off-peak/mid-peak/peak windows, and highway corridor range-stop calculations.
  - Build a subtle Web Audio API synthesizer (`src/lib/sound.ts`) producing crisp soft cockpit clicks, bay-lock confirmation tones, and a gentle harmonic chime on session completion; initialize audio strictly after a user gesture, provide an always-visible mute/unmute pill in the top bar / left rail, and respect `prefers-reduced-motion`.

## Variables
- [BRAND] — Charging network name (default: "VoltGrid Mobility"). Fictional EV charging network name shown in the wordmark, station cards, and receipts
- [CITY] — Metro city name (default: "Bayhaven"). Fictional metro area used on the vector charging map and corridor planner
- [VEHICLE_NAME] — Default EV profile name (default: "Veloce E-GT 800V"). Fictional default electric vehicle name shown in the cockpit header and route planner
- [FLAGSHIP_HUB] — Flagship 350kW hub name (default: "Harborline HyperHub"). Default highlighted 350kW charging hub on the map and live session
- [CURRENCY] — Currency symbol (default: "$"). Currency prefix displayed on kWh tariffs, session cost estimates, and receipts
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ev-charging-station-finder-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ev-charging-station-finder-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
