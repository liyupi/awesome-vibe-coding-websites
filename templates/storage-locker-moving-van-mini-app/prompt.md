# Storage Locker Moving Van Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first Swiss-industrial frosted-daylight on-demand urban moving van, cargo delivery, storage locker, and helper crew booking mini-app operating across [METRO_HUB], dispatched with crew captain [LEAD_DRIVER], starting at [VAN_BASE] for compact vans with optional [LOCKER_HUB] drop-off storage. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized dispatch overview rail. Core workflows include a visual vehicle load-size selector (Compact Van / Box Truck / XL Cargo) with live SVG cargo blueprints, an elevator-vs-stairs access toggle with floor picker, a helper count stepper (0–3), a live distance fare breakdown map, and an itemized booking confirmation pass — all persisted to localStorage with zero external network calls.

- Audience: Urban renters moving studios or apartments, small businesses hauling furniture and event crates, self-storage locker customers, and logistics product teams.
- Goal: Let customers visualize exact cargo capacity, toggle stairs vs. elevator access and crew helpers, verify live distance-based itemized pricing on a clear route map, and lock in a confirmed moving dispatch in under two minutes.
- Tone: Swiss-industrial precision, frosted daylight clarity, utilitarian honesty, crisp tabular metrics, and high-visibility safety-orange confidence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [METRO_HUB], [LEAD_DRIVER], [VAN_BASE], [LOCKER_HUB]), the 3 vehicle tiers (Compact Van, Box Truck, XL Cargo with exact metric LxWxH dimensions, cubic-ft volume, payload kg, base fare, and per-km rate), interactive cargo item presets, 4 urban corridor route presets with SVG coordinates, and storage/dolly add-on pricing in src/content.ts.
  - Persist selected vehicle tier, cargo estimator items, pickup window, elevator-vs-stairs toggle and floor count, helper crew count, selected gear/storage locker add-ons, route distance km, and confirmed itemized dispatch ticket in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/fleet, #/crew, #/route, #/dispatch), defaulting cleanly to #/fleet when opened with no hash.

## Variables
- [BRAND] — On-demand moving van brand (default: "HaulSwift"). Fictional urban moving van and cargo dispatch brand shown across headers and dispatch receipts.
- [METRO_HUB] — Service zone & city sector (default: "Midtown Grid · Sector 4"). Short fictional urban logistics district shown in the top bar and route map.
- [LEAD_DRIVER] — Assigned captain & vehicle unit (default: "Marcus Webb · Unit 14"). Fictional dispatch driver and truck unit displayed on the booking confirmation pass.
- [VAN_BASE] — Compact van starting base fare (default: "$49 Base"). Transparent starting vehicle dispatch rate shown on the Compact Van card.
- [LOCKER_HUB] — Partner mini-storage locker name (default: "GridBox Self-Storage"). Fictional climate-controlled urban storage locker facility featured as a booking add-on.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/storage-locker-moving-van-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/storage-locker-moving-van-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/storage-locker-moving-van-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
