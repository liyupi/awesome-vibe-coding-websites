# EV Charging Route Companion App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp, responsive mobile-first EV charging station finder and road-trip range planner PWA for [BRAND] paired with [VEHICLE_MODEL]. CRITICAL: NEVER draw a fake phone bezel or device mockup around the app — the browser viewport itself IS the app (<768px mobile uses a fixed 4-tab bottom bar with >=44px touch targets: Map, Charge, Trips, Vehicle; >=768px desktop uses a 236px left rail + split map/inspector workspace). Clean Scandinavian cockpit palette: slate asphalt (#0C1116), cockpit panel (#141B23), electric charge emerald (#10B981), ultra-fast cyan (#38BDF8), low-battery amber (#F59E0B), and crisp white ink (#F8FAFC). Pre-populated with rich EV network data on load (never empty): (1) Map Tab: Stylized interactive SVG Highway Corridor & Fast-Charger Map showing 8 invented charging hubs (e.g. Coastal Hub 350kW, Ridge Plaza 250kW, Pinecrest Rest 150kW) filterable by Minimum kW (All / 150kW+ / 350kW Ultra) and Connector (NACS / CCS / Type 2) — clicking any pin opens a live Station Detail Drawer showing Open Stalls (`6 / 8 Free`), kWh rate (`$0.41/kWh`), amenities (Coffee, Restroom, Canopy), and 'Start Charge Here' shortcut; (2) Charge Tab (GENUINELY INTERACTIVE): Live Simulated Fast-Charging Session Console featuring an animated circular SoC % Gauge, real-time kW Power Tapering SVG Curve (peaking 240kW -> tapering cleanly past 80%), kWh added, elapsed minutes, live estimated cost $, Start/Stop Charge button, and adjustable Charge Limit slider (70%-100%); (3) Trips Tab: Interactive Road-Trip Range & Stop Planner where adjusting Starting SoC %, Outside Temperature (-5°C to 30°C cold-weather range factor), and Route Corridor recalculates Arrival Battery % and optimal fast-charge stop durations cleanly; (4) Vehicle Tab: Battery capacity (78 kWh), efficiency (Wh/km), preferred connector, and home off-peak tariff settings persisted cleanly in localStorage.

- Audience: EV drivers, electric mobility startups, charging network operators, and automotive HMI designers.
- Goal: Deliver a calm, automotive-grade zero-bezel EV companion PWA uniting an interactive SVG fast-charger map, live charging curve gauge, and cold-weather route planner.
- Tone: Automotive-crisp, serene, trustworthy, high-clarity — modern EV instrument cluster poise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx.
  - Centralize 8 corridor fast-charging hubs, 3 multi-stop highway routes, kW taper curve points, and vehicle presets in src/content.ts; persist charge limit, vehicle battery profile, and favorite stations in localStorage.

## Variables
- [BRAND] — EV companion app name (default: "VoltRoute"). Fictional EV charging & route companion app name
- [VEHICLE_MODEL] — Default EV profile name (default: "Nordic E-400 Long Range"). Fictional electric vehicle model name
- [CORRIDOR_REGION] — Default highway network label (default: "Pacific Coast Corridor"). Fictional highway charging corridor
- [BATTERY_KWH] — Usable battery pack size (default: "82 kWh"). Default usable battery capacity
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ev-charging-route-companion-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ev-charging-route-companion-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
