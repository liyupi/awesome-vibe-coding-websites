---
name: "Kanban Sprint Velocity Studio"
rounded: "full"
colors:
  obsidian_void: "#06080E"
  frosted_slate_glass: "#0D111C"
  elevated_card_glass: "#131929"
  luminous_hairline: "#212B42"
  polar_white: "#F1F5F9"
  steel_muted: "#94A3B8"
  electric_cyan: "#22D3EE"
  luminous_violet: "#8B5CF6"
  signal_emerald: "#10B981"
  amber_guardrail: "#F59E0B"
  crimson_alert: "#F43F5E"
typography:
  display_headings_kpi_figures_and_modal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  board_ui_card_titles_filters_and_inspector_prose: { family: "Inter", weights: [400, 500, 600, 700] }
  ticket_ids_story_points_wip_counters_keyboard_hints_and_chart_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px technical grid: 52px top command bar, 40px filter & view utility strip, 184px compact live analytics telemetry strip (collapsible to 0px when maximized), 4 equal-width Kanban columns with 12px column gutters and 10px card spacing, and a 30px locked bottom status & shortcut strip—fitting the full cockpit cleanly inside 1440x900 with zero outer page scroll."
radius: "Precision obsidian glass geometry: 12px on column containers and analytics cards, 9px on issue cards, 7px on buttons and filter chips, 14px on the Cmd+K command palette modal, and 999px on priority/WIP/assignee pills."
---

# Kanban Sprint Velocity Studio — Design System

## Overview
[BRAND] is an ultra-fast, zero-backend, keyboard-first engineering sprint Kanban board and live velocity analytics studio built for [TEAM_NAME] running [CYCLE_LABEL]. Opening immediately into a viewport-locked obsidian frosted-glass cockpit pre-loaded with 14 realistic fictional engineering issues prefixed with [ISSUE_PREFIX], it pairs four smooth drag-and-drop columns (Backlog, In Progress, Review, Shipped), editable per-column WIP limit guardrails, an instant Cmd+K quick-create and status command palette, assignee and priority filter chips, a slide-over issue inspector, live interactive SVG Sprint Burndown and Cycle-Time scatter charts that recalculate immediately as cards move, CSV/JSON/Markdown sprint summary exports, and full localStorage persistence.

- Audience: Engineering leads, staff developers, technical founders, and high-velocity software squads who want a tactile keyboard-driven Kanban workspace paired with immediate burndown and cycle-time feedback.
- Tone: Focused, razor-sharp, engineered, and quiet—combining obsidian dark-glass restraint with luminous electric cyan and violet telemetry accents and zero marketing clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#06080E` — Primary full-viewport backdrop layered with faint cyan and violet radial ambient mesh glows
- **Frosted Slate Glass** `#0D111C` — Translucent backdrop-blurred command bar, Kanban column wells, and analytics chart cards (rendered at 74% opacity with backdrop-filter: blur(16px))
- **Elevated Card Glass** `#131929` — Draggable issue cards, command palette surface, and slide-over issue inspector drawer
- **Luminous Hairline** `#212B42` — Crisp 1px glass panel borders, column dividers, and SVG chart gridlines
- **Polar White** `#F1F5F9` — Primary headings, card titles, KPI numbers, and high-contrast command input text
- **Steel Muted** `#94A3B8` — Ticket IDs, cycle durations, chart axes, secondary labels, and shortcut badges
- **Electric Cyan** `#22D3EE` — Primary hero accent ([ACCENT_COLOR]): live actual burndown curve, active selection ring, P50 reference line, and active cycle indicator
- **Luminous Violet** `#8B5CF6` — Second strong hero accent: primary + New Issue CTA, P85 scatter percentile threshold, Review column glyph, and command palette highlight
- **Signal Emerald** `#10B981` — Shipped column accent, healthy WIP badge, and completed sprint points meter
- **Amber Guardrail** `#F59E0B` — At-limit WIP badge (e.g., 3/3) and P1 High priority indicator
- **Crimson Alert** `#F43F5E` — Exceeded WIP guardrail border/banner (e.g., 4/3 OVER) and P0 Urgent priority badge

## Typography
- **Display headings, KPI figures, and modal titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Board UI, card titles, filters, and inspector prose** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Ticket IDs, story points, WIP counters, keyboard hints, and chart axes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px technical grid: 52px top command bar, 40px filter & view utility strip, 184px compact live analytics telemetry strip (collapsible to 0px when maximized), 4 equal-width Kanban columns with 12px column gutters and 10px card spacing, and a 30px locked bottom status & shortcut strip—fitting the full cockpit cleanly inside 1440x900 with zero outer page scroll.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero photographs or external image files. Visual depth is forged through translucent frosted obsidian-glass panels over subtle radial cyan/violet ambient corner glows, a custom inline SVG geometric brand emblem, two rich live-updating SVG data visualizations (Sprint Burndown curve with soft area gradient and Cycle-Time scatter plot with P50/P85 bands), crisp Lucide icons, and color-coded circular geometric engineer badges.

## Shapes
- Border radius: Precision obsidian glass geometry: 12px on column containers and analytics cards, 9px on issue cards, 7px on buttons and filter chips, 14px on the Cmd+K command palette modal, and 999px on priority/WIP/assignee pills. (token: `full`)

## Components
- Top Glass Command Bar & Filter Rail (Fixed 52px top bar + 40px filter strip on desktop (1440px) with single-line non-wrapping flex spacing. On mobile (390px), the 52px top bar keeps the brand emblem, cycle dropdown, compact search icon (`⌘K`), and `+` create button, while filters and exports live cleanly in dedicated bottom-tab views with zero horizontal overflow.)
- Live Sprint Velocity & Cycle-Time Analytics Strip (184px fixed height row on 1440x900 desktop (3-5-4 grid with 12px gaps) so both live SVG charts AND the entire 4-column Kanban board with 2–3 visible cards per column sit harmoniously above the fold inside the locked 900px viewport! On mobile (< 1024px), the analytics strip moves cleanly into the 'Charts' tab where the KPI grid, Burndown SVG, and Scatter SVG stack vertically at full 358px width with crisp legible labels.)
- Four-Column Drag-and-Drop Kanban Board & WIP Guardrails (4-column CSS grid (`grid-template-columns: repeat(4, minmax(0, 1fr))`) with `min-height: 0; flex: 1` on 1440px desktop so each column scrolls internally inside the locked 100dvh viewport. On tablet (768–1023px), 2-column grid with clean scrolling. On mobile (390x844), a crisp 4-tab stage switcher bar (`Backlog`, `In Progress`, `Review`, `Shipped` with count and WIP dot) renders one full-width column at a time with zero horizontal overflow, plus quick stage-move buttons right on every card.)
- Cmd+K Command Palette, Quick-Create Modal & Issue Inspector Drawer (Fixed full-viewport translucent dark scrim (`rgba(4, 6, 12, 0.65)` with `backdrop-filter: blur(6px)`) keeping modals/drawers cleanly bounded inside the 100dvh shell on both desktop and mobile (full-width bottom/side sheet on 390px mobile).)
- Pre-Loaded Fictional Cycles, Zero-Date Telemetry Model & Locked Shortcut Footer (Locked 30px bottom row on 1440x900 desktop; on mobile (< 1024px) paired cleanly above a sticky 54px bottom 4-tab navigation bar (`Board`, `Charts`, `Filters`, `Export`, >= 44px touch targets) so nothing overflows or clips.)

## Do's and Don'ts
- Don't: No backend, API calls, login walls, cloud sync modals, or external network requests—every board mutation, filter, chart recalculation, and export runs 100% locally in the browser with localStorage persistence.
- Don't: ZERO hardcoded calendar years or calendar dates anywhere in UI labels, chart axes, ticket metadata, export headers, or footer (never write 2020–2029, 2025, 2026, 2027, month names like Jan/Feb/Dec, or YYYY-MM-DD dates; always use relative cycle indices like 'Cycle 14', 'Day 1'–'Day 10', and durations like '1.6d' or '6h').
- Don't: NEVER mention or imitate any real project management, issue tracking, or agile software tool brand names, logos, or trademarked UI copy anywhere in the site, sample issues, or code.
- Don't: Never load external CDN fonts, scripts, or stock images—bundle all @fontsource/* typefaces and lucide-react icons locally.
- Don't: Never output source maps in production (build.sourcemap: false) and always configure Vite with base: './' for subpath compatibility.
- Don't: Never let document.documentElement.scrollHeight exceed the viewport height on 1440x900 desktop or leak empty dark void below the app shell—lock the app shell cleanly to 100dvh with internal min-height: 0 scrolling containers.
- Don't: Never show a marketing landing page above the board—open directly into the pre-populated, live-updating Kanban and velocity analytics cockpit on first paint.
- Don't: Never leave dead controls: drag-and-drop AND quick-move arrows, keyboard shortcuts (Cmd+K, C, J/K, H/L, Enter, ?), editable WIP guardrails with real overflow alerts, live recalculating Burndown & Cycle-Time scatter charts, assignee & priority filters, issue inspector edits/deletes, cycle switcher, reset, and real CSV/JSON/Markdown downloads must all work cleanly.
- Don't: Never use clip-path or opacity:0 scroll locks that hide content at load; render cleanly at 1440x900 desktop and 390x844 mobile with zero horizontal overflow and zero console errors.
- Don't: Respect prefers-reduced-motion across all CSS and SVG transitions.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer attribution.

## Motion
- 150ms cubic-bezier(0.2, 0.8, 0.2, 1) tactile hover lift and 1px cyan luminance glow on Kanban cards and filter pills
- Smooth SVG path and scatter-dot transition (280ms ease-out) whenever a card changes column or points so burndown curves and cycle-time percentiles visibly respond in real time
- Subtle scale-and-fade entrance (140ms) for the Cmd+K command palette modal and 200ms slide-in for the right Issue Inspector drawer
- All transitions respect prefers-reduced-motion: reduce and degrade cleanly to instant states

## Imagery
Zero photographs or external image files. Visual depth is forged through translucent frosted obsidian-glass panels over subtle radial cyan/violet ambient corner glows, a custom inline SVG geometric brand emblem, two rich live-updating SVG data visualizations (Sprint Burndown curve with soft area gradient and Cycle-Time scatter plot with P50/P85 bands), crisp Lucide icons, and color-coded circular geometric engineer badges.

## Tone
Focused, razor-sharp, engineered, and quiet—combining obsidian dark-glass restraint with luminous electric cyan and violet telemetry accents and zero marketing clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/kanban-sprint-velocity-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
