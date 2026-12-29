# Kayak Paddleboard Rental Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first waterfront kayak and stand-up paddleboard hourly rental mini-app operating at [HARBOR_ZONE] with harbor lead [DOCK_MASTER], offering [SOLO_RATE] single kayaks and [TANDEM_RATE] tandem kayaks. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized harbor telemetry rail. All selected launch piers, hourly craft and drybag/life-vest gear configurations, signed digital safety waivers, and active paddle timer sessions persist to localStorage with zero external network calls.

- Audience: Weekend kayakers and paddleboarders renting gear right from the pier, coastal resort guests checking calm water conditions, and waterfront rental operators.
- Goal: Let paddlers verify live wind and water-temperature safety on an interactive harbor map, configure a kayak or SUP with drybag and life-vest sizing, toggle a digital safety waiver, and track their live active paddle timer effortlessly on mobile.
- Tone: Sunlit nautical, crisp frosted daylight, maritime clarity, reassuring safety craft and effortless coastal energy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [HARBOR_ZONE], [DOCK_MASTER], [SOLO_RATE], [TANDEM_RATE]), 3 interactive harbor launch piers with SVG coordinates, scenic route metadata, and 3 relative weather snapshots (Now, +2 hrs, Sunset Drift), 4 watercraft options with SVG artwork keys, life-vest size options, 4 drybag/accessory add-ons, and waiver clauses in src/content.ts.
  - Persist selected launch pier, craft choice, rental duration, PFD life-vest sizes, gear add-ons, digital safety waiver checklist/signature state, active paddle timer status/elapsed seconds, and completed session receipts in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/harbor, #/fleet, #/waiver, #/timer), defaulting cleanly to #/harbor when opened with no hash.

## Variables
- [BRAND] — Waterfront kayak & SUP rental name (default: "TideDock"). Fictional coastal boatyard and paddle rental brand shown in top bar, harbor map, and dock pass.
- [HARBOR_ZONE] — Harbor pier complex label (default: "Pelican Cove · 3 Launch Piers"). Short fictional waterfront pier location displayed beneath the brand wordmark.
- [DOCK_MASTER] — Harbor safety lead name (default: "Capt. Linnea Brooks"). Fictional dock master shown on the safety briefing and digital waiver footer.
- [SOLO_RATE] — Single kayak hourly rate (default: "$24/hr"). Transparent hourly rate label shown on the Solo Touring Kayak card.
- [TANDEM_RATE] — Tandem kayak hourly rate (default: "$36/hr"). Transparent hourly rate label shown on the Tandem Harbor Kayak card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kayak-paddleboard-rental-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kayak-paddleboard-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kayak-paddleboard-rental-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
