# Swimming Pool Lane & Pass Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first aquatic center lap-lane reservation, real-time water temperature and crowding monitor, swim log, and digital pass mini-app for [POOL_WING], featuring a live [WATER_TEMP] water clarity telemetry pill, an interactive 8-lane pool occupancy diagram across Slow, Medium, and Fast lanes, a tactile [PUNCH_PACK] punch card, and a smart [LOCKER_CODE] QR check-in wallet. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it displays a clean minimalist framed interactive mobile showcase beside a synchronized architectural overview rail. All lane bookings, punched swims, locker selections, and logged lap sessions persist to localStorage with zero external network calls.

- Audience: Daily lap swimmers checking lane space and water temperature before heading to the pool, boutique aquatic clubs, and health-fitness mobile product teams.
- Goal: Help swimmers check real-time 8-lane pace crowding and 27.5°C water clarity at a glance, reserve a lap lane in seconds, track weekly swim distance and 100m split pace, and scan in seamlessly with a 10-swim punch card and locker QR.
- Tone: Crisp, sunlit, athletic, calm, and high-clarity — like stepping onto a fresh morning indoor pool deck.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all relative asset paths resolve cleanly without source maps.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables, 8-lane pool telemetry (pace tier Slow/Medium/Fast, swimmer counts, target pace /100m, lane direction, depth), water-quality metrics (27.5°C temp, 99% clarity, pH 7.4, UV filtration), relative 45-min lap session windows, smart locker zones, gear loan add-ons, 10-swim punch card defaults, and seeded swim log sessions in src/content.ts.
  - Persist selected lane, active reservation slot, assigned locker code, remaining punch-card stamps (starting at 7 of 10), locker unlock state, and personal swim log history in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/pool, #/book, #/log, #/pass), defaulting smoothly to #/pool when opened without a hash.

## Variables
- [BRAND] — Aquatic club brand name (default: "AquaLane Club"). Fictional lap-swim club displayed in the header, pass wallet, and desktop overview rail.
- [POOL_WING] — Pool deck wing and length label (default: "East Pavilion · 50m Olympic Pool"). Fictional aquatic facility deck shown beneath the club name and on the pass card.
- [WATER_TEMP] — Live pool water temperature readout (default: "27.5°C"). Target lap-pool temperature featured inside the live water telemetry pill.
- [PUNCH_PACK] — 10-swim punch pass title and price (default: "10-Swim Punch Card ($120)"). Multi-visit punch card pack name displayed in booking payment and pass wallet.
- [LOCKER_CODE] — Default assigned smart locker ID (default: "Locker #B-114"). Fictional smart locker number linked to the turnstile QR check-in pass.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swimming-pool-lane-pass-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/swimming-pool-lane-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/swimming-pool-lane-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
