# Offline Flight Boarding Pass Trip Wallet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel mobile-first offline boarding pass and trip itinerary wallet PWA for [BRAND] preloaded with '[TRIP_NAME]' ([PRIMARY_ROUTE] for [TRAVELER_NAME]). Combines crisp perforated digital boarding passes, a live layover timeline, an interactive 2D cabin seat map, baggage checklist, and localStorage flight creation.

- Audience: Frequent international flyers, digital nomads, and indie developers building travel companion PWAs.
- Goal: Deliver a fast, glanceable, airplane-mode-ready travel wallet that feels like a beloved native mobile app on 390x844 mobile while adapting seamlessly into a clean 2-column travel dashboard on 1440x900 desktop (never trapped inside a fake phone bezel).
- Tone: Swiss airport wayfinding meets tactile aviation stationery — calm clarity, high-contrast airport signage, effortless thumb ergonomics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Persist user-added flight passes, baggage checklist completion, and seat selection cleanly in localStorage under `[BRAND_SLUG]_wallet_v1` with a reset-demo option.

## Variables
- [BRAND] — Flight wallet app name (default: "GatePocket"). Invented travel pass wallet PWA name
- [BRAND_SLUG] — LocalStorage key prefix (default: "gatepocket"). Lowercase storage identifier
- [TRIP_NAME] — Active multi-leg trip title (default: "Kyoto -> Copenhagen Autumn Run"). Preloaded itinerary title
- [PRIMARY_ROUTE] — Lead flight header tag (default: "KIX -> CPH · Flight AX 408"). Active boarding pass route
- [TRAVELER_NAME] — Boarding pass passenger name (default: "SORA TAKAHASHI"). Fictional uppercase passenger name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/offline-flight-boarding-pass-trip-wallet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/offline-flight-boarding-pass-trip-wallet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
