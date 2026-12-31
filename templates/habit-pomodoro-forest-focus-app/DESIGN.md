---
name: "Habit Pomodoro Botanical Focus App"
rounded: "full"
colors:
  warm_rag_paper: "#F5EFE4"
  sunlit_linen: "#FCF8F0"
  herbarium_sand: "#E8DEC9"
  deep_conservatory_ink: "#16261E"
  moss_slate: "#4A5E53"
  botanical_emerald: "#1B5E42"
  kiln_terracotta: "#C85A32"
  sunbeam_amber: "#D99B2B"
  dew_glass_teal: "#3D7E8A"
typography:
  display_headings_species_titles_and_conservatory_mottos: { family: "Fraunces", weights: [500, 600, 700] }
  body_copy_navigation_tabs_buttons_tags_and_field_journal_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_digits_circular_dial_markers_streak_counts_and_duration_readouts_tabular_nums: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "8px baseline grid. Desktop left rail 240px wide (80px icon rail on 768–1199px tablets); main content workspace uses generous 24px–32px padding on desktop and 16px horizontal padding on mobile with 84px bottom safe-area clearance above the fixed mobile bottom tab bar. Cards have 20px–24px internal padding and 16px–20px grid gutters."
radius: "Tactile architectural warmth: 24px for the main conservatory arch stage and hero cards, 18px for secondary control cards and drawers, 9999px pills for species selectors, focus tag chips, sound toggles, and primary action buttons, and 12px for streak tiles and inputs."
---

# Habit Pomodoro Botanical Focus App — Design System

## Overview
Build [BRAND], a tactile botanical Pomodoro focus timer and isometric conservatory habit web app. Users select one of four procedural botanical species, turn a physical-feeling circular focus dial from 15 to 90 minutes, listen to synthesized Web Audio greenhouse rain and wind chimes, watch their plant sprout and mature in real time, harvest matured plants onto an isometric conservatory terrace, track dateless rolling streaks and tag balance, and export a crisp shareable focus garden card as a high-DPI PNG.

- Audience: Students, indie makers, writers, designers, and deep-work practitioners looking for a serene, tactile daily focus companion across phone, tablet, and desktop.
- Tone: Warm, botanical, grounded, unhurried, and tactile — like pressed cotton herbarium paper, glazed kiln terracotta, and morning light through conservatory glass.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Rag Paper** `#F5EFE4` — Primary full-viewport canvas background with subtle SVG paper grain texture
- **Sunlit Linen** `#FCF8F0` — Elevated surface for conservatory stage, tactile cards, drawers, and bottom tab bar
- **Herbarium Sand** `#E8DEC9` — Secondary recessed wells, circular dial track, segmented controls, and subtle hairline borders (#D9CCB4)
- **Deep Conservatory Ink** `#16261E` — Primary headings, timer digits, and high-contrast body text (WCAG AAA on Warm Rag Paper)
- **Moss Slate** `#4A5E53` — Secondary labels, botanical notes, axis captions, and inactive tab icons
- **Botanical Emerald** `#1B5E42` — Primary strong brand color: active foliage canopy, primary Start Focus button, active tab indicator, and progress arcs
- **Kiln Terracotta** `#C85A32` — Second strong hero color: glazed ceramic planters, draggable dial knob highlight, streak flame badge, and harvest CTA accents
- **Sunbeam Amber** `#D99B2B` — Ginkgo autumn glow, milestone completion halo, and warm sun-dapple highlights
- **Dew Glass Teal** `#3D7E8A` — Rain soundscape meter, water mist accents, and celadon bonsai ceramic glaze

## Typography
- **Display headings, species titles, and conservatory mottos** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, navigation tabs, buttons, tags, and field journal notes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown digits, circular dial markers, streak counts, and duration readouts (tabular-nums)** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: 8px baseline grid. Desktop left rail 240px wide (80px icon rail on 768–1199px tablets); main content workspace uses generous 24px–32px padding on desktop and 16px horizontal padding on mobile with 84px bottom safe-area clearance above the fixed mobile bottom tab bar. Cards have 20px–24px internal padding and 16px–20px grid gutters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn botanical SVG and HTML5 Canvas illustration paired with Lucide outline icons — zero external bitmaps or stock photos. The conservatory hero renders a warm-lit arched botanical vignette with soft paper grain, terracotta pot shading, layered vector foliage with midrib veining, and subtle sunbeam shafts. The Isometric Conservatory renders a crisp 2:1 axonometric terracotta-and-oak greenhouse floor with cast foliage shadows and individually scaled procedural specimens.

## Shapes
- Border radius: Tactile architectural warmth: 24px for the main conservatory arch stage and hero cards, 18px for secondary control cards and drawers, 9999px pills for species selectors, focus tag chips, sound toggles, and primary action buttons, and 12px for streak tiles and inputs. (token: `full`)

## Components
- Adaptive App Shell (Left Rail on Desktop/Tablet, Top Bar + Bottom Tab Bar on Mobile) (Full-viewport CSS grid/flex shell (`min-h-screen w-full bg-[#F5EFE4]`) with zero horizontal overflow at 390px and 1440px. Desktop uses `grid-cols-[240px_1fr]`; mobile stacks sticky header, scrollable main workspace (`pb-24`), and fixed bottom tab bar (`h-[68px]`).)
- Hero Conservatory Botanical Stage & Tactile Circular Focus Dial (Left 7 columns of a balanced 12-column desktop split workspace (centered full-width focal card on mobile, fitting cleanly above the fold on 1440×900 and 390×844 without vertical crowding).)
- Tactile Session Control Deck (Species Picker, Focus Tag, Web Audio Ambience & Intention) (Vertical stack with 16px gaps in the right column on desktop; on mobile (<768px), compact horizontal species strip + quick chips below the timer with expandable tactile bottom sheets for the Ambience Mixer and Tag Editor.)
- Conservatory Header & Filter Bar (Responsive top header row with stats badges on the right and horizontally scrollable filter pills on mobile.)
- Interactive Isometric Greenhouse Terrace & Specimen Inspector Drawer (Split layout on desktop (70% isometric terrace stage, 30% specimen inspector card showing the selected specimen by default so there is never an empty right panel); full-width responsive isometric stage with touch-friendly zoom/pan-free SVG scaling + bottom sheet drawer on mobile.)
- Top KPI Ribbon & Editable Daily Goal Control (4-column grid on desktop, 2×2 compact grid on mobile with 14px gaps.)

## Do's and Don'ts
- Don't: Never draw a fake smartphone mockup, device bezel, notch, status bar, or desktop phone frame around the app — the viewport itself is the responsive application.
- Don't: Never display hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar dates (such as Jan 14 or Oct 20) anywhere in the UI, heatmap, journal, or exported garden card; use relative cycle labels like Today, Yesterday, 2 days ago, Mon–Sun, and Wk 1–Wk 8.
- Don't: Never mention or imitate any real focus timer app brand, mascot, coin economy, or trademark; use [BRAND] and original botanical copy exclusively.
- Don't: Never load external audio files (.mp3/.wav), external CDN fonts, external scripts, or stock photography; synthesize all focus ambience and UI sound feedback purely in browser Web Audio API after user interaction.
- Don't: Never start Web Audio playback automatically on page load before a user gesture or allow uncaught AudioContext console errors.
- Don't: Never leave the first screen, conservatory, rhythm view, or journal empty on initial load — pre-populate rich fictional data in src/content.ts and persist mutations to localStorage.
- Don't: Never use backend servers, API calls, authentication walls, or source maps (`build.sourcemap: false`, Vite `base: './'`).
- Don't: Never cause horizontal overflow at 390×844 mobile or 1440×900 desktop, and never shrink mobile bottom tab targets below 44px height.
- Don't: Never hide elements with clip-path or opacity 0 waiting on IntersectionObserver triggers; all content must remain visible by default and respect prefers-reduced-motion.
- Don't: List all third-party packages and fonts with their licenses in ASSETS.md at the project root.

## Motion
- Physical spring detents (cubic-bezier(0.22, 1, 0.36, 1), 260ms) on circular dial drag release, tab pill morphing, and bottom sheet entrance.
- Continuous procedural botanical animation: gentle sinusoidal leaf sway and sunlit dust-mote drift during active sessions, plus smooth multi-stage growth interpolation from seedling (0%) through sprout (25%), lush canopy (65%), and full bloom glow (100%).
- Pressed tactile micro-detent on primary buttons (1px downward translate and softened layered paper shadow on active press).
- Respect prefers-reduced-motion: disable continuous leaf sway, drifting particles, and spring overshoot while preserving crisp instant state transitions and stage progression.

## Imagery
100% procedural code-drawn botanical SVG and HTML5 Canvas illustration paired with Lucide outline icons — zero external bitmaps or stock photos. The conservatory hero renders a warm-lit arched botanical vignette with soft paper grain, terracotta pot shading, layered vector foliage with midrib veining, and subtle sunbeam shafts. The Isometric Conservatory renders a crisp 2:1 axonometric terracotta-and-oak greenhouse floor with cast foliage shadows and individually scaled procedural specimens.

## Tone
Warm, botanical, grounded, unhurried, and tactile — like pressed cotton herbarium paper, glazed kiln terracotta, and morning light through conservatory glass.

---
— Prompt by VibeFather · https://vibefather.ai/t/habit-pomodoro-botanical-focus-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
