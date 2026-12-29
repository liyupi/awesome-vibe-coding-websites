# Boardgame Cafe Table Lobby Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first tabletop boardgame lounge room booking, open-player group finder, and digital shelf library mini-app located in [NEIGHBORHOOD] ([OPEN_HOURS], [TABLE_RATE]) with an active session console for [ACTIVE_BOOTH]. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean framed interactive mobile showcase beside a synchronized architectural control rail. Key workflows include a filterable fictional boardgame catalog (by player count, play time, and weight), interactive open-table join cards and a host-a-table sheet, a live private booth timer with tactile dice roller and room booking switcher, and a persistent floating snack-to-table order pill — all backed by localStorage with zero external network calls.

- Audience: Boardgame cafe owners, tabletop hobbyists looking for open seats, friend groups booking private game booths, and hospitality designers prototyping warm tactile mobile apps.
- Goal: Let guests discover games matching their group size and time window, claim seats at open tables, monitor their private booth timer, roll for first player, and order card-friendly snacks straight to their table.
- Tone: Warm, tactile, editorial, welcoming, and craft-focused like a lovingly curated wooden tabletop parlor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure serif, sans, and mono families in tailwind.config.ts.
  - Centralize all brand variables, 8 completely invented fictional boardgame catalog entries (with shelf codes, player counts, play times, weights, setup hooks, and box color tokens), initial open tables, private booth inventory, and card-safe cafe snacks in src/content.ts.
  - Implement a lightweight Web Audio API synthesizer in src/lib/tabletopAudio.ts that activates only after a user gesture, honors a visible mute button, and produces soft wooden meeple taps, a tumbling wooden die rattle, and a warm brass table-bell chime.
  - Persist joined table seats, newly hosted open tables, borrowed booth games, live booth timer state, room reservation selection, snack tray items, submitted snack orders, and audio mute state in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/lobby, #/library, #/booth, #/snacks), defaulting cleanly to #/lobby when opened with no hash.

## Variables
- [BRAND] — Boardgame lounge brand name (default: "Dice & Oak Lounge"). Fictional tabletop cafe name displayed in header, desktop showcase rail, and booth receipts.
- [NEIGHBORHOOD] — Cafe neighborhood location (default: "Alder Quarter · Old Mill"). Fictional neighborhood label shown in the top header and editorial overview.
- [ACTIVE_BOOTH] — Active private booth name (default: "Oak Booth 03"). Default booked table/booth shown in the live timer and snack delivery pill.
- [TABLE_RATE] — Table cover pricing note (default: "$8 play pass · 3 hrs"). Short pricing line shown on the overview panel and booth booking header.
- [OPEN_HOURS] — Daily lounge operating hours (default: "Open 13:00 – 23:00"). Relative daily hours string with zero calendar dates or years.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boardgame-cafe-table-lobby-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boardgame-cafe-table-lobby-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boardgame-cafe-table-lobby-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
