# Cron Schedule & DST Collision Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss cron expression, timezone DST hazard & multi-job fleet overlap debugger ([BRAND], preloaded '[DEFAULT_CRON]', '[DEFAULT_TZ]', '[FLEET_BADGE]'). Parses 5-field POSIX cron syntax live into human English, detects DST spring-forward skipped runs and fall-back double-billing runs, visualizes 24h job-fleet concurrency overlaps on an interactive SVG Gantt chart, and exports K8s CronJob / GitHub Actions / systemd configs.

- Audience: Backend engineers, SREs, DevOps leads, and data-pipeline maintainers operating scheduled production workloads.
- Goal: Catch silent DST skipped/duplicate cron incidents and `:00` batch stampedes before deploying to production with instant visual clarity and copy-ready infrastructure YAML.
- Tone: Daylight Swiss reliability clarity — crisp alabaster canvas, surgical emerald/amber/crimson risk markers, tabular monospace schedules, and zero dark-neon bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a genuine deterministic 5-field POSIX Cron parser & matcher (`src/lib/cronParser.ts`) supporting `*`, `*/n`, comma lists `1,15`, ranges `1-5`, stepped ranges `0-30/5`, syntax validation errors, human-readable English translation, next-10 relative firing offsets (`In 2h 14m · Mon 02:30`), real DST hazard analysis (checking if minute/hour hits `01:00–02:59` in DST-observing zones vs safe `UTC`), and 24-hour multi-job concurrency collision detection.
  - Never display hardcoded calendar years (`2024`, `2025`, `2026`, `2027`) in run previews — format cleanly as weekday + relative offset (`Mon · 02:30 EST · +14h`, `DST Spring Transition Sun · 02:30 SKIPPED`), and persist edited job fleets in localStorage.

## Variables
- [BRAND] — Cron debugger console name (default: "TickGuard"). Invented Swiss DevOps reliability tool
- [BRAND_SLUG] — Lowercase domain handle (default: "tickguard"). Used in exported Kubernetes YAML metadata
- [DEFAULT_CRON] — Initial editable 5-field cron expression (default: "15 2 * * *"). Triggers live DST Spring-Forward warning when NY/London selected
- [DEFAULT_TZ] — Initial selected timezone label (default: "America/New_York (DST Observed)"). Demonstrates DST hazard detection immediately
- [FLEET_BADGE] — Fleet status summary pill (default: "5 Active Fleet Jobs · Live Overlap Check"). Top bar badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cron-schedule-dst-collision-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cron-schedule-dst-collision-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cron-schedule-dst-collision-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
