---
name: "Interactive Roadmap Gantt Milestone Bar"
rounded: "full"
colors:
  calm_studio_canvas: "#FBFBF9"
  porcelain_surface: "#FFFFFF"
  warm_stone_well: "#F3F2EE"
  quiet_graphite: "#1C1F22"
  slate_muted: "#636A71"
  hairline_stone: "#E4E3DD"
  sage_on_track: "#3D7A5F"
  calm_indigo: "#455EB5"
  warm_amber: "#C47F17"
  slate_planned: "#6E7885"
typography:
  widget_heading_milestone_labels: { family: "DM Sans", weights: [400, 500, 600, 700] }
  timeline_ticks_spans_percentages: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Uniform studio canvas padding 24px on desktop and 16px on mobile; centered Gantt card max-width 800px with 20px–24px internal card padding, 48px desktop lane row height, and crisp 12-column timeline grid so the full 5-milestone widget sits comfortably inside a 1440x900 desktop viewport."
radius: "18px outer card shell, 10px zoom segmented control and milestone bars, 9999px status filter pills and progress scrub knobs, and 16px copyable TSX drawer."
---

# Interactive Roadmap Gantt Milestone Bar — Design System

## Overview
A museum-grade standalone interactive product roadmap Gantt milestone bar component for [BRAND], centered on a zero-chrome uniform calm-workspace studio backdrop (#FBFBF9). Features horizontally draggable milestone bars with snap-to-grid detents, left/right duration resize grips, live draggable progress-fill scrub handles, an evergreen Quarter vs Month zoom toggle (zero calendar years or dates), and instant status pill filters. Includes a discreet bottom-right corner chrome pill tagged with data-vf-stage-chrome housing Web Audio tick toggle, reset layout control, surface theme toggle, and a copyable React/Tailwind TSX drawer.

- Audience: Product engineers, SaaS builders, and design systems teams needing an interactive, direct-manipulation roadmap timeline widget.
- Tone: Calm, structured, editorial, and tactile — serene paper-and-graphite clarity paired with crisp physical grid detents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Calm Studio Canvas** `#FBFBF9` — Uniform zero-chrome studio backdrop surrounding the centered roadmap card
- **Porcelain Surface** `#FFFFFF` — Primary standalone Gantt widget shell and hover inspector card
- **Warm Stone Well** `#F3F2EE` — Zoom segmented tray, timeline scale strip, and subtle lane hover tint
- **Quiet Graphite** `#1C1F22` — Card title, milestone names, active zoom label, and primary text
- **Slate Muted** `#636A71` — Owner team tags, axis unit ticks, span counters, and secondary helper hints
- **Hairline Stone** `#E4E3DD` — 1px outer card border, vertical gridlines, and subtle lane dividers
- **Sage On-Track** `#3D7A5F` — On Track milestone progress fill, status dot, and completion progress bar
- **Calm Indigo** `#455EB5` — In Progress milestone progress fill, active selected lane highlight, and scrub handle ring
- **Warm Amber** `#C47F17` — At Risk milestone progress fill and vertical active-cycle playhead line
- **Slate Planned** `#6E7885` — Planned upcoming milestone bar fill and neutral badge tint

## Typography
- **Widget Heading & Milestone Labels** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Timeline Ticks, Spans & Percentages** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Uniform studio canvas padding 24px on desktop and 16px on mobile; centered Gantt card max-width 800px with 20px–24px internal card padding, 48px desktop lane row height, and crisp 12-column timeline grid so the full 5-milestone widget sits comfortably inside a 1440x900 desktop viewport.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-drawn interactive timeline geometry with subtle hairline grid guides, crisp status progress fills, tactile grip dots, and Lucide icons. Zero raster images or external assets.

## Shapes
- Border radius: 18px outer card shell, 10px zoom segmented control and milestone bars, 9999px status filter pills and progress scrub knobs, and 16px copyable TSX drawer. (token: `full`)

## Components
- Pure Calm Studio Stage (min-h-screen w-full flex items-center justify-center bg-[#FBFBF9] px-4 py-8 sm:px-8 transition-colors duration-300 (switches smoothly to #141618 when dark workspace mode is toggled from corner chrome).)
- Roadmap Header, Zoom Switcher & Status Pill Filters (Clean responsive flex layout with hairline bottom divider (`#E4E3DD`); filter pills wrap neatly on 390px mobile with zero horizontal overflow.)
- Interactive Gantt Grid with Draggable Bars & Progress Handles (On sm+ (>=640px): 2-column structured grid (`grid-cols-[210px_minmax(0,1fr)]`) pairing sticky milestone title + owner label on the left with the 12-unit interactive timeline canvas on the right. On <640px mobile: crisp vertical stack of individual milestone lane cards where each card places the title, status dot, and span readout (`M3–M8 · 62%`) on top, followed by a full-width touch-friendly interactive timeline bar with draggable scrub handle and compact `- / +` step nudges so mobile users experience zero horizontal scrolling or clipping.)
- Live Telemetry & Active Milestone Footer Strip (Card footer (`px-5 py-3 bg-[#F7F6F2] border-t border-[#E4E3DD] rounded-b-[18px] flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between`).)
- Minimal Corner Stage Chrome & Copyable TSX Drawer (Compact floating pill (`rounded-full px-2 py-1.5 bg-white/92 backdrop-blur-md border border-[#E4E3DD] shadow-md flex items-center gap-1`); clean scrollable code drawer max-w-[640px] with one-click copy feedback.)

## Do's and Don'ts
- Don't: Never add a top navigation bar, hero heading outside the card, sidebar, marketing paragraph, or page footer around the roadmap widget — keep the #FBFBF9 studio backdrop pure and uniform.
- Don't: Never omit the `data-vf-stage-chrome` attribute on the outermost fixed wrapper of the bottom-right floating corner controls pill.
- Don't: Never display calendar years (such as 2024, 2025, 2026) or specific calendar dates anywhere in the timeline axis, milestone metadata, tooltips, or code — always use evergreen Quarter/Month/Week/Cycle labels.
- Don't: Never mention real project management, issue tracker, or SaaS brand names anywhere in copy or code.
- Don't: Never load external fonts, CDNs, analytics, or external media files.
- Don't: Never allow horizontal overflow or clipped milestone labels at 390x844 mobile viewport.
- Don't: Never ship source maps in dist/ (keep build.sourcemap: false) or include any backend API requests.

## Motion
- Zoom scale switch (Quarter vs Month) smoothly glides a shared layoutId pill and animates milestone bar widths and left offsets via Framer Motion spring (stiffness: 380, damping: 34) while keeping live drag transforms instant (0ms lag) during pointer capture.
- Filtering milestones by status animates lane presence cleanly with layout transitions (220ms ease-out).
- Grabbing a milestone bar elevates it with a crisp focus shadow and subtle ring; scrubbing the vertical progress-fill handle scales the thumb slightly and shows a floating live percentage readout pill above the thumb.
- All animations respect prefers-reduced-motion.

## Imagery
Pure code-drawn interactive timeline geometry with subtle hairline grid guides, crisp status progress fills, tactile grip dots, and Lucide icons. Zero raster images or external assets.

## Tone
Calm, structured, editorial, and tactile — serene paper-and-graphite clarity paired with crisp physical grid detents.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-roadmap-gantt-milestone-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
