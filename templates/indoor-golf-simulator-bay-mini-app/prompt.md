# Indoor Golf Simulator Bay Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a dark luxury, architectural minimal mobile-first simulator bay booking and swing telemetry mini-app for [BRAND], a private indoor golf lounge in [CITY_DISTRICT] at [CLUB_ADDRESS], welcoming member [MEMBER_NAME] with featured virtual course [DEFAULT_COURSE]. Members click directly on an interactive procedural SVG clubhouse bay floorplan (Standard Radar, Left-Hand Dual, and VIP Lounge bays), reserve real-time hourly time slots, configure virtual championship courses and club-rental or lounge add-ons, inspect personal carry-distance and shot-dispersion telemetry on interactive SVG radar charts, and unlock a persistent localStorage-backed QR bay access pass.

- Audience: Private indoor golf club members, competitive amateur golfers tracking carry-distance gapping, left- and right-handed playing groups booking VIP lounge suites, and urban professionals reserving evening simulator sessions.
- Goal: Let members inspect live bay geometry, reserve an hourly simulator bay with course presets and lounge hospitality, analyze personal shot dispersion, and retrieve a contactless QR bay entry pass in seconds across phone, tablet, and desktop with zero backend.
- Tone: Architectural dark luxury and quiet precision — blending private-club hospitality with crisp launch-monitor engineering data, zero noisy sports-bar clutter, and zero real-world golf brand names.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so all static files load cleanly under any subpath without shipping source maps.
  - Import @fontsource/cormorant-garamond (weights 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never load external CDN fonts.
  - Extend tailwind.config.js with semantic clubhouse tokens (obsidian, charcoal, slatecard, emerald, brass, ivory, limestone, hazard, hairline) and crisp precision transitions.
  - Centralize all editable club branding ([BRAND], [CITY_DISTRICT], [MEMBER_NAME], [CLUB_ADDRESS], [DEFAULT_COURSE]), 6 simulator bays with floorplan geometry, hourly slot schedules, 6 fictional championship courses with SVG contour definitions, club-set & lounge add-on menu, 8-club swing telemetry datasets, and 1 pre-seeded active QR bay pass inside src/content.ts.
  - Use hash-based client routing (#/, #/courses, #/telemetry, #/pass) inside App.tsx with fallback to #/ so deep links and page reloads never 404 on static hosting.
  - Persist selected bay, day/time slot, duration, active virtual course & simulator conditions, add-on cart items, custom logged practice swings, unit preference (yds/m), confirmed QR passes, and audio mute state in localStorage under a single versioned key (golf_sim_club_state_v1) with safe recovery and reset support.
  - Implement a subtle Web Audio API synthesizer in src/lib/sound.ts that produces quiet precision mechanical detents and a crisp muted golf-ball strike click when simulating a practice swing; never initialize audio before first user gesture and provide an always-visible mute toggle in the top header.
  - Implement a deterministic SVG QR code matrix generator in src/lib/qr.ts (25x25 structured finder + alignment + hashed booking data modules) so every QR bay access pass renders a razor-sharp vector QR matrix with zero external libraries.
  - Keep 100% of graphics procedural (architectural SVG floorplan, SVG course contour hole maps, SVG carry-dispersion radar chart, SVG ball-flight trajectory arc, and SVG club crest) so dist/ stays ultra-lean with zero stock photographs.

## Variables
- [BRAND] — Indoor golf club name (default: "Fairway Club Lab"). Fictional upscale indoor golf simulator club name displayed in header, navigation rail, and access passes.
- [CITY_DISTRICT] — Club neighborhood & city (default: "West Loop, Chicago"). Neighborhood shown beneath the club monogram and on bay reservation receipts.
- [MEMBER_NAME] — Member display name (default: "Julian Mercer"). Fictional club member name shown on the telemetry profile and seeded QR bay access pass.
- [CLUB_ADDRESS] — Club street address (default: "612 Fulton Arcade, Lower Pavilion"). Invented street address and suite shown on booking confirmation and access pass.
- [DEFAULT_COURSE] — Featured virtual course (default: "Northwind Dunes Links"). Fictional virtual championship course pre-selected for simulator bay bookings.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/indoor-golf-simulator-bay-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/indoor-golf-simulator-bay-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/indoor-golf-simulator-bay-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
