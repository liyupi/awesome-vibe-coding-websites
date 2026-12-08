---
name: "Distributed Job Queue Cron Scheduler UI"
colors:
  control_obsidian: "#0B0E14"
  console_panel: "#141923"
  panel_border: "#242C3D"
  worker_cobalt: "#3B82F6"
  success_emerald: "#10B981"
  backoff_amber: "#F59E0B"
  dead_letter_coral: "#F43F5E"
  console_chalk: "#F1F5F9"
typography:
  console_title_view_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  queue_descriptions_tab_labels: { family: "Inter", weights: [400, 500, 600] }
  5_field_cron_expressions_job_ids_latencies_json_payloads: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Spacious 3-zone infrastructure console on 1440x900 desktop: 232px Left Queue Sidebar + sticky Top Cluster Telemetry Bar + main interactive Tabbed Workbench (Queues & Dead-Letter Desk | Visual Cron Schedule Builder | Worker Concurrency); clean stacked navigation on 390x844 mobile."
radius: "Crisp technical 8px cards, 4px monospace cron-field inputs, and clean status pills."
---

# Distributed Job Queue Cron Scheduler UI — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Control Obsidian** `#0B0E14` — Primary full-bleed infrastructure console canvas
- **Console Panel** `#141923` — Queue cards, job rows, Cron Builder bench, and JSON inspector
- **Panel Border** `#242C3D` — Crisp 1px layout rules and table dividers
- **Worker Cobalt** `#3B82F6` — Active running jobs, primary Trigger/Save buttons, and selected cron field
- **Success Emerald** `#10B981` — Completed jobs, healthy throughput sparkline, and valid cron syntax badge
- **Backoff Amber** `#F59E0B` — Delayed / retrying jobs and paused queue badges
- **Dead-Letter Coral** `#F43F5E` — Failed Dead-Letter jobs, error stack traces, and invalid cron warning
- **Console Chalk** `#F1F5F9` — High-contrast job IDs and cron tokens

## Typography
- **Console title & view headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Queue descriptions & tab labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **5-field cron expressions, job IDs, latencies & JSON payloads** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Spacious 3-zone infrastructure console on 1440x900 desktop: 232px Left Queue Sidebar + sticky Top Cluster Telemetry Bar + main interactive Tabbed Workbench (Queues & Dead-Letter Desk | Visual Cron Schedule Builder | Worker Concurrency); clean stacked navigation on 390x844 mobile.
- Radius: Crisp technical 8px cards, 4px monospace cron-field inputs, and clean status pills.

## Motion
- Instant job state transition animation when clicking 'Retry Job' or 'Trigger Run Now' (moving cleanly from Dead-Letter -> Active -> Completed with toast feedback)
- Real-time Cron translation and next-8-run schedule recalculation on every keystroke

## Imagery
Pure DevOps telemetry UI featuring a live SVG Jobs/Min Throughput Sparkline, visual worker-slot concurrency bars, and syntax-colored JSON payload / stack-trace panels.

## Tone
Infrastructure reliability — crisp obsidian surfaces, high-contrast status pills, exact monospace telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/distributed-job-queue-cron-scheduler-ui · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
