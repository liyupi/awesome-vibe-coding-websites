# Coastal Tide Swell Planner App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel nautical daylight coastal tide and swell planner PWA ([BRAND], default break '[DEFAULT_BREAK]', coast '[DEFAULT_REGION]'). Features an interactive touch-scrubbable harmonic tide curve SVG, swell/wind compass scorecard, lunar spring/neap dial, 6 curated coastal breaks, `m`/`ft` unit toggle, and offline localStorage session log.

- Audience: Coastal surfers, cold-water swimmers, sea kayakers, tidal-pool explorers, and harbor sailors checking daily tide windows.
- Goal: Make checking today's exact rising/falling tide height and cleanest offshore swell window effortless and visually calming in a single glance.
- Tone: Sunlit nautical chart monograph — warm chalk-sand daylight paper, deep sea-slate typography, translucent tidal teal curves, and crisp terracotta dawn/offshore accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render a genuine zero-bezel mobile PWA layout (`max-w-[430px] min-h-screen mx-auto` on desktop resting over a quiet `#EFECE6` backdrop, full edge-to-edge on 390x844 mobile — NEVER render fake iPhone bezels, notches, Dynamic Islands, or fake OS status bars).
  - Compute realistic deterministic harmonic tide curves (`h(t) = z0 + A1*cos(w1*t - phi1) + A2*cos(w2*t - phi2)`) for 6 coastal breaks across 7 relative days (`Today`, `Tomorrow`, `Day +2`..`Day +6` — zero calendar years!), supporting pointer/touch scrubbing along the SVG curve to read exact height, tide state (`Rising +0.42 m/hr`), and optimal surf/swim rating at any minute of the day, plus localStorage favorites and session notes.

## Variables
- [BRAND] — Coastal tide planner app name (default: "TideGlass"). Invented nautical utility PWA brand
- [DEFAULT_BREAK] — Default coastal spot name (default: "Driftwood Cove"). Invented coastal break loaded first
- [DEFAULT_REGION] — Coastal coordinates subtitle (default: "West Headland · 43.8°N"). Subtle geographic caption without years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/coastal-tide-swell-planner-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/coastal-tide-swell-planner-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
