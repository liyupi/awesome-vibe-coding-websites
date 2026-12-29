---
name: "Private Aviation Jet Charter Booking"
rounded: "sm"
colors:
  midnight_tarmac: "#07080B"
  hangar_charcoal: "#111318"
  cockpit_slate: "#181B23"
  fine_meridian_line: "#242834"
  highlighted_border: "#383F52"
  burnished_champagne_gold: "#D9B36C"
  stratosphere_azure: "#38BDF8"
  warm_ivory: "#F5F2EB"
  warm_pewter: "#9FA6B2"
  alert_amber: "#F59E0B"
typography:
  haute_editorial_serif_display_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  luxury_interface_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  icao_codes_mach_telemetry_charter_fares: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Generous 1440px max-width luxury editorial container with 28px horizontal padding on desktop (16px on mobile), delicate 1px #242834 horizontal hairline section bands, spacious 96px–120px vertical breathing room on desktop (60px on mobile), and 20px–28px internal instrument panel padding."
radius: "Haute architectural restraint: 2px–4px razor-refined corners on cards, buttons, and map consoles; soft circular pills used sparingly for compact ICAO waypoint tags and live status dots."
---

# Private Aviation Jet Charter Booking — Design System

## Overview
An ultra-refined dark runway editorial flagship website for [BRAND], a bespoke private jet charter and empty-leg flight house. Pairs midnight obsidian surfaces, burnished champagne gold, and stratosphere azure aeronautical instrumentation with an above-the-fold HTML5 Canvas meridian flight visualizer, an interactive vector global flight-range route planner calculating great-circle distance, block duration, range rings, and charter fare across Light, Super-Midsize, and Ultra Long-Range classes, clickable top-down architectural SVG cabin seating layouts, a filterable empty-leg board with relative departure windows, jet-card membership tiers, and a slide-over Concierge Request Drawer.

- Audience: Principals, executive assistants, family offices, corporate flight coordinators, and private aviation travelers booking direct on-demand charters, positioning empty legs, and guaranteed-availability jet cards.
- Tone: Haute editorial, hushed authority, bespoke hospitality, aeronautical precision; never loud, never promotional, grounded in authentic ICAO terminology and crisp specifications.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Tarmac** `#07080B` — Primary full-page dark obsidian background
- **Hangar Charcoal** `#111318` — Elevated surface for route planner, cabin blueprints, empty-leg board, and drawers
- **Cockpit Slate** `#181B23` — Recessed instrument readouts, input wells, and zone specification cards
- **Fine Meridian Line** `#242834` — 1px editorial hairline dividers and architectural frame borders
- **Highlighted Border** `#383F52` — Hovered panel borders and active blueprint outlines
- **Burnished Champagne Gold** `#D9B36C` — Primary editorial luxury accent, active great-circle flight arcs, and conversion CTAs
- **Stratosphere Azure** `#38BDF8` — Secondary aeronautical telemetry accent, non-stop aircraft range rings, orbital meridian grid, and non-stop status
- **Warm Ivory** `#F5F2EB` — High-contrast display serif titles and tabular flight figures
- **Warm Pewter** `#9FA6B2` — Refined editorial body copy and metadata (WCAG AA on Midnight Tarmac)
- **Alert Amber** `#F59E0B` — Fuel tech-stop advisories when a selected route exceeds Light cabin non-stop range

## Typography
- **Haute Editorial Serif & Display Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Luxury Interface & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **ICAO Codes, Mach Telemetry & Charter Fares** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous 1440px max-width luxury editorial container with 28px horizontal padding on desktop (16px on mobile), delicate 1px #242834 horizontal hairline section bands, spacious 96px–120px vertical breathing room on desktop (60px on mobile), and 20px–28px internal instrument panel padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn bespoke luxury aeronautical visuals: HTML5 Canvas 2D orbital meridian globe with animated great-circle arcs, precision inline SVG dot-matrix world route-planner map with dynamic non-stop range rings, architectural top-down SVG cabin seating blueprints for 3 original fictional aircraft classes, minimalist FBO schematic line art, and Lucide icons. Zero external image requests, zero stock photography, zero real aircraft manufacturer silhouettes.

## Shapes
- Border radius: Haute architectural restraint: 2px–4px razor-refined corners on cards, buttons, and map consoles; soft circular pills used sparingly for compact ICAO waypoint tags and live status dots. (token: `sm`)

## Components
- Sticky Haute Editorial Navigation Bar (Fixed 72px translucent Midnight Tarmac header (rgba(7,8,11,0.88) + backdrop-blur-md) with 1px #242834 bottom hairline across max-w-[1440px] container.)
- Hero & Live Aeronautical Meridian Visualizer (12-column haute editorial asymmetric split above the fold at 1440x900 (5 cols left headline/CTAs/metrics, 7 cols right interactive Aeronautical Meridian Canvas frame) over subtle hairline coordinate rules; stacks gracefully to single-column with zero overflow at 390x844.)
- Interactive Vector Global Flight-Range Route Planner & Fare Estimator (Full-width dark instrument console (#111318 with 1px #242834 hairlines): top responsive flight-control bar above a 12-column split (8 cols interactive 16:9 SVG route & range-ring map, 4 cols live Manifest & Fare card). Adapts cleanly on mobile with bounded viewBox map and stacked controls.)
- Interactive Fleet Showcase & Top-Down Cabin Seating Blueprint (12-column split workbench inside #111318 frame (7 cols crisp architectural SVG top-down cabin blueprint + interactive zone legend pills, 5 cols active cabin metrics & selected zone specification dossier).)
- Curated Empty-Leg Positioning Flights Board (Filter strip above a 3-column hairline-bordered architectural grid (2 columns tablet, 1 column mobile) with JetBrains Mono ICAO route headers and Champagne Gold savings badges.)
- Private FBO Terminal & In-Flight Hospitality Editorial (3-column luxury lookbook editorial spread with generous vertical padding and delicate top gold hairline rules.)

## Do's and Don'ts
- Don't: Never mention any real private aviation operator, jet-card company, or commercial aircraft manufacturer names or model codes; never trace patented commercial fuselage silhouettes — strictly use fictional [BRAND] and original fictional classes (Valiant S-300, Meridian M-650, Aurelia LR-900).
- Don't: Never display calendar dates, years, copyright years, or calendar date-picker inputs anywhere on the frontend UI; express all departure timings strictly as relative windows (e.g. 'Departs in 8 hrs', 'Within 48 hrs', 'Next 24 Hours').
- Don't: Never make external network requests: no Google Fonts, no external CDN scripts, no stock photo hotlinks, no external map tiles, and no backend API submissions.
- Don't: Never mention VibeFather (except optional [CREDIT]) or any third-party template marketplace or competitor anywhere in copy, comments, or metadata.
- Don't: Never generate source maps (build.sourcemap: false) or ship files outside dist/.
- Don't: Never hide sections with clip-path or opacity:0 gated solely on IntersectionObserver; keep all content visible by default and respect prefers-reduced-motion.
- Don't: Never allow horizontal scroll overflow at 1440x900 desktop or 390x844 mobile; keep SVG maps, cabin blueprints, empty-leg tables, and drawer controls cleanly bounded.

## Motion
- Hero HTML5 Canvas renders a serene, continuous 60fps dark orbital meridian globe in Stratosphere Azure (#38BDF8) with luminous Burnished Champagne Gold (#D9B36C) great-circle flight pulses traversing iconic private FBO pairs.
- Route planner SVG dynamically redraws great-circle flight trajectories and scales the aircraft non-stop range halo with smooth 320ms cubic-bezier(0.22, 1, 0.36, 1) transitions on every airport or cabin class selection.
- Cabin seating blueprint highlights clicked architectural zones in Champagne Gold with smooth spec-sheet crossfades.
- All sections render visible by default with zero clip-path hiding and clean prefers-reduced-motion static fallbacks.

## Imagery
100% pure code-drawn bespoke luxury aeronautical visuals: HTML5 Canvas 2D orbital meridian globe with animated great-circle arcs, precision inline SVG dot-matrix world route-planner map with dynamic non-stop range rings, architectural top-down SVG cabin seating blueprints for 3 original fictional aircraft classes, minimalist FBO schematic line art, and Lucide icons. Zero external image requests, zero stock photography, zero real aircraft manufacturer silhouettes.

## Tone
Haute editorial, hushed authority, bespoke hospitality, aeronautical precision; never loud, never promotional, grounded in authentic ICAO terminology and crisp specifications.

---
— Prompt by VibeFather · https://vibefather.ai/t/private-aviation-jet-charter-booking · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
