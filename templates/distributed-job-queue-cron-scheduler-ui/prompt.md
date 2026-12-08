# Distributed Job Queue Cron Scheduler UI

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark-mode distributed worker queue and cron schedule orchestration console named [BRAND] managing `[CLUSTER_ID]` ([WORKER_COUNT], anchored on `[PRIMARY_QUEUE]` and starter cron `[DEFAULT_CRON]`). Gives backend engineers a live visual 5-field Cron Expression Builder + real upcoming run calculator alongside an interactive Multi-Queue & Dead-Letter Retry Workbench persisted in localStorage.

- Audience: Backend engineers, SREs, and platform teams operating background workers, webhooks, ETL pipelines, and recurring cron schedules.
- Goal: Make inspecting dead-letter failures, retrying stalled jobs, and verifying tricky 5-field cron expressions effortless in one crisp control plane.
- Tone: Infrastructure reliability — crisp obsidian surfaces, high-contrast status pills, exact monospace telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Write a clean pure-TypeScript 5-field Cron Expression validator, plain-English humanizer, and next-8-upcoming-runs scheduler in src/cronParser.ts (formatting upcoming slots cleanly with weekday + HH:MM UTC and relative delta like 'In 12m' — zero hardcoded calendar years!)
  - Pre-populate 4 realistic worker queues, 12 multi-state jobs (Active, Delayed, Completed, Failed Dead-Letter with JSON payloads & stack traces), and 5 scheduled cron jobs in src/content.ts keyed off [BRAND], [CLUSTER_ID], [PRIMARY_QUEUE], [DEFAULT_CRON], and [WORKER_COUNT], saving all retries, triggers, pauses, and new cron schedules to localStorage

## Variables
- [BRAND] — Orchestrator product name (default: "QueuePulse"). Invented job-queue SaaS brand
- [CLUSTER_ID] — Worker cluster identifier (default: "us-east-workers-01"). Displayed in header badge
- [PRIMARY_QUEUE] — Featured primary queue slug (default: "billing-webhooks"). First queue in sidebar
- [DEFAULT_CRON] — Starter 5-field cron string (default: "0 */2 * * 1-5"). Initial expression in Cron Builder
- [WORKER_COUNT] — Worker pool summary label (default: "18 / 24 Concurrency Slots"). Displayed in top status pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/distributed-job-queue-cron-scheduler-ui in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/distributed-job-queue-cron-scheduler-ui?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/distributed-job-queue-cron-scheduler-ui · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
