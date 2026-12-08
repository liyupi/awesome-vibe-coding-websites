# Trail Running Elevation Pace App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel alpine topographic daylight trail-running PWA ([BRAND], default course '[DEFAULT_COURSE]', profile '[DEFAULT_STATS]'). Combines a touch-scrubbable SVG mountain ridge elevation profile with Minetti-style Grade-Adjusted Pace split tables, clickable aid-station cutoffs, carb/hydration timer, `km`/`mi` toggle, and offline trail log.

- Audience: Trail runners, skyrunners, ultra-marathoners, and mountain endurance athletes planning elevation pacing and fueling splits.
- Goal: Give trail runners an instant, super-readable elevation profile and realistic grade-adjusted aid-station split plan right on their phone with zero bloat.
- Tone: Swiss topographic alpine trail map — warm sunlit mountain chalk, fine contour linework, pine-spruce ink, terracotta elevation markers, and crisp tabular pace numerals.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render a genuine zero-bezel mobile PWA layout (`max-w-[430px] min-h-screen mx-auto` over `#EFECE5` topographic chalk on desktop, edge-to-edge on 390x844 mobile — NEVER render fake iPhone bezels, notches, Dynamic Islands, or OS status bars).
  - Implement realistic Minetti-polynomial Grade-Adjusted Pace (GAP) cost equations (`src/lib/gapEngine.ts`) across 5 detailed fictional mountain courses, computing segment pace, cumulative elapsed time, vertical gain/loss (`+D / -D`), cutoff safety buffer, pointer/touch elevation scrubbing, a live Carb/Hydration fueling countdown timer, `km`/`mi` switch, and localStorage trail journal.

## Variables
- [BRAND] — Trail running pace app name (default: "RidgePace"). Invented alpine trail endurance PWA brand
- [DEFAULT_COURSE] — Default mountain trail course (default: "Granite Ridge 50K"). Fictional course pre-loaded on frame 1
- [DEFAULT_STATS] — Course distance & elevation gain (default: "50.2 km · +2,480 m D+"). Displayed beneath course selector
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/trail-running-elevation-pace-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/trail-running-elevation-pace-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/trail-running-elevation-pace-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
