# Shared Powerbank Rental Map Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first urban portable power-bank kiosk map, instant QR cabinet unlock, and active rental tracking mini-program for [BRAND] across [DISTRICT]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a native mini-app with zero outer frame and zero horizontal overflow; on desktop (>640px) it presents a refined unbranded frosted architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: Urban commuters, travelers, cafe patrons, and shared micro-mobility product teams who need fast station discovery, transparent slot availability, animated kiosk eject feedback, and effortless return-bay matching.
- Goal: Let users explore a vector neighborhood map of battery kiosks, inspect live 8-bay cabinet charge levels, trigger an animated QR scan and mechanical slot-eject unlock flow, monitor an active live rental timer and fare meter, and simulate returning a pack to a nearby kiosk with full localStorage persistence.
- Tone: Crisp, airy, tactile, trustworthy, and instantaneous—like a precision daylight urban transit utility built for one-handed thumb navigation.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so every static asset resolves via relative paths with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all brand metadata, district streets, station coordinates, 8-bay cabinet slot arrays, pricing rules, pass benefits, and fictional trip receipts inside src/content.ts keyed by section.
  - Implement a lightweight Web Audio API synthesizer utility (src/sound.ts) producing subtle mechanical latch clicks and soft emerald unlock chimes after user gesture, governed by a visible mute/unmute toggle.
  - Persist selected station, favorite kiosks, active rental state/elapsed seconds, wallet balance, pass minutes, and completed trip receipts in localStorage under a namespace derived from [BRAND], with a one-click Reset Demo button on desktop.
  - Honor prefers-reduced-motion globally by collapsing spring slide transitions and pausing ambient beacon pulses cleanly.

## Variables
- [BRAND] — Kiosk network brand name (default: "VoltGo Kiosk"). Fictional portable power-bank sharing brand name.
- [DISTRICT] — Service neighborhood & city (default: "Riverfront Quarter, Portland"). Fictional urban neighborhood displayed on the vector map header.
- [PACK_CAPACITY] — Battery pack spec label (default: "10,000 mAh · 65W PD"). Capacity and fast-charge rating printed on pack cards.
- [HOURLY_RATE] — Base rental rate label (default: "$1.50 / 30 min"). Short transparent pricing rate shown on kiosk sheets.
- [PASS_NAME] — Member pass tier name (default: "VoltPass Commuter"). Zero-deposit commuter pass label shown in Pass and Unlock sheets.
- [KIOSK_COUNT] — Active neighborhood kiosks (default: "28 Live Kiosks"). Network coverage summary shown in telemetry headers.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/shared-powerbank-rental-map-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/shared-powerbank-rental-map-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
