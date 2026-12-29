# Ski Lift-Pass & Trail-Map Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first alpine ski resort lift pass wallet, live gondola queue wait-time monitor, and interactive vector piste trail map app for [RESORT_NAME] ([SUMMIT_ELEVATION]). On viewports <=640px it runs as a full-bleed edge-to-edge native mobile app shell; on desktop (>640px) it presents a crisp framed interactive mobile showcase beside a synchronized tactical telemetry rail. Core modules include an interactive SVG mountain piste map filtering Green/Blue/Red/Black runs with live open and wind-hold status indicators, gondola queue wait meters, powder depth telemetry, a vertical-meters day tracker with lap logging, and an interactive NFC lift pass wallet card persisted in localStorage.

- Audience: Alpine skiers, snowboarders, mountain guides, and ski resort digital product teams building daylight-legible on-mountain companion apps.
- Goal: Let skiers filter vector ski trails by difficulty, check live gondola wait times, log runs to track vertical meters descended, monitor summit powder depth, and scan or reload a digital NFC lift pass.
- Tone: Razor-sharp, tactical, snow-glare legible, engineered like precision alpine instrumentation without dark-mode clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for clean relative static hosting.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx with zero external font links.
  - Centralize all resort variables, 8 vector piste runs with SVG path coordinates, 6 lift/gondola queues, powder telemetry metrics, initial logged ski laps, and NFC pass add-ons in src/content.ts.
  - Persist logged ski laps, total vertical meters, favorite lifts, NFC turnstile scan history, and pass add-on credits in localStorage under a key derived from [BRAND].
  - Synchronize the 4 app views via hash routes (#/map, #/lifts, #/stats, #/pass), defaulting to #/map when opened with no hash.

## Variables
- [BRAND] — Lift pass app brand (default: "AlpenPeak Pass"). Fictional alpine pass brand displayed in the header, showcase panel, and NFC pass card.
- [RESORT_NAME] — Fictional ski resort name (default: "Kestrel Ridge Alpine"). Invented mountain resort name shown on the trail map and lift status header.
- [SUMMIT_ELEVATION] — Summit peak elevation (default: "3,180 m"). Highest summit readout shown on the top bar and vector ridge elevation scale.
- [PASS_HOLDER] — Skier pass holder name (default: "Lukas Weber"). Fictional skier name printed on the digital NFC lift pass wallet card.
- [BASE_VILLAGE] — Base village station label (default: "Nordtal Base 1,640 m"). Invented base village elevation marker displayed on the vector mountain map and lift table.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ski-lift-pass-trail-map-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ski-lift-pass-trail-map-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ski-lift-pass-trail-map-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
