---
name: "Interactive 16x9 AI Product Roadmap Deck"
rounded: "full"
colors:
  deep_carbon_obsidian: "#090B0E"
  architectural_panel: "#11151C"
  recessed_grid_surface: "#171C26"
  swiss_signal_vermilion: "#FF4D2E"
  precision_ice_cyan: "#38BDF8"
  verified_emerald: "#10B981"
  pure_swiss_white: "#F8FAFC"
  technical_slate_ink: "#94A3B8"
  swiss_hairline_rule: "#242B38"
typography:
  neo_grotesque_swiss_display_sans_for_slide_headlines_big_kpi_numerals_and_cover_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_neutral_sans_for_concise_slide_points_architecture_specs_and_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  strict_swiss_monospace_for_slide_indices_01_12_quarter_tags_q1_q4_dependency_ids_and_presentation_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Desktop 1440×900 centers an exact 16:9 presentation canvas (up to 1240×698 inside a 100vh stage with slender 44px top/bottom chrome bars so zero page scrolling is needed); mobile 390×844 gracefully switches the active slide into a clean full-width scrollable slide card with 16px outer margins and strictly 0px horizontal overflow."
radius: "Strict Swiss minimal geometry: 8px on the 16:9 presentation frame and overview cards, 6px on interactive modules and buttons, 2px on bar charts and index stripes, 999px only on tiny status pills."
---

# Interactive 16x9 AI Product Roadmap Deck — Design System

## Overview
A 12-slide 16:9 interactive AI product strategy and multi-quarter roadmap presentation deck for [BRAND], presenting [DECK_TITLE] across [HORIZON_SPAN]. Features full keynote controls (keyboard arrows, Space, Home, End, touch swipe, G thumbnail grid, N speaker notes with live timer, F fullscreen, and clean 1-slide-per-page @media print PDF export), plus interactive milestone dependency filtering, a live resource allocation vs impact simulator, a clickable architecture stack, and a segment-switchable customer adoption funnel.

- Audience: Board members, executive leadership teams, enterprise design-partner customers, and product engineering stakeholders reviewing multi-quarter AI strategy.
- Tone: Disciplined, architectural, executive, and evidence-led — International Swiss precision without bloated paragraphs or generic startup buzzwords.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Carbon Obsidian** `#090B0E` — Primary keynote stage and 16:9 slide ground with museum-grade Swiss contrast
- **Architectural Panel** `#11151C` — Elevated slide modules, roadmap track cells, interactive simulator cards, and thumbnail cards
- **Recessed Grid Surface** `#171C26` — Active buttons, interactive funnel stages, speaker notes drawer, and KPI tiles
- **Swiss Signal Vermilion** `#FF4D2E` — Signature Swiss primary accent for slide index bars, critical dependency paths, primary focus states, and risk pips
- **Precision Ice Cyan** `#38BDF8` — Secondary technical accent for projected impact curves, architecture data flows, active filter states, and progress fill
- **Verified Emerald** `#10B981` — Shipped milestone status, passing eval benchmarks, and conversion lift callouts
- **Pure Swiss White** `#F8FAFC` — Crisp slide headlines, primary data figures, and Swiss typographic anchors (WCAG AAA)
- **Technical Slate Ink** `#94A3B8` — Supporting slide bullets, axis labels, and metadata captions (WCAG AA compliant)
- **Swiss Hairline Rule** `#242B38` — 1px modular grid rules, table dividers, and 16:9 slide frame border

## Typography
- **Neo-grotesque Swiss display sans for slide headlines, big KPI numerals, and cover title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Clean neutral sans for concise slide points, architecture specs, and speaker notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Strict Swiss monospace for slide indices (01 / 12), quarter tags (Q1–Q4), dependency IDs, and presentation timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop 1440×900 centers an exact 16:9 presentation canvas (up to 1240×698 inside a 100vh stage with slender 44px top/bottom chrome bars so zero page scrolling is needed); mobile 390×844 gracefully switches the active slide into a clean full-width scrollable slide card with 16px outer margins and strictly 0px horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn Swiss inline SVG diagrams (neural-mesh horizon schematic, 2x2 positioning quadrant, dependency roadmap edges, 4-layer architecture stack, dynamic impact curve, 5-stage adoption funnel, benchmark bars, defensibility flywheel) and Lucide icons. Zero external images or CDN requests.

## Shapes
- Border radius: Strict Swiss minimal geometry: 8px on the 16:9 presentation frame and overview cards, 6px on interactive modules and buttons, 2px on bar charts and index stripes, 999px only on tiny status pills. (token: `full`)

## Components
- Keynote Frame, Top Bar & Bottom Progress Rail (Fixed 100dvh flex-column deck shell on desktop centering the 16:9 stage with 0px overflow; clean responsive layout on 390px mobile with accessible >=44px tap targets.)
- Slides 01–04: Cover, Traction KPIs, Market Inflection & Three-Horizon Vision (Each slide strictly respects the 16:9 Swiss 12-column grid with disciplined negative space, subtle coordinate hairline rules (#242B38), and restrained text density (never paragraphs).)
- Slide 05: Interactive Multi-Quarter Milestone & Dependency Roadmap (16:9 Swiss matrix with top filter bar, 4-column x 4-row milestone grid overlaid with responsive SVG dependency connectors, and a compact bottom detail bar; scrolls cleanly or stacks neatly on 390px mobile without horizontal page overflow.)
- Slide 06: Clickable AI Platform Architecture Stack (7/5 Swiss architectural split inside the 16:9 canvas.)
- Slide 07: Live Resource Allocation vs Impact Simulator (5/7 Swiss executive split inside the 16:9 slide frame; stacks cleanly on mobile.)
- Slide 08: Interactive Customer Adoption & Expansion Funnel (7/5 Swiss split with top cohort pills inside the 16:9 canvas.)

## Do's and Don'ts
- Don't: STRICTLY ZERO calendar years (no 2024, 2025, 2026, 2027, etc.) and ZERO calendar dates anywhere in the UI, slides, speaker notes, or footer — use Quarter 1–Quarter 4 (Q1–Q4) and Horizon 1–Horizon 3 (H1–H3) exclusively.
- Don't: No real AI lab, LLM vendor, or SaaS competitor names, trademarks, or logos anywhere; use only [BRAND] and invented fictional presenter and system names.
- Don't: No backend, API endpoints, analytics, or external requests — all interactive roadmap filters, resource sliders, funnel cohorts, timers, and print export run strictly client-side.
- Don't: No external CDN links, Google Fonts <link> tags, external slide libraries, or stock photography.
- Don't: No source maps in production build (build.sourcemap: false), keep Vite base: './', and keep dist/ well under 20 MB.
- Don't: Never hide slides or sections via clip-path or broken IntersectionObserver opacity: 0; the active slide must always render immediately at full contrast.
- Don't: Guarantee 0px horizontal overflow at both 1440×900 desktop (fitting the complete 16:9 slide cleanly above the fold) and 390×844 mobile viewports.
- Don't: Never mention VibeFather anywhere in site copy except the optional [CREDIT] link on the final slide/footer, and never name any competitor.

## Motion
- Crisp directional slide cross-fade and subtle 14px horizontal shift (220ms cubic-bezier(0.22, 1, 0.36, 1)) when advancing forward or backward
- Animated SVG dependency connector highlighting on Slide 05 when clicking any roadmap milestone node
- Smooth real-time SVG curve interpolation (200ms) on Slide 07 as Resource Allocation sliders move
- Clean modal reveal (180ms) for the G-key 12-slide thumbnail overview grid and N-key speaker notes drawer
- Respect prefers-reduced-motion: switch slides instantaneously with zero translation or pulse animations

## Imagery
100% crisp code-drawn Swiss inline SVG diagrams (neural-mesh horizon schematic, 2x2 positioning quadrant, dependency roadmap edges, 4-layer architecture stack, dynamic impact curve, 5-stage adoption funnel, benchmark bars, defensibility flywheel) and Lucide icons. Zero external images or CDN requests.

## Tone
Disciplined, architectural, executive, and evidence-led — International Swiss precision without bloated paragraphs or generic startup buzzwords.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-ai-product-roadmap-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
