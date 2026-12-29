# Luggage Storage Drop Locker Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first city transit-hub luggage drop-off and smart locker booking mini-program serving [CITY_DISTRICT] with flagship kiosks at [FEATURED_HUB], hourly rates starting at [HOURLY_RATE]/hr, and standard baggage protection up to [INSURANCE_CAP]. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted-daylight architectural mobile viewport container beside a synchronized live locker booking manifest rail. Core workflows include a rich interactive SVG vector neighborhood hub map with live open bay pins, a Carry-On vs Large Trunk dimensional size picker with orthographic SVG locker cutaway, a live hourly rate meter with daily cap logic and insurance badge, and a one-tap bay unlock QR pass — all persisted to localStorage with zero external requests and zero calendar dates.

- Audience: Day-trippers, rail and ferry commuters storing bags between check-out and departure, transit hospitality operators deploying automated locker kiosks, and Swiss minimal mobile UI builders.
- Goal: Let a traveler locate the nearest transit hub with open bays on a crisp vector map, pick the exact Carry-On or Large Trunk locker size, meter their hourly stay with clear insurance protection, and unlock an assigned bay with one tap in under forty-five seconds.
- Tone: Swiss International Typographic precision, crisp frosted daylight glass, calm architectural transit-wayfinding clarity, authoritative tabular metering, and sharp Transit Vermilion accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [CITY_DISTRICT], [FEATURED_HUB], [HOURLY_RATE], [INSURANCE_CAP]), 5 fictional neighborhood transit locker hubs with SVG map coordinates and live open bay counts by size, 3 locker compartment tiers (Carry-On, Large Trunk, Oversize) with centimeter dimensions and hourly/cap rates, 4 relative drop-off windows, and default active bay reservation data in src/content.ts.
  - Persist selected transit hub, active hub filter chip, chosen locker size and bay count, hourly stay duration (1-12 hrs), relative drop-off window, extended insurance add-on toggle, active locker reservation, and electromagnetic bay latch state (locked/unlocked) in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/map, #/sizes, #/meter, #/unlock), defaulting cleanly to #/map when opened with no hash.

## Variables
- [BRAND] — Smart luggage locker brand name (default: "StowSpot"). Fictional transit-hub luggage drop-off and smart locker mini-app brand.
- [CITY_DISTRICT] — Primary city transit zone name (default: "Central Rail District"). Short fictional neighborhood zone displayed on the vector map header.
- [FEATURED_HUB] — Default pre-selected locker hub (default: "Central Station · Concourse B"). Primary rail or transit concourse locker bank highlighted on initial load.
- [HOURLY_RATE] — Carry-On locker base hourly rate (default: "$2.50"). Starting hourly rate for a standard Carry-On smart locker bay.
- [INSURANCE_CAP] — Included baggage insurance badge (default: "$1,500 Covered"). Standard luggage protection badge shown on hub cards, rate meter, and unlock pass.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/luggage-storage-drop-locker-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/luggage-storage-drop-locker-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/luggage-storage-drop-locker-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
