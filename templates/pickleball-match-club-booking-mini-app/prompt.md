# Pickleball Match Club Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first social pickleball club open-play lobby, outdoor/indoor court reservation, paddle demo rental, and live doubles 11-point scorekeeper mini-app at [CLUB_ZONE], hosted with club pro [HEAD_PRO], [COURT_RATE] court bookings, and [DEMO_FEE] carbon paddle add-ons. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase alongside a synchronized live overview rail. All match joins, court bookings, paddle demo add-ons, and live doubles scoreboard rallies persist to localStorage with zero backend calls.

- Audience: Social pickleball players looking for balanced 3.0/3.5/4.0+ open-play games, neighborhood racket clubs modernizing court check-ins, and sports community founders.
- Goal: Let players join a skill-matched doubles lobby, reserve an outdoor or indoor court with a demo paddle add-on, and keep accurate 11-point doubles score with serve rotation in seconds on mobile.
- Tone: Playful, sunlit, energetic, crisp frosted daylight, minimalist yet warmly social and easy to read court-side.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [CLUB_ZONE], [HEAD_PRO], [COURT_RATE], [DEMO_FEE]), pre-populated skill-tier open-play matches (3.0, 3.5, 4.0+), 4 outdoor and 3 indoor court layouts with SVG coordinates and live status, 4 fictional demo paddles with weight/core/spin/control specs, and initial doubles match players in src/content.ts.
  - Persist joined open-play matches, newly hosted open matches, active court reservations, selected demo paddle add-ons, and full live doubles scoreboard state (scores, serving team, server 1/2, undo history) in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/lobby, #/courts, #/scoreboard, #/gear), defaulting cleanly to #/lobby when opened with no hash.

## Variables
- [BRAND] — Social pickleball club name (default: "RallyDeck"). Fictional pickleball club and mini-app brand shown in header, member pass, and bookings.
- [CLUB_ZONE] — Club campus & court summary (default: "Bayside Yard · 7 Courts"). Short fictional neighborhood venue label displayed on the top bar and court map.
- [HEAD_PRO] — Club head coach or host (default: "Coach Tessa Alvarez"). Fictional club pro shown on open-play host cards and demo paddle recommendations.
- [COURT_RATE] — Hourly court reservation rate (default: "$32/hr"). Transparent hourly court price tag used across court cards and booking summary.
- [DEMO_FEE] — Paddle demo add-on price (default: "$8 Demo"). Short rental badge shown on paddle demo add-on toggles.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pickleball-match-club-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pickleball-match-club-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pickleball-match-club-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
