---
name: "Product Design Case Study Keynote Deck"
rounded: "none"
colors:
  stark_alabaster_sheet: "#F7F6F2"
  archival_rag_surface: "#ECEAE2"
  jet_monolith_ink: "#0B0C0E"
  editorial_graphite: "#52555C"
  vivid_cobalt_system: "#1E4BFF"
  signal_friction_vermilion: "#D92D20"
  validated_lift_emerald: "#12805C"
  monolith_hairline_grid: "#D4D1C7"
typography:
  swiss_display_slide_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_body_diagram_labels: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_tokens_metrics_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered 16:9 presentation stage (max-w-[1280px] aspect-[16/9] on desktop inside a clean #ECEAE2 gallery mat with hairline #D4D1C7 frame, expanding seamlessly in fullscreen) with strict 12-column Swiss modular grid, generous breathing room, restrained text density per slide, and adaptive vertical flow on 390px mobile."
radius: "Strict Swiss monolith discipline: 0px to 2px sharp edges on slide frames, datum grids, and wireframe cards; 4px max on interactive buttons and pills; 9999px reserved only for small status dots and radio indicators."
---

# Product Design Case Study Keynote Deck — Design System

## Overview
Build a 12-slide 16:9 interactive senior product designer portfolio review and UX case study keynote presentation for [BRAND], presented by [DESIGNER_NAME] ([DESIGNER_ROLE]). Featuring museum-grade Swiss editorial precision on stark alabaster and jet black with vivid cobalt accents, the deck includes full keyboard and touch navigation, a slide-overview grid (G), a live presenter notes drawer with talk timer (N), fullscreen toggle (F), print-to-PDF stylesheet, and four interactive critique slides: Before/After redesign toggle, live usability funnel lift chart, design token specimen board, and playable micro-interaction sandbox.

- Audience: Senior, staff, and principal product designers presenting UX case studies during hiring panel reviews, design critiques, and stakeholder executive readouts.
- Tone: Editorial, analytical, disciplined, and candid: museum exhibition placard clarity backed by concrete usability metrics and senior product trade-offs.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Stark Alabaster Sheet** `#F7F6F2` — Primary 16:9 slide canvas, print surface, and editorial negative space
- **Archival Rag Surface** `#ECEAE2` — Secondary wireframe frames, presenter chrome bar, and slide grid cards
- **Jet Monolith Ink** `#0B0C0E` — Primary Swiss headlines, active solid dark contrast slide (Slide 10), and sharp datum rules
- **Editorial Graphite** `#52555C` — Analytical body copy, research quotes, chart axis ticks, and presenter metadata
- **Vivid Cobalt System** `#1E4BFF` — Primary interactive system accent for redesigned flows, active chart bars, progress bar, and token focus
- **Signal Friction Vermilion** `#D92D20` — Legacy UX pain-point markers, usability drop-off highlights, and failure annotations
- **Validated Lift Emerald** `#12805C` — Positive conversion lift callouts, WCAG AAA contrast badges, and preflight pass states
- **Monolith Hairline Grid** `#D4D1C7` — Crisp 1px architectural grid lines dividing slide columns, tables, and chrome controls

## Typography
- **Swiss Display Slide Headlines** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Editorial Body & Diagram Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Slide Indices, Tokens, Metrics & Timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered 16:9 presentation stage (max-w-[1280px] aspect-[16/9] on desktop inside a clean #ECEAE2 gallery mat with hairline #D4D1C7 frame, expanding seamlessly in fullscreen) with strict 12-column Swiss modular grid, generous breathing room, restrained text density per slide, and adaptive vertical flow on 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Swiss editorial diagrams and UI wireframes: crisp inline SVG crop-mark emblem, clickable architecture map, live interactive Before/After UI flow frames, animated SVG funnel lift charts, interactive design token cards, and Lucide icons. Zero external images.

## Shapes
- Border radius: Strict Swiss monolith discipline: 0px to 2px sharp edges on slide frames, datum grids, and wireframe cards; 4px max on interactive buttons and pills; 9999px reserved only for small status dots and radio indicators. (token: `none`)

## Components
- Presentation Deck Shell, Keyboard Engine & Chrome Bar (Full-height flex viewport shell centering the framed 16:9 slide stage on desktop (1440x900 zero scrollbars needed); on 390px mobile renders a clean full-width responsive slide card above a compact non-overflowing bottom control bar.)
- Slides 01–04: Cover, Impact Scorecard, Legacy Problem & Research (Strict 12-column Swiss modular grid framed with 1px #D4D1C7 structural rules; scannable hierarchy with max 3–4 focal points per slide.)
- Slides 05–06: Clickable Architecture Map & Interactive Before/After Redesign (12-column interactive slide workspace with header toggle strip and framed diagram/prototype viewport adapting cleanly to stacked layout on 390px mobile.)
- Slides 07–08: Live Usability Funnel Lift Chart & Interactive Token Specimen Board (Left 8-column interactive chart/specimen canvas paired with right 4-column analytical readout panel separated by 1px #D4D1C7 rule.)
- Slides 09–12: Micro-Interaction Sandbox, Dark Engineering Handoff, Trade-offs & Closing (Consistent 12-column Swiss slide frames with dedicated dark monolith contrast on Slide 10; all interactive controls remain touch-friendly (>=40px targets) on mobile.)
- Slide Overview Thumbnail Grid (G), Presenter Notes Drawer (N) & Print-to-PDF Layer (3x4 / 4x3 responsive grid modal for G overview (1–2 columns on mobile); 380px docked right panel (or compact bottom sheet on mobile) for N presenter notes.)

## Do's and Don'ts
- Don't: Do not mention any real-world design tools, software suites, hardware makers, or commercial brand names anywhere on the slides; use only fictional [BRAND] and [DESIGNER_NAME].
- Don't: Do not display any calendar years, interview dates, copyright years, or dated milestones anywhere on any slide or chrome bar; use sprint durations (14-Week Ship, 42 Sessions) instead.
- Don't: Do not load any external CDN fonts, scripts, or images; everything must bundle locally with zero outbound network requests.
- Don't: Do not overcrowd any slide with walls of prose or clip content off-screen; enforce scannable Swiss visual density and ensure zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.
- Don't: Do not omit keyboard navigation (ArrowLeft/Right, Space, Home, End, G, N, F, Escape) or the dedicated @media print 16:9 PDF stylesheet.
- Don't: Do not emit source maps or make backend API calls; build static files to dist/ with Vite base: './' and zero console errors.
- Don't: Do not mention VibeFather anywhere on the slides except the optional [CREDIT] note on the closing plate, and never mention any competitor names.

## Motion
- Crisp 240ms directional horizontal slide crossfade-translate on slide change, respecting prefers-reduced-motion with instant cut.
- Smooth 260ms SVG bar height and metric delta animation when switching usability funnel cohorts on Slide 07.
- Selectable live spring/snappy/reduced-motion easing demonstration on Slide 09 micro-interaction sandbox.
- 220ms fade-scale reveal for the G slide-overview grid overlay and slide-up/slide-in transition for the N presenter notes drawer.

## Imagery
100% code-drawn Swiss editorial diagrams and UI wireframes: crisp inline SVG crop-mark emblem, clickable architecture map, live interactive Before/After UI flow frames, animated SVG funnel lift charts, interactive design token cards, and Lucide icons. Zero external images.

## Tone
Editorial, analytical, disciplined, and candid: museum exhibition placard clarity backed by concrete usability metrics and senior product trade-offs.

---
— Prompt by VibeFather · https://vibefather.ai/t/product-design-case-study-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
