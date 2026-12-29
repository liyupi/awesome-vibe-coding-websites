---
name: "New Year 90-Day Fitness Body Planner"
rounded: "full"
colors:
  iron_obsidian: "#0B0C0E"
  machined_charcoal: "#14161A"
  knurled_steel: "#1C1F25"
  signal_orange: "#FF5A1F"
  tactical_teal: "#14B8A6"
  tungsten_amber: "#EAB308"
  titanium_white: "#F3F4F6"
  alloy_muted: "#9CA3AF"
  steel_hairline: "#262A32"
typography:
  athletic_display_headings_uppercase_module_titles_and_large_kpi_figures: { family: "Barlow Condensed", weights: [600, 700, 800] }
  interface_controls_exercise_lists_nutrition_cues_and_body_copy: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  telemetry_readouts_kcal_macro_grams_load_rep_inputs_week_tags_and_chart_axes: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Tight tactical equipment grid: 1360px max container width, 24px desktop horizontal padding (16px mobile), 20px–24px panel padding, 16px modular gutters, and 28px–36px vertical separation between primary training instruments."
radius: "Machined angular industrial geometry: 10px for primary instrument cards, 6px for inputs, workout tabs, and action buttons, 4px for set check-off stamps and mesocycle tags, 9999px only for status dots and slider knobs."
---

# New Year 90-Day Fitness Body Planner — Design System

## Overview
Build [BRAND], a science-backed dark industrial 90-day New Year physique transformation and strength training planner web application for [ATHLETE_NAME] executing the [PROGRAM_GOAL] (starting at [START_WEIGHT_KG] kg toward a [TARGET_WAIST_CM] cm target waist). Styled with matte gunmetal charcoal panels, machined steel hairlines, high-visibility signal-orange highlights, and tactical teal biometric indicators, the app opens directly into a rich, pre-populated athletic command deck featuring: (1) a sticky Tactical Command Bar with global Metric/Imperial (kg/cm vs. lb/in) unit switching, active week selector (Week 1–12), and one-click Print Weekly Sheet trigger; (2) an Athletic Telemetry Hero Deck with 4 live-linked KPI readouts and a custom SVG Macro & Cycle Readiness Instrument; (3) a real-time Mifflin-St Jeor BMR, TDEE, and Protein/Carb/Fat macro calculator with Cut, Body Recomp, and Lean Bulk presets, activity multipliers, and per-meal split breakdown; (4) an interactive 12-week Training Split Planner toggling between 4-Day Upper/Lower and 6-Day Push-Pull-Legs with clickable set/rep check-off logging, editable load/reps, live session tonnage calculation, and deload/overload mesocycle badges; (5) an interactive Dual-Axis SVG Body-Weight & Waist Trend Curve Chart with inline weekly check-in logging; and (6) full localStorage persistence, JSON export/import, and a crisp black-on-white @media print weekly gym workout sheet. All variables, exercise splits, and seed check-ins live in a single src/content.ts file with zero hardcoded calendar years or fixed calendar dates.

- Audience: Strength athletes, busy professionals, fitness creators, and gym lifters executing a disciplined 90-day body recomposition, fat-loss, or lean-bulk transformation block.
- Tone: Industrial, tactical, evidence-based, disciplined, and utilitarian — zero gimmicky fitness hype, every metric grounded in real exercise and nutrition math.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Iron Obsidian** `#0B0C0E` — Primary full-bleed matte dark industrial application canvas
- **Machined Charcoal** `#14161A` — Modular instrumentation panels, calculator cards, workout deck, and chart housings
- **Knurled Steel** `#1C1F25` — Recessed numeric inputs, inactive split/day tabs, unchecked set stamps, and table striping
- **Signal Orange** `#FF5A1F` — Primary tactical CTA buttons, checked set stamps, body-weight curve, and fat-macro/calorie ring (paired with #0B0C0E text on filled buttons)
- **Tactical Teal** `#14B8A6` — Secondary hero accent, protein macro allocation, waist-measurement trend curve, and progressive overload badges
- **Tungsten Amber** `#EAB308` — Carbohydrate macro band, scheduled deload week callouts (W04/W08/W12), and PR/milestone accents
- **Titanium White** `#F3F4F6` — Condensed athletic display headlines, primary tabular metrics, and active labels
- **Alloy Muted** `#9CA3AF` — Secondary labels, exercise cues, chart axis ticks, and helper captions
- **Steel Hairline** `#262A32` — 1px machined plate borders, crosshair gridlines, and ledger rules

## Typography
- **Athletic display headings, uppercase module titles, and large KPI figures** — Barlow Condensed (OFL), weights 600/700/800. Self-host the font files.
- **Interface controls, exercise lists, nutrition cues, and body copy** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry readouts, kcal/macro grams, load/rep inputs, week tags, and chart axes** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight tactical equipment grid: 1360px max container width, 24px desktop horizontal padding (16px mobile), 20px–24px panel padding, 16px modular gutters, and 28px–36px vertical separation between primary training instruments.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn athletic instrumentation and icons: custom geometric [BRAND] hexagonal plate emblem SVG, Hero concentric SVG Macro & Cycle Readiness Instrument, segmented SVG Macro Allocation Bar, Dual-Axis SVG Body-Weight & Waist Trend Curve Chart, subtle machined corner ticks and technical gridlines, and Lucide icons. Zero external raster images.

## Shapes
- Border radius: Machined angular industrial geometry: 10px for primary instrument cards, 6px for inputs, workout tabs, and action buttons, 4px for set check-off stamps and mesocycle tags, 9999px only for status dots and slider knobs. (token: `full`)

## Components
- Sticky Tactical Command Bar (Sticky top header (`h-14`, `bg-[#0B0C0E]/92 backdrop-blur-md border-b border-[#262A32]`) with 1360px inner flex bar. On 390px mobile, top row shows brand mark, unit toggle, and Print button; a compact horizontally scrollable sub-strip underneath houses the 4 section anchor links and week stepper.)
- Athletic Telemetry Command Deck (12-column industrial bento deck (`lg:grid-cols-12 gap-4`) inside a Machined Charcoal card with subtle 1px corner registration ticks and a faint dark technical hairline grid behind the SVG instrument. Left occupies 7 columns (with 2x2 KPI plate subgrid); right occupies 5 columns. Stacks cleanly to single column on 390px mobile.)
- Real-Time Mifflin-St Jeor TDEE & Macro Calculator (12-column desktop split (`lg:grid-cols-12 gap-5`): Left controls take 5 columns in a recessed Knurled Steel container; right output deck takes 7 columns with a 3-up energy readout strip, SVG macro bar, and 3-column macro plates (`grid-cols-1 sm:grid-cols-3 gap-3`). Fully responsive on 390px mobile with >= 44px touch-height controls.)
- Interactive 12-Week Training Split Planner & Set Logger (Full-width Machined Charcoal panel (`border border-[#262A32] rounded-[10px]`). The 12-week strip uses a 6x2 or 12-col horizontal ribbon (`overflow-x-auto` on mobile); day tabs sit directly above the structured workout rows. On 390px mobile, each exercise renders as a clean stacked tactical card with full-width 44px touch-target set stamp buttons (`S1`–`S4`) and side-by-side Load/Rep inputs so nothing overflows horizontally.)
- Body-Weight & Waist Trend Curve Chart & Check-In Log (12-column desktop split (`lg:grid-cols-12 gap-5`): 7 columns for the Dual-Axis SVG Chart + live node telemetry strip; 5 columns for the 'Log Weekly Check-In' form, with the tabular Weekly Check-In Ledger below (inside a safe overflow-x-auto wrapper on 390px mobile).)
- Printable Weekly Gym Sheet, Backup Modal & Footer (Print sheet uses clean 1px solid `#111827` print grids with `@page { size: auto; margin: 12mm; }` and `break-inside: avoid` per workout day card. Modal is centered (`max-w-xl`), accessible via Escape/backdrop; footer is a crisp single-row bar (`border-t border-[#262A32] py-6`) stacking cleanly on mobile.)

## Do's and Don'ts
- Don't: NEVER hardcode four-digit calendar years or fixed calendar dates/month names anywhere in UI copy, seed logs, or print headers. Always use evergreen 'Week 1–12', 'W01–W12', 'Day 1–90', and '90-Day Cycle'.
- Don't: NEVER mention real commercial gym chains, wearable devices, supplement labels, nutrition trackers, or third-party fitness app trademarks anywhere in UI copy, sample workouts, or code.
- Don't: NEVER make external network calls, include backend APIs, load remote CDN scripts/fonts/stylesheets, or emit source maps in dist/.
- Don't: NEVER mention VibeFather anywhere in the app UI, sample workouts, or printable sheet except the optional [CREDIT] footer link.
- Don't: NEVER hide sections behind opacity: 0 or clip-path scroll traps; every module must render immediately visible on initial load with realistic pre-populated training and check-in data.
- Don't: NEVER allow horizontal page overflow on 390x844 mobile or 1440x900 desktop; contain wide week strips and ledger tables inside overflow-x-auto containers or stacked mobile cards.
- Don't: NEVER scatter exercise splits, macro defaults, or check-in records across components; keep all variable defaults and initial data centralized in src/content.ts.

## Motion
- Crisp mechanical tactile detents (140ms–200ms cubic-bezier(0.2, 0.9, 0.3, 1)) when stamping sets complete, switching Upper/Lower vs. PPL splits, toggling Metric/Imperial units, or selecting Cut/Recomp/Lean Bulk presets.
- Smooth 420ms ease-out SVG arc and bar interpolation on the Hero Macro & Readiness Instrument and Macro Allocation Bar whenever TDEE parameters change.
- Subtle crosshair highlight and active node ring transitions along the Dual-Axis Body-Weight & Waist Trend Curve Chart on hover or week selection.
- Every section renders fully visible immediately on initial load without scroll-hidden opacity gates; honor prefers-reduced-motion: reduce across all transitions.

## Imagery
100% precision code-drawn athletic instrumentation and icons: custom geometric [BRAND] hexagonal plate emblem SVG, Hero concentric SVG Macro & Cycle Readiness Instrument, segmented SVG Macro Allocation Bar, Dual-Axis SVG Body-Weight & Waist Trend Curve Chart, subtle machined corner ticks and technical gridlines, and Lucide icons. Zero external raster images.

## Tone
Industrial, tactical, evidence-based, disciplined, and utilitarian — zero gimmicky fitness hype, every metric grounded in real exercise and nutrition math.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-90-day-fitness-body-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
