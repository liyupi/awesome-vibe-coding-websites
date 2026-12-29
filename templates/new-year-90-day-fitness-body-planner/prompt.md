# New Year 90-Day Fitness Body Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a science-backed dark industrial 90-day New Year physique transformation and strength training planner web application for [ATHLETE_NAME] executing the [PROGRAM_GOAL] (starting at [START_WEIGHT_KG] kg toward a [TARGET_WAIST_CM] cm target waist). Styled with matte gunmetal charcoal panels, machined steel hairlines, high-visibility signal-orange highlights, and tactical teal biometric indicators, the app opens directly into a rich, pre-populated athletic command deck featuring: (1) a sticky Tactical Command Bar with global Metric/Imperial (kg/cm vs. lb/in) unit switching, active week selector (Week 1–12), and one-click Print Weekly Sheet trigger; (2) an Athletic Telemetry Hero Deck with 4 live-linked KPI readouts and a custom SVG Macro & Cycle Readiness Instrument; (3) a real-time Mifflin-St Jeor BMR, TDEE, and Protein/Carb/Fat macro calculator with Cut, Body Recomp, and Lean Bulk presets, activity multipliers, and per-meal split breakdown; (4) an interactive 12-week Training Split Planner toggling between 4-Day Upper/Lower and 6-Day Push-Pull-Legs with clickable set/rep check-off logging, editable load/reps, live session tonnage calculation, and deload/overload mesocycle badges; (5) an interactive Dual-Axis SVG Body-Weight & Waist Trend Curve Chart with inline weekly check-in logging; and (6) full localStorage persistence, JSON export/import, and a crisp black-on-white @media print weekly gym workout sheet. All variables, exercise splits, and seed check-ins live in a single src/content.ts file with zero hardcoded calendar years or fixed calendar dates.

- Audience: Strength athletes, busy professionals, fitness creators, and gym lifters executing a disciplined 90-day body recomposition, fat-loss, or lean-bulk transformation block.
- Goal: Deliver a tactile, zero-fluff athletic planning instrument where macro calculations, training split check-offs, session tonnage, body-measurement curves, and printable gym clipboard sheets stay perfectly synchronized offline in the browser.
- Tone: Industrial, tactical, evidence-based, disciplined, and utilitarian — zero gimmicky fitness hype, every metric grounded in real exercise and nutrition math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve cleanly on subpath hosting with zero source maps.
  - Import @fontsource/barlow-condensed (600, 700, 800), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and map fontFamily.display, fontFamily.sans, and fontFamily.mono in tailwind.config.js.
  - Centralize every variable ([BRAND], [ATHLETE_NAME], [PROGRAM_GOAL], [START_WEIGHT_KG], [TARGET_WAIST_CM], [CREDIT]), Mifflin-St Jeor activity multipliers, Cut/Recomp/Lean Bulk goal presets, complete 4-Day Upper/Lower and 6-Day Push-Pull-Legs exercise libraries with target sets/reps/RPE/load, 12-week mesocycle phase notes (including W04, W08, and W12 deload/taper cues), and initial Week 1–5 body-weight and waist check-in records in a single cleanly typed src/content.ts file.
  - Store all internal numeric biometric and load state in canonical metric units (kg and cm) and convert display/input values cleanly when the user toggles between Metric (kg / cm) and Imperial (lb / ft-in / in) so switching units never drifts or loses precision.
  - Persist all user state (unit system, active week 1–12, macro calculator profile & preset, selected split Upper-Lower vs. PPL, per-week/per-day exercise set check-offs & edited loads/reps, custom exercises, and Week 1–12 body check-ins) to localStorage keyed by a slug derived from [BRAND] (e.g. kinetic90-planner-v1), plus JSON backup export, JSON import, and Reset Demo Data actions.
  - Build a dedicated @media print stylesheet and printable Weekly Gym Sheet layout in src/index.css and React that hides interactive navigation, sliders, modals, and buttons, switches to crisp black ink on white paper with clean table borders, and prints the active week's Daily Macro Targets alongside structured Set/Load/Rep write-in grids for every workout day in the selected split.
  - Apply font-variant-numeric: tabular-nums on all calorie readouts, macro grams, weights, reps, tonnage figures, week badges, and measurement chart ticks.
  - Ensure spotless desktop (1440x900) and mobile (390x844) responsiveness with zero horizontal page overflow: collapse command bar controls cleanly into a sticky mobile bar + scrollable jump ribbon, stack macro inputs above macro charts, and keep 12-week ribbon and check-in tables inside contained overflow-x-auto containers.

## Variables
- [BRAND] — Training system name (default: "Kinetic90"). Fictional athletic planner name displayed in the top bar, stencil wordmark, document title, and printable gym sheet.
- [ATHLETE_NAME] — Athlete profile name (default: "Jordan Reyes"). Fictional trainee name displayed in the telemetry header and printable weekly workout sheet.
- [PROGRAM_GOAL] — 90-day transformation focus (default: "Lean Strength & Recomposition Protocol"). Concise athletic block descriptor shown in the command deck header and printed workout header.
- [START_WEIGHT_KG] — Baseline starting weight (kg) (default: "82.5"). Numeric starting body weight in kilograms used to seed Week 1 baseline and default TDEE inputs.
- [TARGET_WAIST_CM] — 90-day target waist (cm) (default: "79.0"). Numeric target waist circumference in centimeters plotted as a goal benchmark on the measurement chart.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-90-day-fitness-body-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-90-day-fitness-body-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-90-day-fitness-body-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
