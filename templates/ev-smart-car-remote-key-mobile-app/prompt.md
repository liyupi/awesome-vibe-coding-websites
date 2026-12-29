# EV Smart Car Remote-Key Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first electric vehicle remote key, climate pre-conditioning, charging dial, and sentry telemetry companion app for [BRAND] ([VEHICLE_MODEL], nicknamed [VEHICLE_NICKNAME] for driver [DRIVER_NAME]). Renders edge-to-edge on mobile screens and inside a sleek matte-graphite framed showcase stage with live scenario presets on desktop.

- Audience: Electric vehicle owners controlling their car remotely from a phone, and automotive UX teams or developers building connected-vehicle mobile apps.
- Goal: Provide instant tactile remote actions (lock, frunk, trunk, flash, vent), dual-zone cabin climate visualization, interactive charge-limit dialing with trip efficiency telemetry, and a perimeter sentry alert feed — running 100% locally in the browser with zero external requests.
- Tone: Machined industrial precision, calm matte cockpit control, crisp tabular telemetry; terse hardware labels, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve under any relative path.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all vehicle specs, copy, initial telemetry, charging presets, sentry alerts, and trip efficiency series in src/content.ts keyed cleanly by section so changing the five variables updates every label and unit conversion consistently.
  - Persist lock status, frunk/trunk/vent toggles, dual-zone climate temperatures, seat warmers, charge limit, charging state, sentry armed toggle, archived alerts, and audio mute state in localStorage via src/lib/storage.ts.
  - Synthesize subtle machined relay clicks, lock double-chirps, and dial detents via src/lib/sound.ts using the Web Audio API strictly after the first user gesture, defaulting to muted with an accessible mute/unmute toggle.
  - Include @media (prefers-reduced-motion: reduce) rules in src/index.css so LED light sweeps, airflow streamlines, and radar rings settle cleanly into static indicators.

## Variables
- [BRAND] — Electric vehicle brand (default: "Voltaic Motors"). Fictional electric automaker name (never a real automaker)
- [VEHICLE_MODEL] — Vehicle model designation (default: "VM-04 Touring GT"). Fictional EV model code and trim
- [VEHICLE_NICKNAME] — Owner vehicle nickname (default: "Obsidian Runner"). Custom vehicle name shown in the cockpit header
- [DRIVER_NAME] — Primary key holder name (default: "Devon Reyes"). Fictional driver profile name
- [DISTANCE_UNIT] — Distance unit (default: "km"). Use km or mi for range and trip efficiency readouts
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ev-smart-car-remote-key-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ev-smart-car-remote-key-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ev-smart-car-remote-key-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
