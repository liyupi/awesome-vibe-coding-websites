---
name: "Interactive 16x9 Mobile App Launch Deck"
rounded: "full"
colors:
  daylight_canvas: "#EEF2F7"
  frosted_slide: "#FFFFFF"
  indigo_obsidian: "#121526"
  slate_violet: "#4E5670"
  electric_periwinkle: "#4F3DF5"
  solar_tangerine: "#FF5A36"
  mint_teal: "#0E9F7E"
  lavender_wash: "#F1EFFF"
  coral_mist: "#FFF1EC"
  frosted_border: "#D8E1EE"
typography:
  expressive_slide_titles_display_figures: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  slide_points_labels_speaker_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  slide_counters_k_factor_cpi_timers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True 16:9 presentation viewport (`aspect-[16/9] max-w-[1280px]`) centered on desktop with 40px–48px slide interior breathing room and restrained executive text density (max 3–4 concise points per block). On mobile (< 768px), adapts into a crisp zero-overflow scrollable slide card with full touch swipe and bottom presenter bar."
radius: "Expressive frosted geometry: 24px on the main 16:9 slide stage frame, 16px on internal tonal bento modules, 999px pill radius on presenter controls, channel presets, and KPI chips."
---

# Interactive 16x9 Mobile App Launch Deck — Design System

## Overview
A 12-slide 16:9 interactive consumer mobile app and mini-program go-to-market launch strategy deck for [BRAND] launching [APP_NAME]. Designed for live executive reviews and browser-native PDF exports, it pairs tonal-expressive frosted-daylight slide design with full keyboard/grid/notes/fullscreen presenter controls and four working interactive growth models (onboarding funnel toggles, viral-loop K-factor calculator, acquisition channel budget mixer, and checkable launch readiness checklist).

- Audience: Consumer app founders, mobile growth leads, marketing directors, and early-stage investors reviewing launch readiness, acquisition economics, and viral retention strategy.
- Tone: Energetic, executive, clear, and data-grounded—expressive consumer-brand color blocking balanced with frosted daylight restraint and scannable slide typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Canvas** `#EEF2F7` — Outer presentation stage surround behind the 16:9 frosted slide viewport.
- **Frosted Slide** `#FFFFFF` — Primary luminous 16:9 slide surface and elevated tonal cards.
- **Indigo Obsidian** `#121526` — Primary expressive slide headlines, key metrics, and high-contrast body text.
- **Slate Violet** `#4E5670` — Secondary slide subtitles, axis ticks, speaker notes copy, and subtle metadata.
- **Electric Periwinkle** `#4F3DF5` — Primary tonal-expressive accent for active slide highlights, progress bar, viral growth curve, and interactive sliders.
- **Solar Tangerine** `#FF5A36` — Second strong expressive accent for GTM callout blocks, creator channel metrics, and conversion lift deltas.
- **Mint Teal** `#0E9F7E` — Positive retention uplift, activation win badges, and launch readiness ring completion fill.
- **Lavender Wash** `#F1EFFF` — Soft tonal bento container fill for strategy callouts and formula strips.
- **Coral Mist** `#FFF1EC` — Warm expressive tonal fill for highlight badges and priority action blocks.
- **Frosted Border** `#D8E1EE` — Crisp 1px structural borders on the 16:9 slide frame, overview thumbnails, and inner tiles.

## Typography
- **Expressive Slide Titles & Display Figures** — Bricolage Grotesque (OFL), weights 600/700/800. Self-host the font files.
- **Slide Points, Labels & Speaker Notes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Slide Counters, K-Factor, CPI & Timers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True 16:9 presentation viewport (`aspect-[16/9] max-w-[1280px]`) centered on desktop with 40px–48px slide interior breathing room and restrained executive text density (max 3–4 concise points per block). On mobile (< 768px), adapts into a crisp zero-overflow scrollable slide card with full touch swipe and bottom presenter bar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp bespoke inline SVG data visuals and geometric tonal washes inside each 16:9 slide: positioning quadrant, dual-surface architecture schematic, interactive multi-stage onboarding funnel, circular viral loop diagram, live compounding K-factor curve, acquisition channel allocation chart, phased milestone timeline, cohort retention decay graph, and circular readiness gauge. Zero external images.

## Shapes
- Border radius: Expressive frosted geometry: 24px on the main 16:9 slide stage frame, 16px on internal tonal bento modules, 999px pill radius on presenter controls, channel presets, and KPI chips. (token: `full`)

## Components
- Presentation Stage Shell, Presenter Chrome & Print Engine (Centered 16:9 stage on desktop (`min-h-screen flex flex-col items-center justify-center p-4 lg:p-8`) with compact floating bottom control pill and unobtrusive top-right brand stamp.)
- Slides 01–03: Executive Cover, Market Gap & Dual-Surface Strategy (Each slide strictly obeys executive 16:9 composition with generous whitespace, clear slide index eyebrow (`01 / OVERVIEW`), bold title, and high-contrast visual anchor.)
- Slides 04–06: Interactive Onboarding Funnel, Viral Loop & Retention Calculator (Balanced 5/7 split layouts inside the 16:9 frame so interactive controls never crowd the SVG charts and stack cleanly on mobile 390px.)
- Slides 07–09: Acquisition Channel Budget Mixer, Creator Waves & Phased Roadmap (Clean 16:9 grid modules with expressive color-coded channel pills (`#4F3DF5`, `#FF5A36`, `#0E9F7E`, `#D97706`) and generous breathing room.)
- Slides 10–12: North-Star Cohorts, Interactive Readiness Checklist & Launch Go (High-contrast 16:9 executive wrap-up compositions with live readiness ring on Slide 11 and centered expressive closing layout on Slide 12.)

## Do's and Don'ts
- Don't: Never mention or depict any real mobile OS, app store, social media, or tech company brand names or logos; use generic or fictional labels such as Mobile App Stores, Mini-Program Channels, and Short-Video Creators.
- Don't: Never display any calendar year, copyright year, or calendar date on any slide, roadmap milestone, speaker note, or footer; use only relative milestones such as T-4 Weeks, Launch Week, Day 1, Day 7, and Day 30.
- Don't: Never write walls of dense paragraph text inside slides; maintain crisp executive 16:9 slide hierarchy with scannable metrics and diagrams.
- Don't: Never omit the required presenter controls (arrow/Space/Home/End keyboard nav, touch swipe, bottom progress bar + counter, G thumbnail grid, N speaker notes + live timer, F fullscreen toggle, and @media print one-16:9-slide-per-page PDF export).
- Don't: Never make Slides 04, 06, 07, or 11 static; all four interactive models (onboarding funnel toggles, viral-loop calculator, budget mixer, and launch readiness checklist) must genuinely compute and update their SVG visuals live.
- Don't: Never fetch external fonts, CDN scripts, images, or backend APIs; run 100% locally with Vite base: './', build.sourcemap: false, and dist/ under 20 MB.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile.
- Don't: Never hide slide content behind opacity: 0 awaiting IntersectionObserver; keep content visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather anywhere in slide content except the optional [CREDIT] footer link, and never mention any competitor product names.

## Motion
- Crisp 240ms horizontal slide-and-fade transition between slides respecting directional navigation (forward/backward) and degrading cleanly to instant swap under prefers-reduced-motion.
- Smooth 200ms SVG curve and bar interpolation inside the Viral-Loop Calculator, Channel Budget Mixer, Onboarding Funnel, and Readiness Gauge.
- Smooth 220ms modal reveal for the G-key 12-Slide Overview Thumbnail Grid and slide-up drawer animation for the N-key Speaker Notes + Live Presentation Timer.
- Fluid 180ms progress bar fill across the bottom presenter rail.

## Imagery
100% crisp bespoke inline SVG data visuals and geometric tonal washes inside each 16:9 slide: positioning quadrant, dual-surface architecture schematic, interactive multi-stage onboarding funnel, circular viral loop diagram, live compounding K-factor curve, acquisition channel allocation chart, phased milestone timeline, cohort retention decay graph, and circular readiness gauge. Zero external images.

## Tone
Energetic, executive, clear, and data-grounded—expressive consumer-brand color blocking balanced with frosted daylight restraint and scannable slide typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-mobile-app-launch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
