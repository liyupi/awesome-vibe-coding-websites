# Cron Expression Schedule Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
[BRAND] is a daylight Swiss interactive cron expression builder, human-readable explainer, 24-hour radial and linear fire visualizer, multi-timezone execution simulator (UTC, New York, London, Tokyo, plus custom fifth zone), DST collision analyzer, misfire/downtime recovery tester, multi-job overlap conflict detector, and preset library—powered by a real client-side TypeScript cron parser with zero backend.

- Audience: Backend engineers, site reliability engineers, DevOps specialists, data platform teams, and indie developers who debug recurring jobs, audit multi-region batch timing, and prevent silent DST or overlap incidents.
- Goal: Provide an immediate, zero-friction daylight workbench where users build or paste any 5-field cron expression, understand exactly when it fires across global regions using relative weekday/time labels, catch DST and multi-job overlap conflicts, and simulate worker outage recovery policies offline.
- Tone: Daylight Swiss instrument precision—crisp 1px grid hairlines, high-contrast midnight-ink command ribbon, tabular monospace readouts, and clear cobalt/vermilion/emerald signal coding.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/space-grotesk (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600, 700) in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace).
  - Centralize all default workspace copy, pre-populated 5-job fleet, 12 curated cron presets, and timezone catalog in src/content.ts so swapping variables cleanly updates every brand and default schedule label.
  - Implement a pure, deterministic client-side 5-field Unix cron parser, plain-English translator, relative next-25 run generator, DST hazard analyzer, overlap detector, and misfire policy engine in src/lib/cronEngine.ts supporting *, */n, a-b, a-b/n, comma lists, named weekdays (SUN-SAT), and named months (JAN-DEC) with clear per-field validation errors.
  - Compute all upcoming runs on a clean relative weekday & offset timeline anchored to a weekday cycle (e.g. 'Today · Mon 14:15', 'Tomorrow · Tue 00:15', 'Day +3 · Thu 08:15', '+4h 15m')—never rendering 4-digit calendar years or hardcoded fixed calendar dates anywhere in the UI.
  - Persist the multi-job fleet and user preferences in localStorage and sync the active cron expression to URL hash state (#cron=...) so reloading or sharing retains the exact schedule.

## Variables
- [BRAND] — Workbench Brand Name (default: "TaktGrid"). Short invented name for the cron simulator application
- [WORKSPACE_NAME] — Workspace Environment Tag (default: "CORE SCHEDULER · PROD-SIM"). Technical environment label displayed in the top instrument bar
- [DEFAULT_CRON] — Initial Cron Expression (default: "15 */4 * * 1-5"). Valid 5-field cron expression pre-loaded on initial render
- [PRIMARY_JOB_NAME] — Primary Job Identifier (default: "ledger-reconcile-sweep"). Default job slug shown in the crontab export and multi-job stack
- [HOME_TIMEZONE] — Anchor Reference Timezone (default: "UTC"). Default evaluation timezone (e.g. UTC, America/New_York, Europe/London, Asia/Tokyo)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cron-expression-schedule-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cron-expression-schedule-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cron-expression-schedule-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
