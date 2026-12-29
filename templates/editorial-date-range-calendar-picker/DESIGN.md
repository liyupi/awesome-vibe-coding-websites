---
name: "Editorial Warm-Paper Date Range Picker"
rounded: "full"
colors:
  warm_archival_linen: "#F7F4EE"
  porcelain_cotton_card: "#FFFDF9"
  warm_stone_hairline: "#E6DFD3"
  deep_espresso_ink: "#1F1B18"
  muted_umber_stone: "#786E62"
  burnt_terracotta_accent: "#B44C2E"
  warm_apricot_ribbon: "#F3E2D4"
  soft_sand_hover_ribbon: "#F7ECE2"
  forest_moss_secondary: "#2D5A43"
  espresso_study_dark: "#171412"
typography:
  dual_month_editorial_headings_selected_range_dates: { family: "Fraunces", weights: [400, 500, 600] }
  stay_pill_labels_preset_chips_calendar_day_cells_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  tabular_night_counters_day_grid_numerals_keycaps_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Pure full-bleed 100dvh centered flexbox stage positioning ONE refined dual-month editorial calendar card dead-center on #F7F4EE with generous archival margin. At 1440x900 desktop, the picker card spans a realistic reusable UI width of 720px (max-w-[720px] w-full) with 24px internal padding, a compact 64px animated Check-in/Check-out pill header, a 42px quick preset pill strip, two balanced 7-column 304px month grids separated by a 1px warm stone hairline (28px horizontal gutter), and a crisp 42px bottom selection summary strip. At 390x844 mobile, the card spans calc(100vw - 24px) stacking cleanly to a single active month with prev/next month controls (or stacked dual months with >=40px tap cells), wrapped compact preset pills, and strictly 0px horizontal overflow. Bottom-right corner chrome sits strictly at 16px inset (bottom-4 right-4)."
radius: "24px warm-paper outer calendar card, 9999px circular 38px selected start/end date pills and continuous rounded-capsule half-cell endcaps for the range ribbon, 16px animated Check-in/Check-out pill header well with 12px gliding active slot highlight, 9999px quick preset pills and bottom-right corner chrome pill, 18px Controls popover, 16px left radius on Code slide-over drawer."
---

# Editorial Warm-Paper Date Range Picker — Design System

## Overview
A pure-stage standalone editorial dual-month date-range picker component for [BRAND] ([BOOKING_CONTEXT]) centered on a uniform warm archival linen canvas (#F7F4EE) with zero permanent headers, sidebars, marketing copy, or footers. Opens pre-selected on a crisp 5-night range (Oct 14 -> Oct 19) with warm terracotta endpoint caps ([ACCENT_HEX]) and a continuous fluid highlight ribbon, featuring an animated [CHECKIN_LABEL] / [CHECKOUT_LABEL] pill header with live tabular night count, smooth fluid hover-range highlight ribbon extending seamlessly across weeks and adjacent months, quick range presets ('This weekend', '5 nights', '7 nights', 'Next month'), full keyboard calendar grid navigation, and minimal bottom-right floating Controls | Code pills pinned at 16px inset inside a wrapper tagged data-vf-stage-chrome revealing paper tone/week-start controls and instant TSX/Tailwind code copy.

- Audience: Frontend developers, hospitality product teams, design engineers, and SaaS builders crafting refined, accessible dual-month date-range pickers in React 19 and Tailwind CSS 4.
- Tone: Warm, editorial, archival stationery refinement — crisp serif month headers, warm linen paper texture, deep espresso ink, and burnt terracotta highlights.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Linen** `#F7F4EE` — Full-bleed 100dvh uniform studio paper backdrop canvas with calm tactile breathing room
- **Porcelain Cotton Card** `#FFFDF9` — Elevated centered dual-month picker card surface with crisp fine-paper luminescence
- **Warm Stone Hairline** `#E6DFD3` — Precision 1px card perimeter border, inner month divider, and subtle pill outlines
- **Deep Espresso Ink** `#1F1B18` — Primary Fraunces month headings, active date numerals, and high-contrast pill values (>14:1 contrast)
- **Muted Umber Stone** `#786E62` — Weekday column headings, subtle eyebrows, and unselected preset captions (>4.8:1 WCAG AA contrast)
- **Burnt Terracotta Accent** `#B44C2E` — Primary editorial accent ([ACCENT_HEX]) for selected start/end date circles, active pill focus border, and duration badge
- **Warm Apricot Ribbon** `#F3E2D4` — Continuous edge-to-edge highlight band connecting committed start and end dates across the calendar grid
- **Soft Sand Hover Ribbon** `#F7ECE2` — Fluid live hover-preview ribbon painting dynamically between start date and hovered candidate end date
- **Forest Moss Secondary** `#2D5A43` — Available-stay micro indicator dot, alternate ink accent preset, and 'Copied' code confirmation state
- **Espresso Study Dark** `#171412` — Optional dark editorial paper tone inside Controls paired with #211D1A card and warm #F4EFE7 cream ink

## Typography
- **Dual-month editorial headings & selected range dates** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **Stay pill labels, preset chips, calendar day cells & controls** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Tabular night counters, day-grid numerals, keycaps & TSX code viewer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Pure full-bleed 100dvh centered flexbox stage positioning ONE refined dual-month editorial calendar card dead-center on #F7F4EE with generous archival margin. At 1440x900 desktop, the picker card spans a realistic reusable UI width of 720px (max-w-[720px] w-full) with 24px internal padding, a compact 64px animated Check-in/Check-out pill header, a 42px quick preset pill strip, two balanced 7-column 304px month grids separated by a 1px warm stone hairline (28px horizontal gutter), and a crisp 42px bottom selection summary strip. At 390x844 mobile, the card spans calc(100vw - 24px) stacking cleanly to a single active month with prev/next month controls (or stacked dual months with >=40px tap cells), wrapped compact preset pills, and strictly 0px horizontal overflow. Bottom-right corner chrome sits strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted warm archival paper surfaces, precision hairline rules, continuous CSS range-ribbon geometry, micro botanical/monogram SVG dot mark, and crisp Lucide icons (zero photographs, bitmaps, or external assets).

## Shapes
- Border radius: 24px warm-paper outer calendar card, 9999px circular 38px selected start/end date pills and continuous rounded-capsule half-cell endcaps for the range ribbon, 16px animated Check-in/Check-out pill header well with 12px gliding active slot highlight, 9999px quick preset pills and bottom-right corner chrome pill, 18px Controls popover, 16px left radius on Code slide-over drawer. (token: `full`)

## Components
- Pure Warm-Paper Studio Stage & Animated Stay Pill Header (Full-bleed min-h-dvh w-full flex items-center justify-center p-3 sm:p-6 bg-[var(--stage-bg)] transition-colors duration-250. Centered card max-w-[720px] w-full rounded-[24px] p-5 sm:p-6 border border-[var(--card-border)] bg-[var(--card-bg)] shadow-[0_24px_60px_rgba(42,34,24,0.08),0_2px_8px_rgba(42,34,24,0.04)]. Pill header stacks cleanly below sm breakpoint with zero horizontal overflow at 390x844.)
- Quick Range Presets Strip (Horizontal flex-wrap items-center gap-2 py-3 border-y border-[var(--card-border)]/80 with tactile pill buttons (h-8 px-3.5 rounded-full text-xs font-medium) keeping clean alignment at 1440px and neat wrapping at 390px.)
- Dual-Month Editorial Calendar Grid & Fluid Hover Ribbon (Desktop: grid-cols-2 gap-7 pt-5 pb-4 with a subtle 1px vertical stone divider between the two months; each day cell uses zero horizontal gap between ribbon layers (gap-x-0 gap-y-1.5) so the continuous highlight ribbon connects seamlessly edge-to-edge across adjacent days. Mobile 390x844 displays 1 active month at full comfortable cell sizing (40px+ tap height) with prev/next arrows and 0px horizontal overflow.)
- Bottom-Right Corner Chrome Pill, Controls Popover & Code Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome. Collapsed pill: fixed bottom-4 right-4 z-30 h-[38px] inline-flex items-center rounded-full border backdrop-blur-xl. Controls popover: fixed bottom-[64px] right-4 z-40 w-[308px] max-w-[calc(100vw-32px)] rounded-[18px] p-4 border backdrop-blur-2xl. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l backdrop-blur-2xl.)

## Do's and Don'ts
- Don't: ALWAYS add the exact attribute data-vf-stage-chrome to the outer bottom-right floating corner chrome wrapper (wrapping the Controls | Code pill, popover, and drawer) pinned at 16px inset (bottom-4 right-4) so automated smart-camera thumbnails and hover videos cleanly hide it.
- Don't: NEVER render any permanent top website navbar, sidebar, hero headline/marketing paragraph, open control deck, or page footer anywhere on the #F7F4EE warm-paper studio stage.
- Don't: NEVER render 'VibeFather' or 'Template by VibeFather' credit text, badges, or links anywhere in the live UI — omit [CREDIT] on this pure studio stage component.
- Don't: NEVER render any 4-digit calendar years (such as 2024, 2025, 2026) or copyright dates anywhere in month headers, check-in/check-out pills, aria labels, presets, or footer text; use a timeless perennial editorial calendar ('October', 'November', 'Tue, Oct 14').
- Don't: NEVER leave the range unselected on initial load; open immediately pre-selected on the iconic 5-night range (Oct 14 -> Oct 19) with unbroken warm terracotta endpoints and apricot-linen connecting ribbon.
- Don't: NEVER allow visual gaps between adjacent cells inside the selected or hovered range ribbon; the ribbon must form a continuous horizontal capsule band across consecutive days.
- Don't: NEVER duplicate the paper tone/theme switcher outside the single unified switcher inside the collapsed Controls popover.
- Don't: NEVER display keyboard shortcut hints (.kbd-hint) on touch/coarse-pointer devices; hide them cleanly with @media (hover: none), (pointer: coarse).
- Don't: NEVER use real hotel, travel, or hospitality brand names, external CDN URLs, commercial fonts, backend code, or production source maps (build.sourcemap: false).
- Don't: NEVER allow horizontal overflow or clipped day cells at 1440x900 desktop or 390x844 mobile, and respect prefers-reduced-motion across all transitions.

## Motion
- Animated Check-in / Check-out pill header: clicking either slot or transitioning from start selection to end selection glides a crisp elevated paper highlight capsule smoothly between [CHECKIN_LABEL] and [CHECKOUT_LABEL] over 220ms cubic-bezier(0.22, 1, 0.36, 1) while tabular night count cross-fades cleanly.
- Fluid hover-range highlight ribbon: once a start date is clicked, moving the cursor over any candidate end date smoothly paints a seamless warm-sand preview ribbon (#F7ECE2) across every intermediate cell with a soft dashed terracotta outline on the hovered end cap and live italic preview text in the [CHECKOUT_LABEL] pill.
- Tactile date cell micro-detent: hovering an unselected day lifts a soft 36px warm stone halo (#EFE8DC), while clicking performs a subtle 0.94 -> 1.0 tactile press detent into the solid Burnt Terracotta (#B44C2E) endpoint cap.
- Crisp month transition: stepping forward or backward with prev/next arrows or 'Next month' preset applies a gentle 180ms horizontal slide-and-fade on the dual-month grid.
- Corner Controls popover and slide-over Code drawer animate cleanly over 180ms-220ms and dismiss on Escape or outside click; prefers-reduced-motion reduces slides and detents to crisp instant opacity states.

## Imagery
100% code-crafted warm archival paper surfaces, precision hairline rules, continuous CSS range-ribbon geometry, micro botanical/monogram SVG dot mark, and crisp Lucide icons (zero photographs, bitmaps, or external assets).

## Tone
Warm, editorial, archival stationery refinement — crisp serif month headers, warm linen paper texture, deep espresso ink, and burnt terracotta highlights.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-date-range-calendar-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
