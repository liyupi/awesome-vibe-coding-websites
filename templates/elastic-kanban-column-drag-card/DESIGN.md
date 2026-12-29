---
name: "Elastic Kanban Column Drag Card"
rounded: "full"
colors:
  crisp_porcelain_canvas: "#F6F7F9"
  pure_ceramic_shell: "#FFFFFF"
  soft_mist_lane: "#F1F3F6"
  porcelain_hairline: "#E3E7EE"
  graphite_ink: "#111827"
  slate_secondary: "#5B6475"
  cobalt_progress_accent: "#2563EB"
  emerald_shipped_accent: "#059669"
  signal_coral_urgent: "#E11D48"
  amber_high_priority: "#D97706"
typography:
  board_heading_column_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  task_card_titles_priority_pills_quick_task_input_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  sprint_badge_issue_keys_vlt_101_live_column_counters_effort_tags_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE sleek 3-column mini sprint Kanban card over generous #F6F7F9 porcelain breathing room. Desktop card width clamp(700px, 62vw, 860px) with 20px outer padding, 14px column grid gap, 12px recessed lane padding, 10px card stack gap, and compact yet airy card padding (12px 14px) with >=36px hit targets on arrow triggers and >=44px on primary actions. Mobile 390x844 spans calc(100vw - 24px) with the 3 lanes stacking cleanly in a single vertical column and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "22px ceramic outer Kanban shell with 1px porcelain hairline and quiet studio elevation shadow; 14px recessed lane wells; 12px draggable task cards; 9999px live counter pills, priority dot chips, and bottom-right corner chrome capsule."
---

# Elastic Kanban Column Drag Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp porcelain solid canvas (#F6F7F9) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tactile, sleek 3-column mini sprint Kanban widget ('To Do', 'In Progress', 'Shipped') pre-populated with 5 crisp fictional task cards supporting real pointer drag-and-drop across all three columns (with physical spring lift, velocity-driven micro-tilt, and magnetic drop-slot indicator) AND accessible click-to-advance/retreat arrows on every card, live tabular column counter pills, color-coded priority dot chips ('Urgent', 'High', 'Normal'), an inline '+ [QUICK_ADD_LABEL]' composer directly inside the To Do lane, and subtle gesture-gated Web Audio mechanical pickup/drop click acoustics. Mute toggle, Controls popover (Spring Tilt intensity, Compact/Comfortable density, Reset Board), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, SaaS product teams, and frontend developers building tactile Kanban boards and spring drag-and-drop cards in React and Tailwind CSS.
- Tone: Crisp porcelain precision, refined bento geometry, tactile industrial minimalism, and snappy physical responsiveness.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Crisp Porcelain Canvas** `#F6F7F9` — Default uniform 100dvh pure solid studio stage canvas
- **Pure Ceramic Shell** `#FFFFFF` — Outer Kanban widget container, draggable task cards, and corner chrome capsule
- **Soft Mist Lane** `#F1F3F6` — Recessed 3-column lane wells and inactive counter badge surface
- **Porcelain Hairline** `#E3E7EE` — 1px outer card border, lane separators, and task card borders
- **Graphite Ink** `#111827` — Board title, task headlines, active counts, and primary composer CTA (>15:1 contrast)
- **Slate Secondary** `#5B6475` — Issue keys, metadata tags, lane labels, and secondary icon buttons (>5.5:1 contrast)
- **Cobalt Progress Accent** `#2563EB` — In Progress lane status dot, active magnetic drop-zone highlight, and focus rings
- **Emerald Shipped Accent** `#059669` — Shipped lane status dot, completion pill tint, and shipped advance confirmation
- **Signal Coral Urgent** `#E11D48` — Urgent priority dot chip and subtle blush pill tint (#FFF1F2)
- **Amber High Priority** `#D97706` — High priority dot chip and warm amber pill tint (#FFFBEB)

## Typography
- **Board heading & column titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Task card titles, priority pills, Quick Task input & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Sprint badge, issue keys (VLT-101), live column counters, effort tags & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE sleek 3-column mini sprint Kanban card over generous #F6F7F9 porcelain breathing room. Desktop card width clamp(700px, 62vw, 860px) with 20px outer padding, 14px column grid gap, 12px recessed lane padding, 10px card stack gap, and compact yet airy card padding (12px 14px) with >=36px hit targets on arrow triggers and >=44px on primary actions. Mobile 390x844 spans calc(100vw - 24px) with the 3 lanes stacking cleanly in a single vertical column and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code tactile UI component built with React, Tailwind CSS, semantic priority dot indicators, and Lucide vector icons — zero external images or CDN requests.

## Shapes
- Border radius: 22px ceramic outer Kanban shell with 1px porcelain hairline and quiet studio elevation shadow; 14px recessed lane wells; 12px draggable task cards; 9999px live counter pills, priority dot chips, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Crisp Porcelain Studio Stage (min-h-[100dvh] w-full bg-[#F6F7F9] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Mini Sprint Header Strip & Completion Progress Pill (pb-4 mb-4 border-b border-[#E3E7EE] flex items-center justify-between gap-3 flex-wrap.)
- Three-Column Elastic Kanban Lanes (To Do, In Progress, Shipped) (grid grid-cols-1 md:grid-cols-3 gap-3.5 items-start.)
- Inline Quick Task Composer (mt-2.5 w-full.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered Elastic Kanban Column Drag Card.
- Don't: Do NOT paint viewport-wide dot grids, radial gradients, or vignette borders touching the edges of the #F6F7F9 crisp porcelain canvas; keep the outer viewport strictly uniform solid #F6F7F9.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar dates or years (e.g. 2024, 2025, 2026) on sprint badges, task cards, or metadata.
- Don't: Do NOT use real project-management brand names (no Linear, Jira, Trello, Asana, Notion) or copied drag-and-drop library source.
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize mechanical pickup/drop clicks purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT break click-to-advance arrows with drag handlers (always enforce a pointer movement threshold before initiating drag and stopPropagation on arrow buttons) and do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside ElasticKanbanCard.tsx or the exported Copy TSX snippet.

## Motion
- Pointer drag lift & velocity tilt: picking up a task card elevates it smoothly to scale(1.035) with layered ambient shadow and damped horizontal velocity tilt clamped to [-6deg, +6deg] updating at 60fps.
- Magnetic drop slot & lane settle: hovering a target lane illuminates a cobalt-tinted dashed slot preview and settles dropped or arrow-advanced cards with a crisp 260ms cubic-bezier(0.22, 1, 0.36, 1) spring arrival.
- Live counter pulse: column count badges pop subtly (scale 1.14 -> 1.0 over 200ms) whenever a card enters or leaves a lane.
- Quick Task inline reveal: clicking '+ Quick Task' expands the inline input composer smoothly in 180ms with autofocus and instant card insertion.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, velocity tilt is locked to 0deg and lane moves settle instantly without spring overshoot.

## Imagery
100% pure code tactile UI component built with React, Tailwind CSS, semantic priority dot indicators, and Lucide vector icons — zero external images or CDN requests.

## Tone
Crisp porcelain precision, refined bento geometry, tactile industrial minimalism, and snappy physical responsiveness.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-kanban-column-drag-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
