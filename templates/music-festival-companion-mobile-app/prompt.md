# Music Festival Companion Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A responsive, zero-bezel mobile-first companion web app for [BRAND] at [FEST_CITY]. Attendees browse a rich 3-day schedule across 4 distinct stages (led by [STAGE_PRIMARY] and [STAGE_SECONDARY]), star artists into a persistent My Lineup timetable with live overlap/clash alerts, explore an interactive SVG Festival Grounds Map with walking-time estimates, and check live set updates — all persisted locally with zero backend.

- Audience: Festival attendees navigating crowded multi-stage venues on phones (and planners reviewing schedules on desktop/tablet).
- Goal: Eliminate missed headliners and schedule conflicts with sub-second stage filtering, thumb-friendly mobile navigation, and reliable offline-first schedule state.
- Tone: Electric, nocturnal, high-contrast, and ultra-legible — designed for one-thumb outdoor use.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/syne (600, 700, 800), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600) in src/main.tsx
  - Keep all fictional artists, 3-day set slots, 4 stages, SVG map coordinates, food/water amenities, and live alerts in src/content.ts and isolate localStorage read/write helpers in src/storage.ts
  - Never wrap the app in a fake phone bezel or device frame — the browser viewport IS the full app across 390px mobile (bottom tab bar) and 1440px desktop (left navigation rail + spacious split workspace)

## Variables
- [BRAND] — Festival name (default: "Solstice Sound"). Invented music festival brand
- [FEST_CITY] — Venue & city label (default: "Red Mesa Amphitheater · Santa Fe"). Location pill in app header
- [STAGE_PRIMARY] — Main headline stage name (default: "Helios Mainstage"). Largest stage in schedule and map
- [STAGE_SECONDARY] — Second electronic/indie stage (default: "Mirage Dome"). Secondary stage name
- [PASS_TIER] — Attendee wristband badge (default: "3-Day Weekend Pass"). Shown on wristband/pass tab
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/music-festival-companion-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Midnight Stage `#0B091A` — Primary full-bleed app canvas background
- Amplifier Plum `#16132B` — Elevated artist cards, schedule blocks, and bottom sheet surfaces
- Border Violet `#2A254B` — 1px dividers, inactive chips, and timetable grid lines
- Acid Lime `#C8FF2E` — Primary action accent, active tab highlight, saved My Lineup hearts, and live pulse
- Hot Coral `#FF4D6D` — Secondary festival accent, clash warning badges, and headliner highlights
- Stage Cyan `#38BDF8` — Water refill stations, secondary stage tag color, and map walking paths
- Pure Chalk `#F8FAFC` — High-contrast primary artist titles and set times
- Lavender Fog `#A5A3C2` — Genre sub-labels, durations, and secondary metadata

### Typography
- Festival wordmark, stage headers & headliner names: Syne (OFL), weights 600/700/800
- Body UI, artist bios & filters: Inter (OFL), weights 400/500/600/700
- Set timestamps, walking ETAs & live countdown: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: True 3-breakpoint responsive layout: <768px full-viewport mobile shell with sticky top day/stage strip and 64px fixed bottom tab bar (>=44px tap targets); >=768px persistent 240px left navigation rail + spacious two-column schedule-and-inspector desktop workspace.
- Radius: 12px tactile artist cards, 16px bottom sheets/drawers, and 999px filter pills.
- Motion: Crisp 180ms spring-like press feedback on Heart / Add-to-Lineup buttons and active tab switches
- Motion: Subtle pulsing Acid Lime live dot on 'Playing Now' sets (static dot under prefers-reduced-motion)
- Motion: Smooth bottom-sheet slide-up on mobile (and right-pane detail reveal on desktop) when tapping any artist card
- Imagery: Bespoke geometric SVG generative stage-poster artwork badges per artist (unique color-coded vinyl/waveform emblems) plus an interactive multi-layer SVG Festival Grounds Map — zero external stock URLs.

## Pages & Sections
### [BRAND] — Festival Companion (`index.html`)
1. **Adaptive App Navigation (Bottom Tab Bar on Mobile / Left Rail on Desktop)** — 4 primary destinations: 1) Schedule (full multi-stage lineup), 2) My Lineup (personalized saved schedule with badge count + Clash Detector banner), 3) Map (interactive SVG festival grounds map), and 4) Info & Pass (live alerts, offline status toggle, and digital wristband QR mock showing [PASS_TIER]). Header displays [BRAND] sonic-wave emblem, [FEST_CITY], and live 'Offline Cache Ready' green indicator.
   Layout: Fixed 4-tab bottom navigation bar on <768px mobile; sleek 240px vertical left rail on >=768px tablet/desktop with zero fake device frames.
2. **View 1 — Multi-Stage Timetable & Artist Detail Inspector** — Pre-populated with 24 original fictional indie, synthwave, jazz-fusion, and electronic acts across Day 1 (Fri), Day 2 (Sat), and Day 3 (Sun) on 4 color-coded stages ([STAGE_PRIMARY], [STAGE_SECONDARY], Canyon Acoustic Grove, Afterhours Warehouse). Features day selector pills, stage filter chips, search input, a 'Playing Now' featured live banner at top, and instant Heart buttons that toggle acts into My Lineup. Clicking an artist opens a rich Detail Drawer (mobile sheet / desktop side pane) showing set time, stage walking ETA, genre tags, bio, similar artists, and 'Remind 15m Before' toggle persisted in localStorage.
   Layout: Horizontal scrollable stage/day filter strip above a rich live-card list (mobile) or 7/5 schedule-plus-live-inspector split (desktop).
3. **View 2 — My Lineup & Automatic Set-Clash Detector** — Pre-seeded on first load with 6 saved sets (including 1 intentional overlapping clash pair so visitors immediately see the feature in action!). Displays a prominent Hot Coral '1 Schedule Clash Detected' alert banner highlighting overlapping times with one-tap 'Keep Set A' / 'Keep Set B' / 'Split Half-Set' resolution actions, plus a chronological personal itinerary showing walking time between consecutive stages and a 'Reset Demo Lineup' button.
   Layout: Chronological vertical itinerary timeline with color-coded stage rails, walking-connector pills, and clash resolution cards.
4. **View 3 — Interactive SVG Festival Grounds Map** — Detailed vector map of the [BRAND] grounds showing all 4 color-coded stages, Free Hydration Refill Stations, Food Court, Medical Tent, Merch Pavilion, Lockers, and Main Entrance, connected by dotted walking pathways. Includes category filter chips ('All', 'Stages', 'Water', 'Food', 'Safety'), zoom controls (1x / 1.4x), and clickable map pins that open a compact info card showing current act playing, crowd density bar, and walking minutes from Main Gate.
   Layout: Full-bleed interactive map viewport with floating filter chips, zoom controls, and selected-pin bottom detail card.
5. **View 4 — Live Alerts, Wristband Pass & Festival Utility** — Displays 4 realistic timestamped festival alerts (stage weather update, surprise guest set at [STAGE_SECONDARY], shuttle loop frequency, hydration reminder), an interactive Digital Wristband Pass card displaying [BRAND], [PASS_TIER], and crisp procedural SVG QR code (with Tap-to-Brighten screen boost toggle), plus an interactive Emergency / Meet-Up Pin note saved to localStorage.
   Layout: 2-column desktop / single-column mobile utility grid with high-contrast pass card and alert feed.

## Assets
- font: Self-hosted via @fontsource/syne, @fontsource/inter, and @fontsource/jetbrains-mono
- icon: lucide-react (ISC license) for bottom tabs, heart/clash icons, map pins, audio indicators, and wristband controls
- image: Bespoke inline SVG interactive festival grounds map, procedural QR wristband graphic, and geometric artist waveform emblems

## Don'ts
- Always set base: './' in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
- NEVER draw a fake phone bezel, iPhone notch, or device mockup frame around the app — the viewport itself IS the app.
- No backend, external APIs, CDN scripts, or Google Fonts links — persist all lineup favorites, reminders, and notes cleanly in localStorage.
- No source maps in production build (build.sourcemap: false) and keep dist/ under 20 MB.
- Never use real festivals or real musicians (no Coachella, Glastonbury, Tomorrowland, Lollapalooza, Bonnaroo, Burning Man, real band names).
- Never display specific calendar years anywhere in dates, passes, or footers (use 'Day 1 · Fri', 'Day 2 · Sat', 'Day 3 · Sun').
- Never render an empty My Lineup on first visit; pre-populate realistic saved sets including one resolvable clash, with zero horizontal overflow on 390x844 mobile and zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/music-festival-companion-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
