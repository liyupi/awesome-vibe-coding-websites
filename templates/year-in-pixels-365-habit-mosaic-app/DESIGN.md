---
name: "Year-in-Pixels 365 Habit Mosaic App"
rounded: "full"
colors:
  warm_linen_canvas: "#F4EFE6"
  alabaster_studio_surface: "#FBF8F3"
  recessed_paper_socket: "#EAE2D5"
  deep_charcoal_ink: "#1E1B18"
  warm_graphite: "#5A534B"
  stone_hairline: "#DDD4C6"
  radiant_amber: "#E69F22"
  botanical_teal: "#3D8B74"
  studio_cobalt: "#3668B2"
  terracotta_clay: "#C96852"
  twilight_plum: "#8B6BB1"
  ember_streak_flame: "#D95525"
typography:
  editorial_masthead_poster_title_and_section_headings: { family: "Newsreader", weights: [400, 500, 600] }
  workspace_controls_habit_switches_tooltips_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  matrix_coordinates_m01_m12_01_31_streak_odometers_and_percentages: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max workspace container 1360px centered with 16px mobile / 32px desktop side gutters, compact 16px-20px vertical spacing in the primary hero studio so the full 12x31 mosaic and synchronized inspector fit above the fold on 1440x900 desktop, and 32px-44px breathing rhythm between the analytics suite and poster studio bands below."
radius: "Tactile architectural geometry: 4px on individual 365-day mosaic tiles for crisp pixel-ceramic feel, 10px on studio panels and cards, 8px on swatch buttons and form inputs, and 999px exclusively on filter pills and streak badges."
---

# Year-in-Pixels 365 Habit Mosaic App — Design System

## Overview
Build an evergreen, tactile 365-day Year-in-Pixels mood and multi-habit mosaic tracker web application for [BRAND], configured for [OWNER_NAME]'s New Year Goal theme ([CYCLE_THEME]) with flagship habit [PRIMARY_HABIT] and poster motto [POSTER_MOTTO]. Open directly onto a warm-linen editorial workspace featuring an interactive 12-month (M01-M12) by 31-day (01-31) luminous color-coded pixel matrix pre-populated with a realistic 255-day sample rhythm and open remaining days ready to paint. Clicking any tile selects it in the synchronized Day Inspector to paint mood (Radiant, Calm, Focused, Tired, Recharge), toggle 4 customizable habits ([PRIMARY_HABIT], Movement, Reading, Early Rise), and edit a one-line daily reflection note—or switch to Quick-Paint Brush mode for rapid click-and-drag painting. Include live streak flame counters, habit overlay filter pills, interactive SVG mood distribution and 12-month rhythm analytics, subtle procedural Web Audio tactile pops with a persistent mute toggle, localStorage persistence, offline 2x PNG annual heatmap poster rendering via HTML5 Canvas, and one-click JSON/CSV backup export. Centralize all default copy, mood pigment definitions, habit configurations, sample rhythm seeds, and poster presets in one clean src/content.ts file. Never print any hardcoded four-digit calendar year or fixed calendar date strings anywhere.

- Audience: Makers, designers, writers, founders, and mindful self-trackers who want an evergreen, distraction-free personal ritual studio to visualize their 365-day mood and habit cadence and export frame-ready annual posters.
- Tone: Warm, editorial, meditative, and architecturally precise—like a fine Japanese-Nordic cotton-paper stationery studio fused with a quiet Swiss precision instrument.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Canvas** `#F4EFE6` — Primary tactile cotton-paper workspace ground
- **Alabaster Studio Surface** `#FBF8F3` — Elevated mosaic frame, day inspector panel, analytics cards, and poster studio container
- **Recessed Paper Socket** `#EAE2D5` — Unpainted day tiles, recessed pill tracks, and subtle inactive slot backgrounds
- **Deep Charcoal Ink** `#1E1B18` — Editorial serif titles, primary tabular numerals, active selection ring, and high-contrast buttons
- **Warm Graphite** `#5A534B` — Axis labels (M01-M12, 01-31), reflection notes, secondary metadata, and WCAG AA body copy
- **Stone Hairline** `#DDD4C6` — Crisp 1px structural borders, ledger dividers, and quiet card framing
- **Radiant Amber** `#E69F22` — Mood pigment 1 (Radiant): luminous peak energy, warm sunlit gold tiles, and 4/4 perfect-day star pips
- **Botanical Teal** `#3D8B74` — Mood pigment 2 (Calm): grounded clarity, balanced cadence, and saved-state confirmations
- **Studio Cobalt** `#3668B2` — Mood pigment 3 (Focused): deep work flow state and analytical primary stroke
- **Terracotta Clay** `#C96852` — Mood pigment 4 (Tired): low-energy pace indicator and gentle rest signal
- **Twilight Plum** `#8B6BB1` — Mood pigment 5 (Recharge): intentional recovery, weekend restoration, and reflection mood
- **Ember Streak Flame** `#D95525` — Live streak flame icon fill, active streak pill highlight, and milestone pulse accents

## Typography
- **Editorial masthead, poster title, and section headings** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Workspace controls, habit switches, tooltips, and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Matrix coordinates (M01-M12, 01-31), streak odometers, and percentages** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max workspace container 1360px centered with 16px mobile / 32px desktop side gutters, compact 16px-20px vertical spacing in the primary hero studio so the full 12x31 mosaic and synchronized inspector fit above the fold on 1440x900 desktop, and 32px-44px breathing rhythm between the analytics suite and poster studio bands below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-crafted visual instruments: luminous mineral-pigment CSS/SVG pixel mosaic tiles over subtle inline SVG fine cotton-paper grain, custom vector ember streak flames, architectural SVG mood donut and 12-month rhythm wave charts, and an offline HTML5 Canvas high-DPI annual print poster renderer—zero external stock bitmaps or remote CDNs.

## Shapes
- Border radius: Tactile architectural geometry: 4px on individual 365-day mosaic tiles for crisp pixel-ceramic feel, 10px on studio panels and cards, 8px on swatch buttons and form inputs, and 999px exclusively on filter pills and streak badges. (token: `full`)

## Components
- Sticky Editorial Studio Header (Full-width sticky 64px flex bar inside a 1360px container with 16px mobile / 32px desktop padding.)
- Live Streak & Annual Rhythm Telemetry Strip (4-column equal-width grid on desktop (12px gap, compact 14px-16px padding), stacking into a tight 2x2 grid on 390px mobile.)
- Habit Overlay Filter Pills & Quick-Paint Brush Toolbar (Flex row with space-between alignment on desktop wrapping cleanly into two uncluttered rows on mobile, with pill buttons >= 36px touch height.)
- Interactive 12x31 Year-in-Pixels Mosaic & Synchronized Day Inspector (12-column desktop split (8 cols mosaic canvas / 4 cols sticky inspector card, 20px gap); stacks vertically on tablet and 390px mobile with inspector cleanly below the mosaic.)
- Mood Distribution, Habit Streak Flames & 12-Month Rhythm Analytics (12-column editorial bento grid (row 1: 4 cols + 8 cols; row 2: 12 cols full width; 20px gutters), stacking cleanly to single column on 390px mobile.)
- Offline 2x Annual Heatmap PNG Poster Studio & Evergreen Footer (12-column studio split (4 cols controls / 8 cols framed 3:2 live poster preview) above a compact 56px hairline footer.)

## Do's and Don'ts
- Don't: Never display any hardcoded four-digit calendar year or fixed calendar date names anywhere in the UI, sample reflections, CSV headers, or exported PNG poster; use strictly evergreen labels (M01-M12, Month 01-12, Day 01-31, Week 01-52, 365 Days, Annual Cycle, New Year Goal).
- Don't: Never use any real commercial habit-tracker, stationery, software, or consumer brand names, logos, or trademarks anywhere in code, copy, or sample data.
- Don't: Never load external CDN scripts, Google Fonts links, remote images, or external MP3/WAV audio files; bundle all fonts via @fontsource and synthesize all sounds purely via Web Audio API.
- Don't: Never initialize or auto-play Web Audio before the first user gesture, and never hide the header sound mute/unmute toggle.
- Don't: Never ship an empty unpopulated matrix on first load; always seed a realistic 255-to-265-day organic sample rhythm with active streak and reflections while leaving final months open to paint.
- Don't: Never taint the HTML5 Canvas PNG export with cross-origin assets; render the 2x annual poster strictly from local fonts and vector Canvas drawing commands.
- Don't: Never produce horizontal page overflow at 390x844 mobile or 1440x900 desktop, never include source maps in dist/, and never require a backend or login wall.
- Don't: Never scatter copy, mood names, or default habits across components; keep all editable product copy and defaults centralized inside src/content.ts.

## Motion
- Mosaic day tiles respond with a crisp 140ms cubic-bezier(0.22, 1, 0.36, 1) hover scale (1.16) and soft ceramic shadow lift while projecting a snappy coordinate tooltip.
- Painting a mood pigment triggers a subtle 220ms radial ink-bloom scale pulse on the tile paired with its dedicated pentatonic Web Audio tone.
- Toggling any habit overlay filter pill smoothly cross-fades non-matching tiles to 20% opacity (200ms ease-out) while matching tiles stay crisp and vivid.
- Completing all 4 habits on a day illuminates a subtle golden corner star pip and fires a gentle warm triad Web Audio chime.
- SVG donut segments, 12-month stacked bars, and streak flame meters transition smoothly over 320ms cubic-bezier(0.22, 1, 0.36, 1) whenever state mutates, degrading cleanly to instant states under prefers-reduced-motion: reduce.

## Imagery
100% crisp code-crafted visual instruments: luminous mineral-pigment CSS/SVG pixel mosaic tiles over subtle inline SVG fine cotton-paper grain, custom vector ember streak flames, architectural SVG mood donut and 12-month rhythm wave charts, and an offline HTML5 Canvas high-DPI annual print poster renderer—zero external stock bitmaps or remote CDNs.

## Tone
Warm, editorial, meditative, and architecturally precise—like a fine Japanese-Nordic cotton-paper stationery studio fused with a quiet Swiss precision instrument.

---
— Prompt by VibeFather · https://vibefather.ai/t/year-in-pixels-365-habit-mosaic-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
