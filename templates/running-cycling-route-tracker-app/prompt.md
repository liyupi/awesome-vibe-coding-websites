# Running Cycling Route Tracker App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A kinetic, responsive mobile-first outdoor running & cycling activity tracker PWA for [BRAND] ([ATHLETE_NAME]). CRITICAL: NEVER draw a fake phone frame or bezel around the app — the viewport itself IS the live app (<768px mobile uses a fixed 4-tab bottom bar with >=44px touch targets: Feed, Record, Routes, Stats; >=768px desktop uses a 236px left rail + split map/telemetry workspace). High-energy athletic telemetry palette: trail obsidian (#0D1117), topo charcoal (#151B23), kinetic trail orange (#FF5A1F), cardio neon lime (#A3E635), altitude ice cyan (#38BDF8), and crisp white ink (#F8FAFC). Pre-populated with realistic fictional workouts on load (never empty): (1) Feed Tab: 5 realistic logged runs & rides (e.g. 'Marin Ridge Tempo 10K', 'Harbor Loop Recovery Ride', 'Pine Crest Hill Repeats' — zero calendar years, uses 'This Morning', 'Yesterday', '3d ago') each showing mini SVG route trace, distance km, pace min/km, elevation gain m, and tap-to-inspect Split & Elevation Drawer; (2) Record Tab (GENUINELY INTERACTIVE): Live Simulated GPS Activity Recorder with Run / Ride sport switcher, selectable route course, Start / Pause / Finish & Save controls driving real ticking duration, simulated live distance km, current pace, cadence spm, and an animated glowing beacon progressing along a detailed multi-contour SVG topographic trail map — clicking 'Finish & Save' prepends the new workout directly into Feed and updates Stats in localStorage; (3) Routes Tab: 5 curated local running & cycling courses filterable by Road / Trail / Gravel with stylized SVG map + interactive Elevation Profile Chart showing climb grades %; (4) Stats Tab: Weekly Training Load SVG bar chart (Mon-Sun km), Personal Record medals (5K, 10K, Half, Longest Ride), and Shoe/Bike Gear Mileage Tracker with visual wear bars (e.g. 'CloudTrail 2 · 418 / 600 km') plus '+ Add Gear' modal persisted in localStorage.

- Audience: Runners, cyclists, endurance coaches, and fitness app makers seeking an energetic, responsive zero-bezel outdoor telemetry PWA.
- Goal: Deliver a tactile, live-recording running & cycling tracker PWA with stylized topographic SVG route maps, elevation charts, and clean localStorage persistence across desktop and mobile.
- Tone: Energetic, crisp, athletic, data-clear — precision GPS sport watch clarity on the web.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx.
  - Centralize starter workouts, 5 stylized SVG topographic route paths + elevation arrays, PR badges, and shoe/bike gear records in src/content.ts; persist recorded workouts and gear mileage in localStorage.

## Variables
- [BRAND] — Activity tracker app name (default: "Strideline"). Fictional outdoor running & cycling app name
- [ATHLETE_NAME] — Default athlete profile name (default: "Sora Lind"). Fictional athlete name
- [HOME_TRAILS] — Default trail region label (default: "Pacific Headlands · Coastal Loops"). Fictional local running/cycling area
- [WEEKLY_GOAL_KM] — Weekly distance target (default: "55 km"). Weekly volume target shown in Stats
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/running-cycling-route-tracker-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/running-cycling-route-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
