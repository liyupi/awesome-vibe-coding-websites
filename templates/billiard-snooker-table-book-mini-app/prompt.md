# Billiard Snooker Table Book Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first modern billiards and snooker parlor live table booking mini-program at [PARLOR_WING], offering 9-Ball tables from [NINE_BALL_RATE], 12-foot Championship Snooker tables from [SNOOKER_RATE], and live [OPEN_TABLES] floorplan telemetry. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark velvet architectural mobile viewport showcase beside a synchronized club-concierge overview rail. Core workflows include an interactive SVG parlor floorplan highlighting open vs occupied 9-Ball and Snooker tables with relative booking slots, a live QR table-light billing timer with real-time per-minute charge calculation, a pro cue & chalk kit rental selector with cue-weight presets, and an integrated lounge drink & bar-bites tab with multi-player bill splitting — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Billiards and snooker enthusiasts reserving live parlor tables, upscale pool lounges launching member mini-programs, and dark velvet luxury mobile UI builders.
- Goal: Let guests inspect open 9-Ball and Snooker tables on the parlor floorplan, control their QR table-light billing timer, add pro cue rentals, and run a shared lounge drink tab in under a minute.
- Tone: Private members velvet club luxury: deep tournament baize emerald, nocturnal obsidian, warm brushed brass illumination, unhurried hospitality clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/playfair-display (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables ([BRAND], [PARLOR_WING], [NINE_BALL_RATE], [SNOOKER_RATE], [OPEN_TABLES]), 6 interactive parlor floorplan tables (4 nine-ball and 2 championship 12-ft snooker tables with SVG floorplan coordinates, status, cloth spec, and hourly rate), 5 relative arrival booking windows, 4 pro cue & chalk rental add-ons, 4 cue-weight presets, and 6 original zero-trademark house lounge drinks & bar plates in src/content.ts.
  - Persist active table selection, floorplan filter, relative arrival slot, live table-light ON/OFF state, elapsed billing seconds, session billing mode (Open Meter vs 2-Hr Block), selected pro cue rentals & cue weight, lounge drink quantities, split-bill player count (1-4), and confirmed tab settlement in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/floorplan, #/timer, #/cues, #/tab), defaulting cleanly to #/floorplan when opened with no hash.

## Variables
- [BRAND] — Billiards & snooker club name (default: "CueClub"). Fictional modern billiards and snooker parlor brand shown in top bar, desktop rail, and QR table pass.
- [PARLOR_WING] — Parlor floor & lounge wing (default: "Belmont Salon · Mezzanine"). Short fictional club wing subtitle shown in the sticky header and table-light pass.
- [NINE_BALL_RATE] — 9-Ball table hourly rate (default: "$24/hr"). Standard 9-Ball hourly rate displayed on the floorplan inspector and live billing timer.
- [SNOOKER_RATE] — 12-Ft Snooker table hourly rate (default: "$34/hr"). Championship 12-foot Snooker hourly rate displayed on snooker table cards and billing meter.
- [OPEN_TABLES] — Live open tables status chip (default: "3 Tables Open"). Compact readiness badge displayed in the sticky top header and desktop parlor rail.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/billiard-snooker-table-book-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/billiard-snooker-table-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/billiard-snooker-table-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
