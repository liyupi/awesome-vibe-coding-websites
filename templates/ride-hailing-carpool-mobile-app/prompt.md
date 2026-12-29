# Ride-Hailing & Carpool Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first urban ride-hailing and shared carpool app for [BRAND] operating across [CITY_ZONE]. Renders edge-to-edge on mobile (<=640px) with zero horizontal overflow and inside a sleek architectural framed mobile stage with live scenario dispatch controls on desktop (1440x900). Features a 100% code-drawn interactive SVG city street map with animated nearby vehicles and glowing electric emerald route polyline, pickup/dropoff quick presets, an expandable bottom sheet comparing Eco / Comfort / Carpool fares and ETAs, a live driver-matched tracking state with animated approaching vehicle, and an interactive trip safety share toggle.

- Audience: Daily city commuters, transit riders, and eco-conscious passengers comparing instant solo EV rides and shared neighborhood carpools on mobile.
- Goal: Enable riders to pick an origin and destination in two taps, compare Eco, Comfort, and Carpool fares and ETAs transparently, track an approaching driver along a crisp vector map, and activate live safety sharing with localStorage persistence.
- Tone: Ultra-clear, calm, disciplined monochrome utility with razor-sharp typography, tactile physics, and trustworthy safety ergonomics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static CDN subpath deployments resolve all assets cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600) in src/main.tsx with zero external font links.
  - Store all brand variables, vector map street geometry, neighborhood landmarks, route preset polylines, ride tier pricing rules, fictional drivers and EV fleet metadata, carpool corridors, and past relative trip receipts in src/content.ts.
  - Persist active ride state, selected route preset, safety share toggle, quick-message log, saved places, and completed ride receipts in localStorage under a brand-slug key, with a Reset Demo button in the desktop stage panel.
  - Use hash-based client routing (#/, #/trip, #/carpool, #/activity) synced to the 4-item mobile bottom navigation bar so every tab works offline with zero server routing.

## Variables
- [BRAND] — Mobility app brand name (default: "MetroGlide"). Fictional urban ride-hailing and electric carpool brand name.
- [CITY_ZONE] — Operating city district (default: "Harbor Metro Core"). Fictional urban operating zone displayed on the map header and corridor cards.
- [PRIMARY_CTA] — Confirm ride CTA label (default: "Confirm Ride"). Primary obsidian button in the fare comparison bottom sheet.
- [DEFAULT_PICKUP] — Default pickup landmark (default: "Cedar Loft · 412 Pine Ave"). Fictional default origin address shown in the top pickup pill.
- [SAFETY_CONTACT] — Default trusted safety contact (default: "Claire Lin"). Fictional trusted contact name shown when Trip Safety Share is toggled on.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ride-hailing-carpool-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ride-hailing-carpool-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
