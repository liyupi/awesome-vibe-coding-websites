---
name: "Home Plant Balcony Sunlight Mini-App"
rounded: "full"
colors:
  warm_herbarium_paper: "#F6F1E7"
  alabaster_ceramic: "#FDFBF7"
  sunbeam_oat: "#EFE6D4"
  forest_ink: "#1F2A22"
  dried_sage_slate: "#5E6B60"
  living_moss_green: "#2E6B4E"
  solar_amber: "#D99B26"
  terracotta_clay: "#B85D3B"
typography:
  botanical_view_titles_plant_names_sunlight_hero_callout_and_symptom_headings: { family: "Fraunces", weights: [500, 600, 700] }
  care_task_pills_soil_mix_descriptions_remedy_steps_and_navigation_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  lux_readings_daily_sun_hours_pot_cm_sizes_soil_mix_and_simulated_sun_clock_06_00_20_00: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Breathable 4px herbarium rhythm inside the 390px mobile shell: 16px horizontal screen gutters, 12px card separation, 14px alabaster card padding, and >=44px tap targets on every compass direction pill, daily care toggle, plant shelf card, leaf symptom tile, and bottom nav tab. On desktop (>640px), generous 40px viewport padding centering a 410px botanical overview rail and 390px minimalist mobile viewport shell separated by 52px."
radius: "22px on the SVG Sunlight Arc Simulator card and Plant Dossier sheet, 16px on botanical shelf cards and diagnosis detail panels, 9999px on N/E/S/W compass pills, daily mist/water/fertilize task chips, and light-zone tags, and 36px clean outer radius on the desktop architectural mobile shell."
---

# Home Plant Balcony Sunlight Mini-App — Design System

## Overview
Build [BRAND], a mobile-first urban balcony herb and indoor botanical light-meter, repotting guide, daily care tracker, and leaf-symptom diagnosis mini-app for [BALCONY_NAME] ([CLIMATE_ZONE], defaulting to [DEFAULT_EXPOSURE] — [CARE_MOTTO]). At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized botanical overview rail. Core workflows include an interactive window-direction sunlight arc simulator (North / East / South / West) with a draggable time-of-day sun slider projecting real-time lux and balcony shelf light zones, daily mist/water/fertilize task pills with completion tracking, a visual botanical shelf gallery with soil-mix repotting guides, and an interactive leaf-symptom pest-diagnosis quick-guide whose recovery actions add straight into daily care — all persisted in localStorage with zero external network calls.

- Audience: Apartment herb growers and indoor houseplant enthusiasts matching plants to real window light, indie plant boutiques, and lifestyle mobile product designers.
- Tone: Sun-warmed, tactile, calm, botanical-herbarium clarity with practical horticultural precision and zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Herbarium Paper** `#F6F1E7` — Primary warm-paper botanical linen canvas for the mobile shell and sunlit desktop stage
- **Alabaster Ceramic** `#FDFBF7` — Elevated luminous alabaster cards, plant shelf tiles, diagnosis panels, and bottom bar
- **Sunbeam Oat** `#EFE6D4` — Soft botanical sand tint for soil-mix bars, sunlight zone callouts, and subtle card wells
- **Forest Ink** `#1F2A22` — Primary Fraunces editorial titles, plant names, tabular lux telemetry, and WCAG AA body ink
- **Dried Sage Slate** `#5E6B60` — Secondary botanical latin names, watering intervals, lux labels, and inactive tab icons
- **Living Moss Green** `#2E6B4E` — Primary interactive CTA fill, completed care task checkmarks, thriving plant pills, and active tab pill
- **Solar Amber** `#D99B26` — Interactive SVG sun orb, golden sunlight beam gradient, direct-sun hour meter, and warm exposure highlight
- **Terracotta Clay** `#B85D3B` — Potted clay vessel accents, water-due badge, urgent leaf-symptom indicator, and repot readiness highlight

## Typography
- **Botanical view titles, plant names, sunlight hero callout, and symptom headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Care task pills, soil-mix descriptions, remedy steps, and navigation labels** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Lux readings, daily sun hours, pot cm sizes, soil mix %, and simulated sun clock (06:00–20:00)** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Breathable 4px herbarium rhythm inside the 390px mobile shell: 16px horizontal screen gutters, 12px card separation, 14px alabaster card padding, and >=44px tap targets on every compass direction pill, daily care toggle, plant shelf card, leaf symptom tile, and bottom nav tab. On desktop (>640px), generous 40px viewport padding centering a 410px botanical overview rail and 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn botanical SVG artwork and Lucide iconography with zero external image requests. Includes a minimalist sunlit-leaf geometric SVG emblem for [BRAND], an interactive SVG Window-Direction Sunlight Arc & Architectural Balcony Cross-Section Simulator (parabolic dashed sun track, radiant amber sun orb, dynamic angled sunbeam polygon illuminating Outer Rail, Mid Sill, and Shade Shelf zones), 6 charming botanical SVG potted plant illustrations in terracotta and alabaster planters (Sweet Basil, Fiddle Leaf Fig, Rosemary, Silver Pothos, Trailing Mint, Dwarf Olive), and 6 distinct botanical SVG leaf-symptom diagnostic icons (yellowing veins, brown crisp tip, fine web stippling, stretched node stem, drooping leaf, glossy droplets).

## Shapes
- Border radius: 22px on the SVG Sunlight Arc Simulator card and Plant Dossier sheet, 16px on botanical shelf cards and diagnosis detail panels, 9999px on N/E/S/W compass pills, daily mist/water/fertilize task chips, and light-zone tags, and 36px clean outer radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Botanical Showcase (Mobile <=640px: full-viewport flex column with 58px sticky warm-alabaster top bar, independently scrollable view, and 68px fixed alabaster bottom navigation bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Sticky Botanical Header & Quick Window Pill (58px sticky frosted warm-alabaster header (bg-[#FDFBF7]/90 backdrop-blur-md border-b border-[#1F2A22]/8) with JetBrains Mono lux readout and zero horizontal overflow.)
- Interactive Window-Direction Sunlight Arc Simulator (#/sunlight) (4-button N/E/S/W compass pill bar, 220px interactive SVG sunlight arc & balcony beam canvas inside a 22px alabaster card, tactile full-width time slider, 3-column mono metric strip, and live placement advice card.)
- Daily Mist, Water & Fertilize Task Pills (#/care) (Progress meter card, horizontally scrollable filter pills, and stacked 16px-radius alabaster task pill cards with generous >=44px touch targets.)
- Botanical Shelf Gallery & Repotting Guide (#/shelf) (Light-zone filter chips, 2-column 12px-gap alabaster plant gallery cards with custom 76px SVG illustrations, and a slide-up/inline Plant Dossier & Soil Mix Repotting Guide sheet.)
- Interactive Leaf Symptom Quick-Guide & Pest Diagnosis (#/diagnose) (2-column visual symptom grid with bespoke 44px SVG leaf-state icons above a spacious warm-alabaster 3-step recovery dossier card.)

## Do's and Don'ts
- Don't: Do NOT use any real plant-care app brands, garden retail chains, fertilizer brands, or third-party super-app names; keep every brand, space label, and soil mix 100% fictional.
- Don't: Do NOT make any external network requests, external camera/light-sensor permission prompts, CDN font links, remote image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT render a fake commercial smartphone bezel, notch, Dynamic Island, or hardware logo on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like 'Today', 'Every 2 days', 'Every 2 weeks', 'Next Active Growth Cycle', '06:00–20:00').
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Dragging the Time-of-Day sun slider smoothly glides the SVG golden sun orb along the parabolic arc and tilts the translucent sunbeam cone across the balcony cross-section in real time.
- Switching compass direction (North, East, South, West) smoothly recalculates peak lux, sun-hour curve, and shelf zone badges in 240ms ease-out.
- Checking off a daily mist/water/fertilize pill plays a crisp 180ms living-moss checkmark pop and updates the daily care progress meter.
- Opening a Plant Dossier or Leaf Diagnosis card expands smoothly in 220ms cubic-bezier(0.22, 1, 0.36, 1) without layout jump.
- All solar glow effects and transitions honor prefers-reduced-motion: reduce.

## Imagery
100% bespoke code-drawn botanical SVG artwork and Lucide iconography with zero external image requests. Includes a minimalist sunlit-leaf geometric SVG emblem for [BRAND], an interactive SVG Window-Direction Sunlight Arc & Architectural Balcony Cross-Section Simulator (parabolic dashed sun track, radiant amber sun orb, dynamic angled sunbeam polygon illuminating Outer Rail, Mid Sill, and Shade Shelf zones), 6 charming botanical SVG potted plant illustrations in terracotta and alabaster planters (Sweet Basil, Fiddle Leaf Fig, Rosemary, Silver Pothos, Trailing Mint, Dwarf Olive), and 6 distinct botanical SVG leaf-symptom diagnostic icons (yellowing veins, brown crisp tip, fine web stippling, stretched node stem, drooping leaf, glossy droplets).

## Tone
Sun-warmed, tactile, calm, botanical-herbarium clarity with practical horticultural precision and zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/home-plant-balcony-sunlight-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
