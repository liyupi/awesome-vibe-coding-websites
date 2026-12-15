# Interactive Gantt Resource Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A calm, tactile light-mode Interactive Gantt & Critical-Path Resource Planner for [BRAND] managing '[PROGRAM_NAME]' ('[TEAM_LABEL]', '[HORIZON]'). Crafted in warm slate-white, crisp hairline borders, cobalt active bars, vermilion critical-path highlights, and emerald completed progress fills, it combines a collapsible WBS task tree on the left with a direct-manipulation SVG/HTML Gantt canvas on the right using relative schedule coordinates (Week W01–W20 / Sprint S01–S10 / Day D01–D100 — zero calendar dates!). Managers drag bars to reschedule, drag left/right edges to adjust duration, toggle Critical Path highlight (computed dynamically via forward/backward CPM topological pass!), toggle Baseline Variance ghosts, click any bar to edit progress %, assignee, effort hrs/day, status, and predecessor dependencies in a slide-over inspector, monitor the synchronized Team Capacity & Over-Allocation Heatmap below (highlighting >100% loaded team members in amber/crimson), switch across 4 views (Gantt + Capacity Split, Full Workload Matrix, Filterable Task Table, Milestone Tracker), switch 3 complete pre-loaded programs, undo/redo edits, and export crisp offline SVG/PNG schedules, CSV task sheets, or landscape `@media print` executive PDFs.

- Audience: Engineering managers, technical program managers, agency producers, startup founders, and hardware/software release leads.
- Goal: Deliver a genuinely interactive, rock-solid CPM Gantt + team capacity workbench that looks cleanly engineered on frame 1 and actually solves schedule conflicts live.
- Tone: Crisp product-engineering clarity, Linear-level tactile restraint, high-legibility operational calm.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Implement a real Critical Path Method (CPM) graph scheduler (src/engine/cpm.ts) computing Early Start/Finish, Late Start/Finish, Total Float/Slack, Critical Path task IDs, cycle detection on dependency edits, automatic finish-to-start cascade when dragging predecessors, and weekly per-person utilization % (capacity = 40h/week).
  - Author 3 complete, realistic 16–20 task multi-workstream programs in src/content.ts using relative schedule labels ONLY (Day D01–D100, Week W01–W20, Sprint S01–S10 — zero calendar dates): (1) Platform v2.0 Launch, (2) Mobile App Rewrite, (3) Hardware EVT-to-MP Program.
  - Support direct pointer drag-to-move and edge drag-to-resize on Gantt task bars with snapping to whole days, live SVG orthogonal/Bézier dependency connectors, toggleable Critical Path glow/stroke, Baseline ghost bar comparison, Add Task / Add Milestone / Auto-Level Conflicts actions, and 40-step Undo/Redo + localStorage persistence.
  - Implement true offline exports: clean standalone Gantt `.svg` download, Canvas-rendered high-DPI `.png`, `.csv` task & resource schedule, JSON project save/load, and landscape `@media print` Executive Schedule stylesheet.
  - Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Planner tool name (default: "CadencePlan"). Invented project scheduling tool name
- [PROGRAM_NAME] — Default project roadmap name (default: "Platform v2.0 Launch"). Initial loaded multi-workstream program
- [TEAM_LABEL] — Default engineering group (default: "Core Product & Infra"). Team label in header subtitle
- [HORIZON] — Relative schedule horizon (default: "16 Weeks · 8 Sprints"). Non-date duration span label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-gantt-resource-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-gantt-resource-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-gantt-resource-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
