---
name: "Interactive Gantt Resource Planner"
colors:
  crisp_studio_white: "#FFFFFF"
  mist_chrome: "#F5F7FA"
  slate_ink: "#0F172A"
  cobalt_schedule: "#2563EB"
  critical_vermilion: "#DC2626"
  milestone_emerald: "#059669"
typography:
  program_titles_workstream_groups_inspector_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  w01_w20_ruler_ticks_d01_durations_slack_days_hours_utilization: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Precision operational workspace at 1440x900: 52px top command bar, 40px secondary toolbar (View switcher, Zoom Day/Week/Sprint, Critical Path toggle, Baseline toggle, Auto-Cascade toggle, + Add Task, 4 compact schedule KPIs), split main canvas (left 310px collapsible WBS Task Tree + right scrollable Interactive Gantt Timeline with SVG arrows), docked collapsible 175px bottom Team Capacity & Over-Allocation Heatmap synchronized horizontally with the timeline. On mobile (390x844), clean view tabs switching between Compact Task Cards, Touch-Scrollable Gantt Strip, Team Workload Heatbars, and Milestones."
radius: "Clean engineering UI: 4px task bars & capacity cells, 6px toolbar controls, 10px slide-over inspector drawer."
---

# Interactive Gantt Resource Planner — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Crisp Studio White** `#FFFFFF` — Main Gantt grid canvas and workstream table
- **Mist Chrome** `#F5F7FA` — Top bar, sticky headers, and inspector rail
- **Slate Ink** `#0F172A` — Task names, KPI totals, and high-contrast headings
- **Cobalt Schedule** `#2563EB` — Standard active task bars, selected highlights, and primary CTA
- **Critical Vermilion** `#DC2626` — Critical Path bars/arrows and >100% workload over-allocation cells
- **Milestone Emerald** `#059669` — Completed progress fills, milestone diamonds, and healthy utilization

## Typography
- **Program titles, workstream groups & inspector UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **W01–W20 ruler ticks, D01 durations, slack days, hours & % utilization** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Precision operational workspace at 1440x900: 52px top command bar, 40px secondary toolbar (View switcher, Zoom Day/Week/Sprint, Critical Path toggle, Baseline toggle, Auto-Cascade toggle, + Add Task, 4 compact schedule KPIs), split main canvas (left 310px collapsible WBS Task Tree + right scrollable Interactive Gantt Timeline with SVG arrows), docked collapsible 175px bottom Team Capacity & Over-Allocation Heatmap synchronized horizontally with the timeline. On mobile (390x844), clean view tabs switching between Compact Task Cards, Touch-Scrollable Gantt Strip, Team Workload Heatbars, and Milestones.
- Radius: Clean engineering UI: 4px task bars & capacity cells, 6px toolbar controls, 10px slide-over inspector drawer.

## Motion
- Smooth 60fps direct pointer drag/resize on task bars with live SVG dependency arrow rerouting.
- Instant visual propagation across dependent downstream tasks and Team Capacity cells upon drop.
- Crisp slide-over Task Inspector drawer for editing predecessors, effort, and notes.

## Imagery
100% vector SVG dependency arrows, milestone diamonds, baseline ghost bars, progress fills, and color-coded utilization heatmap cells.

## Tone
Crisp product-engineering clarity, Linear-level tactile restraint, high-legibility operational calm.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-gantt-resource-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
