# New Year OKR Quarterly War Room

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship dark-mode quarterly OKR Strategic War Room web application for [BRAND] ([WORKSPACE] — [CYCLE_EDITION]). Opens directly into a live, preloaded personal and team Q1-Q4 strategic command workspace with an interactive Objective-to-Key-Result hierarchy tree, inline progress sliders with real-time rollup math, 0-10 confidence traffic-light LED gauges, SVG radial health rings, quarterly cadence bar charts, Q1/Q2/Q3/Q4 and Personal/Team filters, a Weekly Check-In reflection log keyed to evergreen Cycle Weeks, a full Add/Edit Objective and Key Result modal, localStorage persistence, synthesized Web Audio tactile feedback with a mute toggle, and genuine one-click Markdown and JSON file exports.

- Audience: Startup founders, engineering and product leads, small operating teams, and ambitious solo builders managing personal and company quarterly OKRs from New Year kickoff through Q4 review.
- Goal: Deliver an immediately usable, museum-grade dark SaaS productivity web application that feels like a $49+ commercial strategic cockpit on first load, letting users inspect, drag, score, filter, reflect on, create, persist, and export real quarterly OKRs entirely offline in the browser.
- Tone: Calm, executive, crisp, high-precision analytical clarity — zero fluff, zero motivational cliches, zero hardcoded calendar years or dates.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load cleanly from any subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx and map font families in tailwind.config.ts.
  - Centralize all brand variables, preloaded Q1-Q4 team and personal Objectives, 21 realistic Key Results, and 4 Cycle Week reflection check-ins inside a single clean src/content.ts module so swapping variables or sample data takes two minutes.
  - Implement a zero-dependency Web Audio API tactile synthesizer in src/lib/audio.ts (mechanical detent click, stepped slider tick, harmonic completion chime, muted delete thud) initialized lazily after first user gesture with persistent mute preference.
  - Persist full workspace state (objectives, key results, check-ins, active cycle week, audio mute state) to localStorage under a versioned key derived from [BRAND_SLUG], with schema-safe fallback to src/content.ts defaults and a Reset Sample Data control.
  - Implement genuine Blob downloads in src/lib/export.ts for Markdown (.md) executive reports, JSON (.json) workspace backups, JSON state import, and clipboard copy with toast confirmation.

## Variables
- [BRAND] — Application name (default: "NorthStar OKR"). Fictional name of the OKR strategic war room app shown in the rail header and browser title.
- [BRAND_SLUG] — URL and file slug (default: "northstar-okr"). Lowercase hyphenated identifier used for localStorage keys and exported .md / .json filenames.
- [WORKSPACE] — Workspace or team name (default: "Meridian Product Guild"). Name of the fictional company, studio, or personal guild shown in the war room header.
- [OWNER_NAME] — Default lead owner (default: "Elena Vance"). Fictional workspace lead assigned to personal objectives and default new check-ins.
- [CYCLE_EDITION] — Evergreen cycle label (default: "New Year Cycle"). Evergreen seasonal or annual edition label without any calendar year (e.g. New Year Cycle, Annual Flight Plan).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-okr-quarterly-war-room in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-okr-quarterly-war-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-okr-quarterly-war-room · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
