# Golf Tee-Time Caddie Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first golf club tee-time booking, caddie & cart dispatch, vector hole yardage map, and 18-hole 4-player digital scorecard mini-program for [BRAND] in [REGION]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native club mini-app with zero horizontal overflow; on desktop (>640px) it presents a refined unbranded architectural mobile viewport showcase paired with quick scenario controls.

- Audience: Golf club members, resort guests, foursome organizers, and golf course operators who want an uncluttered editorial mobile booking experience combined with real on-course yardage and scoring utility.
- Goal: Enable golfers to check live wind and green telemetry, book tee times with caddies and electric carts, inspect interactive SVG hole yardages and pin placements, and keep a persistent 4-player 18-hole scorecard completely offline in localStorage.
- Tone: Heritage editorial, calm, refined, tactile, and crisp—like a finely printed linen clubhouse yardage book brought to life as a responsive mobile instrument.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all bundled assets load over relative static paths with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all club metadata, course loops, tee-time slots, 18-hole par/yardage/handicap data, hole SVG geometry definitions, default 4-player round scores, caddie roster, and halfway-house items inside src/content.ts.
  - Persist reserved tee times, selected caddie/cart assignments, halfway-house turn orders, and full 18-hole 4-player stroke/putt entries in localStorage under a namespace derived from [BRAND] slug, with one-click reset in the desktop scenario deck.
  - Include crisp hairline CSS transitions and prefers-reduced-motion media queries disabling compass sway and transitions gracefully.

## Variables
- [BRAND] — Golf club name (default: "Fairway Pines Club"). Fictional private or resort golf club name.
- [REGION] — Course region & terrain (default: "Cascade Ridge · Par 72"). Course location and par descriptor in the club header.
- [COURSE_MAIN] — Signature 18-hole course name (default: "North Pines Championship"). Primary 18-hole routing title.
- [COURSE_SHORT] — Secondary nine-hole loop name (default: "Highland Meadow Nine"). Short or twilight course routing title.
- [GREEN_SPEED] — Daily stimpmeter reading (default: "Stimp 11.4"). Putting green speed telemetry readout.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/golf-tee-time-caddie-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/golf-tee-time-caddie-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/golf-tee-time-caddie-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
