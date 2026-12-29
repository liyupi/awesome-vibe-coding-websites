---
name: "Enterprise Annual Product Keynote Deck"
rounded: "none"
colors:
  alabaster_paper: "#F4F4F0"
  monolith_void: "#0B0C0E"
  concrete_cell: "#E7E7E0"
  charcoal_panel: "#15171C"
  grid_hairline: "#CECEC6"
  signal_vermilion: "#FF3B1F"
  cobalt_telemetry: "#0052FF"
  carbon_slate: "#4B4F57"
typography:
  oversized_keynote_headlines_and_hero_kpi_numerals: { family: "Archivo", weights: [600, 700, 800] }
  executive_subheads_concise_bullet_callouts_and_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_counters_live_timer_architecture_specs_and_cli_snippets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Strict Swiss monolith grid inside a centered 16:9 stage (`max-w-[1320px] aspect-[16/9]` on desktop, cleanly scaling with `p-6 sm:p-10 lg:p-12` slide padding and 1px hairline cell borders); on narrow mobile viewports (`<768px`), the active slide adapts cleanly into a full-width scrollable architectural card with zero horizontal overflow."
radius: "Sharp architectural geometry: `0px`–`4px` (`rounded-sm`) primary slide grid cells and diagram containers, `6px` (`rounded-md`) interactive control pills, and `9999px` status dots."
---

# Enterprise Annual Product Keynote Deck — Design System

## Overview
Build a 12-slide 16:9 interactive enterprise product keynote presentation for [BRAND] unveiling [RELEASE_NAME] in a Stark Monolith Grid aesthetic. Include full keyboard/swipe/click navigation, bottom progress bar + slide counter, G thumbnail overview grid, N speaker notes with a live presentation timer, F fullscreen toggle, crisp 16:9 @media print PDF export, and two genuinely interactive slides (a clickable distributed architecture topology with failover toggle and a live ROI & compute-scale slider model).

- Audience: Technical founders, CTOs, enterprise architects, and B2B product leaders presenting annual platform launches, board updates, or customer keynotes directly from a browser or exported PDF.
- Tone: Architectural, crisp, confident, and Swiss-editorial — zero marketing fluff, restrained copy density, and decisive engineering telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Paper** `#F4F4F0` — Primary light presentation slide surface designed for screen clarity and crisp PDF printing
- **Monolith Void** `#0B0C0E` — Outer presentation stage surround, high-impact dark chapter slides (01, 04, 08, 12), and primary ink on light slides
- **Concrete Cell** `#E7E7E0` — Subtle recessed technical panels, benchmark tracks, and interactive slider wells on light slides
- **Charcoal Panel** `#15171C` — Elevated grid modules and diagram containers on dark chapter slides
- **Grid Hairline** `#CECEC6` — Precision 1px Swiss architectural dividers on light slides (paired with #262A33 on dark slides)
- **Signal Vermilion** `#FF3B1F` — High-authority primary accent for chapter numbers, progress bar, ROI highlight curves, and active failover signal paths
- **Cobalt Telemetry** `#0052FF` — Secondary engineering accent for selected architecture nodes, baseline benchmark bars, and interactive focus outlines
- **Carbon Slate** `#4B4F57` — Secondary technical annotations, axis labels, and captions on light slides (WCAG AA contrast)

## Typography
- **Oversized keynote headlines and hero KPI numerals** — Archivo (OFL), weights 600/700/800. Self-host the font files.
- **Executive subheads, concise bullet callouts, and speaker notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Slide counters, live timer, architecture specs, and CLI snippets** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict Swiss monolith grid inside a centered 16:9 stage (`max-w-[1320px] aspect-[16/9]` on desktop, cleanly scaling with `p-6 sm:p-10 lg:p-12` slide padding and 1px hairline cell borders); on narrow mobile viewports (`<768px`), the active slide adapts cleanly into a full-width scrollable architectural card with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural architectural SVG graphics and data visualizations: precision coordinate lattice on Slide 01, minimalist KPI sparklines on Slide 02, latency stack bar diagram on Slide 03, geometric pillar glyphs on Slide 04, interactive 6-node clickable topology diagram on Slide 05, comparative benchmark SVG bars on Slide 06, live multi-bar ROI chart on Slide 07, and concentric zero-trust security rings on Slide 08. Zero external image URLs.

## Shapes
- Border radius: Sharp architectural geometry: `0px`–`4px` (`rounded-sm`) primary slide grid cells and diagram containers, `6px` (`rounded-md`) interactive control pills, and `9999px` status dots. (token: `none`)

## Components
- Presentation Stage Chrome, Hotkey Controls, Overview Grid (G) & Speaker Notes (N) (Fixed full-viewport presenter layout (`min-h-screen flex flex-col justify-between bg-[#0B0C0E]`) centering the crisp 16:9 slide viewport (`aspect-[16/9]` on desktop/tablet, fluid adaptive container on mobile 390px with zero horizontal scroll). A hidden-on-screen, visible-in-print container renders all 12 slides at exact 16:9 page proportions for `@media print`.)
- Slides 01–04: Opening Thesis, Scale KPIs, Bottleneck Contrast & Platform Pillars (Each slide strictly obeys a 12-column Swiss hairline grid with generous breathing room, restrained text density (max 35–55 words per slide), and unmistakable visual hierarchy.)
- Slide 05: Interactive Distributed Architecture Topology (Interactive Slide #1) (7/5 split grid inside the 16:9 slide frame on desktop, stacking cleanly to diagram-above-inspector on mobile `<768px`. All node targets are keyboard-focusable buttons with crisp focus rings.)
- Slides 06–07: Workload Benchmarks & Live Enterprise ROI Scale Simulator (Interactive Slide #2) (Slide 06 uses top tab bar + full-width precision SVG comparison chart + 3 bottom footnote callouts. Slide 07 uses a balanced 5/7 split grid on desktop and vertical stack on mobile.)
- Slides 08–12: Zero-Trust Security, Customer Cases, Rollout CLI, Horizon & Closing CTA (Consistent 12-column hairline grid across every slide; Slide 12 centers high-impact executive closing typography with crisp 3-column pilot strip at bottom.)

## Do's and Don'ts
- Don't: Never put real enterprise cloud, developer tool, SaaS, or hardware brand names or customer logos anywhere in slides, charts, or speaker notes.
- Don't: Never include calendar years or dated event stamps anywhere in slide titles, roadmap horizons, or footnotes; use phase labels like Phase 01–03.
- Don't: Never cram paragraphs or dense walls of text into a 16:9 slide; keep copy executive, scannable, and anchored by numbers and diagrams.
- Don't: Never break browser PDF printing: ensure @media print hides presenter chrome and prints all 12 slides cleanly one 16:9 slide per page.
- Don't: Never load external images, fonts, or third-party scripts; bundle all Fontsource fonts and SVG diagrams locally.
- Don't: Never use bare relative links like href='./' or href='/'; use button handlers or hash anchors.
- Don't: Never emit source maps (`build.sourcemap: false`) and never leave slides invisible behind IntersectionObserver opacity:0 traps.
- Don't: Never mention VibeFather inside slide copy except in the optional subtle [CREDIT] closing line, and never reference any competing template platform.

## Motion
- Crisp 240ms cubic-bezier(0.22, 1, 0.36, 1) directional slide transitions (subtle 18px horizontal translate + opacity fade) with instant switching under prefers-reduced-motion.
- Animated SVG data-packet pulse along active edges of Slide 05's distributed architecture topology, switching paths live when Failover Simulation is toggled.
- Smooth 220ms SVG bar-width and chart-path interpolation on Slide 06 benchmark tabs and Slide 07 live ROI sliders.
- Fast 180ms modal reveal for the G-key 12-slide thumbnail overview grid and N-key collapsible bottom/side speaker notes drawer.

## Imagery
100% procedural architectural SVG graphics and data visualizations: precision coordinate lattice on Slide 01, minimalist KPI sparklines on Slide 02, latency stack bar diagram on Slide 03, geometric pillar glyphs on Slide 04, interactive 6-node clickable topology diagram on Slide 05, comparative benchmark SVG bars on Slide 06, live multi-bar ROI chart on Slide 07, and concentric zero-trust security rings on Slide 08. Zero external image URLs.

## Tone
Architectural, crisp, confident, and Swiss-editorial — zero marketing fluff, restrained copy density, and decisive engineering telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/enterprise-annual-product-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
