# Year-in-Pixels 365 Habit Mosaic App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an evergreen, tactile 365-day Year-in-Pixels mood and multi-habit mosaic tracker web application for [BRAND], configured for [OWNER_NAME]'s New Year Goal theme ([CYCLE_THEME]) with flagship habit [PRIMARY_HABIT] and poster motto [POSTER_MOTTO]. Open directly onto a warm-linen editorial workspace featuring an interactive 12-month (M01-M12) by 31-day (01-31) luminous color-coded pixel matrix pre-populated with a realistic 255-day sample rhythm and open remaining days ready to paint. Clicking any tile selects it in the synchronized Day Inspector to paint mood (Radiant, Calm, Focused, Tired, Recharge), toggle 4 customizable habits ([PRIMARY_HABIT], Movement, Reading, Early Rise), and edit a one-line daily reflection note—or switch to Quick-Paint Brush mode for rapid click-and-drag painting. Include live streak flame counters, habit overlay filter pills, interactive SVG mood distribution and 12-month rhythm analytics, subtle procedural Web Audio tactile pops with a persistent mute toggle, localStorage persistence, offline 2x PNG annual heatmap poster rendering via HTML5 Canvas, and one-click JSON/CSV backup export. Centralize all default copy, mood pigment definitions, habit configurations, sample rhythm seeds, and poster presets in one clean src/content.ts file. Never print any hardcoded four-digit calendar year or fixed calendar date strings anywhere.

- Audience: Makers, designers, writers, founders, and mindful self-trackers who want an evergreen, distraction-free personal ritual studio to visualize their 365-day mood and habit cadence and export frame-ready annual posters.
- Goal: Deliver an immediately usable, tactile personal habit-and-mood studio where every click visibly enriches the 365-day mosaic, recalculates live streaks and SVG charts, persists locally without a backend, and exports crisp 2x PNG posters and CSV/JSON logs offline.
- Tone: Warm, editorial, meditative, and architecturally precise—like a fine Japanese-Nordic cotton-paper stationery studio fused with a quiet Swiss precision instrument.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all bundled assets resolve relatively with zero source maps.
  - Import self-hosted @fontsource/newsreader (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx so zero external CDN font requests occur.
  - Centralize all brand variables, cycle theme copy, mood pigment tokens, default 4 habits, deterministic 365-day realistic sample rhythm generator seeds and reflections, poster finish presets, and UI labels inside a single src/content.ts module.
  - Build a deterministic 365-day calendar model in src/lib/calendar.ts with 12 evergreen months (M01 through M12) whose exact day lengths sum to 365 (31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31), marking non-existent slots (e.g., M02 days 29-31) cleanly as inactive structural dots.
  - Pre-populate Months M01 through M09 Day 18 (261 logged days) with a realistic, organic human rhythm—including natural deep-work weekday clusters, periodic recharge/tired dips, realistic one-line reflections on milestone days, and an active current streak ending on M09 Day 18—while leaving M09 Day 19 through M12 Day 31 open as inviting unpainted paper sockets.
  - Implement src/lib/storage.ts to persist all day records (mood, 4 habit booleans, daily reflection note), customized habit names, selected active day, poster studio customization options, and audio mute preference in localStorage with safe schema fallback and one-click Reset to Sample or Clear Cycle controls.
  - Implement src/lib/sound.ts using pure Web Audio API oscillators and filtered noise envelopes (zero audio files): pentatonic ceramic chime notes unique to each of the 5 moods (C5, D5, E5, G4, A4), crisp mechanical toggle ticks for habits, warm celebratory chord arpeggio when completing a 4/4 Perfect Day, and soft paper click on filter pills—strictly unlocked after first user gesture and controlled by a persistent header mute toggle.
  - Implement src/lib/export.ts for 100% offline browser downloads: (1) high-DPI 2x PNG annual heatmap poster renderer (2400x1600px offscreen HTML5 Canvas) drawing paper grain, editorial serif title, motto, crisp 12x31 mosaic matrix with rounded tiles, optional habit pip dots, mood legend swatches, and live streak/mood summary footer using local fonts so the canvas never taints; (2) full 365-row RFC-4180 CSV spreadsheet export; (3) complete JSON state export and JSON file import restore.

## Variables
- [BRAND] — App workspace name (default: "PixelYear"). Fictional evergreen habit mosaic application name.
- [CYCLE_THEME] — Annual cycle theme label (default: "Year of Calm Focus"). Short evergreen motto badge displayed in the top workspace header without any calendar year.
- [OWNER_NAME] — Default journal owner name (default: "Elena Park"). Fictional person name pre-filled on the annual heatmap poster masthead.
- [PRIMARY_HABIT] — Flagship daily habit title (default: "Deep Work"). First of the four customizable daily habits tracked across the 365-day grid.
- [POSTER_MOTTO] — Annual poster subtitle (default: "Small daily tiles build an extraordinary year"). Evergreen caption printed beneath the title on the exported 2x PNG heatmap poster.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/year-in-pixels-365-habit-mosaic-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/year-in-pixels-365-habit-mosaic-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/year-in-pixels-365-habit-mosaic-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
