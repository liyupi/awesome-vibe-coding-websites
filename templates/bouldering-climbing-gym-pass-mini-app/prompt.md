# Bouldering Climbing Gym Pass Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first indoor bouldering gym day-pass, interactive wall-sector route-reset map, personal V0–V10 Flash/Send logbook, and climbing gear rental mini-app for [GYM_HALL], set by head route-setter [HEAD_SETTER], with [DAY_PASS] entry passes and [SHOE_RENTAL] climbing shoe rentals. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it pairs a clean minimalist architectural mobile viewport shell with a synchronized tactical gym telemetry rail. Sector filters, V-grade Flash/Send ticks, attempt counts, custom beta notes, shoe/chalk rental bookings, and check-in pass vouchers all persist in localStorage with zero external network calls.

- Audience: Indoor boulderers tracking V-grade sends and fresh route resets, independent climbing gyms digitizing passes and gear rentals, and fans of industrial warm-paper tactical UI.
- Goal: Let climbers explore fresh-set wall sectors on an interactive map, tick Flashes and Sends into a live V-grade pyramid, add shoe and chalk rentals to a day pass, and check in with a QR pass in seconds.
- Tone: Industrial warehouse utility, tactical field-logbook clarity, chalky warm-paper tactility, crisp stenciled coordinates, punchy climbing-hold color coding.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them to display, sans, and mono in tailwind.config.ts.
  - Centralize all brand variables ([BRAND], [GYM_HALL], [HEAD_SETTER], [DAY_PASS], [SHOE_RENTAL]), the 5 angular SVG wall sectors with coordinates and wall angles, 8 pre-populated V1–V10 boulder problems with hold colors and styles, initial ticked sends and projects, pass/rental tiers, and weekly weekday reset rotation in src/content.ts.
  - Persist active sector/grade filters, Flash/Send/Project tick statuses, attempt counts, custom beta notes, selected pass tier, EU climbing shoe size, chalk add-ons, and active rental voucher in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/walls, #/log, #/gear, #/pass), defaulting cleanly to #/walls when opened with no hash.

## Variables
- [BRAND] — Indoor bouldering gym brand (default: "ChalkGrid"). Fictional bouldering warehouse brand displayed in top bar, floorplan header, and check-in QR pass.
- [GYM_HALL] — Warehouse hall & wall count (default: "Foundry Bay · 5 Walls"). Compact fictional venue subtitle displayed on the top bar and check-in voucher.
- [HEAD_SETTER] — Head route-setter name (default: "Kieran Park"). Fictional route-setter credited on fresh weekly boulder resets and benchmark climbs.
- [DAY_PASS] — Standard day-pass price tag (default: "$22 Day Pass"). Transparent single-visit entry price shown on the rental builder and pass card.
- [SHOE_RENTAL] — Climbing shoe rental add-on (default: "$6 Shoes"). Short shoe rental rate badge shown in the gear add-on module.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bouldering-climbing-gym-pass-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bouldering-climbing-gym-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bouldering-climbing-gym-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
