# Bike Commute & Maintenance Tracker App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark, tactile, precision-instrument mobile utility web app for urban bicycle commuters built for [BRAND]. It unifies an interactive SVG commute elevation profile and speed-zone telemetry chart, circular component wear lifecycle rings linked to live ride logging, a front-and-rear tire-pressure PSI/BAR calculator, and a weekly CO2 and transit-fare savings dashboard. Delivered as a true responsive three-breakpoint web application with a mobile bottom tab bar and an adaptive tablet/desktop left rail and split workspace — never wrapped inside a fake phone frame — with full localStorage persistence and optional synthesized Web Audio tactile feedback.

- Audience: Daily urban cyclists, bike commuters, mechanics, and e-bike riders who want fast, offline-ready route telemetry, drivetrain maintenance tracking, and accurate tire pressure guidance on mobile and desktop.
- Goal: Give riders an immediately populated, zero-latency utility where scrubbing route elevation, logging a commute, checking component wear percentages, dialing front and rear tire PSI, and tracking weekly CO2 and transit-fare savings feel like operating a precision anodized cycling instrument.
- Tone: Technical, calm, tactile, and utilitarian — crisp instrument labels, tabular numeric precision, zero social-feed clutter, and zero hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, outDir: 'dist' } so all static assets resolve cleanly from any subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx; map them in tailwind.config.js to font-display, font-sans, and font-mono.
  - Centralize all brand identity, default bike profile, preloaded commuter routes (each with 32 elevation and speed telemetry points), initial wear components, recent ride entries, and savings rates in a single src/content.ts module so swapping variables or rebranding takes one file edit.
  - Implement hash routing (#/, #/maintenance, #/psi, #/impact) in React state synced with window.location.hash so deep links and browser back/forward work identically on static hosting.
  - Implement versioned localStorage persistence in src/lib/storage.ts covering logged commutes, component wear distances, custom components, service history, saved tire-pressure presets, active bike, unit preference (metric/imperial), transit fare rate, and audio mute state, plus a one-click Reset Demo Data action.
  - Implement subtle procedural Web Audio API sound effects in src/lib/audio.ts (short 18ms filtered mechanical detent click for toggles/tabs, soft 10ms tick for chart scrubbing throttled to 60ms, crisp dual-harmonic completion chime for logging a ride or resetting maintenance). Never instantiate AudioContext until the first user gesture, keep gain gentle (<= 0.08), and respect the persistent mute toggle.
  - Apply font-variant-numeric: tabular-nums on all numeric readouts, counters, chart axes, PSI values, and mileage displays, and honor prefers-reduced-motion: reduce across all transitions and SVG ring animations.

## Variables
- [BRAND] — App brand name (default: "Cadence Urban"). Fictional cycling utility brand displayed in the navigation rail, header emblem, and document title.
- [BIKE_MODEL] — Primary commuter bike name (default: "Alloy Commuter 8S"). Fictional bicycle model name shown in the active bike pill and maintenance workspace.
- [HOME_CORRIDOR] — Default commute corridor name (default: "Harbor Greenway"). Name of the primary preloaded commuter route shown first in the elevation and speed telemetry chart.
- [UNIT_SYSTEM] — Default measurement system (default: "metric"). Use 'metric' (km, km/h, m, kg, PSI/BAR) or 'imperial' (mi, mph, ft, lb, PSI/BAR); riders can also switch live in the app.
- [TRANSIT_FARE] — Single-trip transit fare (USD) (default: "3.25"). Numeric fare saved per one-way bike commute trip, used to compute weekly and rolling fare savings.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bike-commute-maintenance-tracker-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bike-commute-route-maintenance-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bike-commute-route-maintenance-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
