---
name: "Q1 Company Kickoff All-Hands Deck"
rounded: "full"
colors:
  warm_obsidian: "#0B0D11"
  architectural_graphite: "#131720"
  slate_hairline: "#242B38"
  alabaster_ink: "#F4F1EA"
  muted_titanium: "#97A0B0"
  champagne_gold: "#D9B36C"
  luminous_amber: "#F3D9A0"
  signal_emerald: "#32D59B"
  glacial_cobalt: "#5A96FF"
  terracotta_alert: "#E06D53"
typography:
  display_headings_monumental_kpi_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_slide_descriptions_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_tabular_metrics_coordinates_shortcut_keys: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Strict 12-column Swiss modular grid inside a centered 16:9 presentation stage (max-width 1360px, aspect-ratio 16/9 on desktop >= 1024px) with generous 40px–56px stage padding, 20px–24px module gutters, and disciplined breathing room so every slide stays crisp and scannable with zero vertical clipping. Below 1024px, slides adapt cleanly into scrollable stacked Swiss cards with 16px–20px outer padding and >= 44px touch targets."
radius: "Architectural Swiss precision: 2px–4px crisp micro-radius on structural cards, tables, and chart containers; 9999px pill radius reserved strictly for compact status badges, filter chips, and custom slider thumbs."
---

# Q1 Company Kickoff All-Hands Deck — Design System

## Overview
Build a 12-slide 16:9 interactive corporate Q1 Kickoff and Annual All-Hands presentation deck for [BRAND], a fictional enterprise infrastructure software company. Styled with Swiss typographic precision on warm obsidian surfaces with champagne-gold, signal-emerald, and glacial-cobalt data accents, the deck delivers scannable executive visuals, a clickable org-architecture topology, a filterable Q1–Q4 roadmap, an interactive KPI and headcount scenario slider sandbox, a full presenter toolkit (keyboard/touch navigation, G thumbnail grid, N speaker notes with live timer, F fullscreen), and a dedicated 1-slide-per-page @media print PDF export. All content lives in a single src/content.ts file, with zero hardcoded calendar years or fixed dates.

- Audience: Founders, CEOs, COOs, VPs, and department leads presenting company strategy, annual highlights, org updates, and quarterly operating goals to the entire organization.
- Tone: Executive, architectural, crisp, candid, and data-grounded — zero buzzword fluff, restrained text density, high visual authority.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian** `#0B0D11` — Primary 16:9 slide stage background and dark executive canvas.
- **Architectural Graphite** `#131720` — Elevated Swiss bento modules, data panels, thumbnail cards, and speaker notes drawer.
- **Slate Hairline** `#242B38` — 1px Swiss structural grid dividers, chart gridlines, and subtle card borders.
- **Alabaster Ink** `#F4F1EA` — Primary headlines, display KPI figures, and high-contrast body copy.
- **Muted Titanium** `#97A0B0` — Secondary captions, axis labels, slide metadata, and keyboard shortcut hints.
- **Champagne Gold** `#D9B36C` — Signature executive accent for hero data highlights, active tabs, progress rail, and primary chart trajectories.
- **Luminous Amber** `#F3D9A0` — Bright champagne highlight for focused slider thumbs, active vertices, and hover states.
- **Signal Emerald** `#32D59B` — Positive growth deltas, healthy Rule-of-40 badges, uptime benchmarks, and target achievement indicators.
- **Glacial Cobalt** `#5A96FF` — Secondary chart comparison series, org topology connectors, and platform tier accents.
- **Terracotta Alert** `#E06D53` — Operating risk severity tags, margin floor thresholds, and guardrail warning states.

## Typography
- **Display headings & monumental KPI numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, slide descriptions & speaker notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Slide indices, tabular metrics, coordinates & shortcut keys** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 12-column Swiss modular grid inside a centered 16:9 presentation stage (max-width 1360px, aspect-ratio 16/9 on desktop >= 1024px) with generous 40px–56px stage padding, 20px–24px module gutters, and disciplined breathing room so every slide stays crisp and scannable with zero vertical clipping. Below 1024px, slides adapt cleanly into scrollable stacked Swiss cards with 16px–20px outer padding and >= 44px touch targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Swiss precision SVG visuals, geometric coordinate reticles, interactive charts, clickable org topology diagrams, and tabular data grids on dark obsidian surfaces. Zero external stock photos, zero third-party chart libraries, and zero clip-art illustrations.

## Shapes
- Border radius: Architectural Swiss precision: 2px–4px crisp micro-radius on structural cards, tables, and chart containers; 9999px pill radius reserved strictly for compact status badges, filter chips, and custom slider thumbs. (token: `full`)

## Components
- Presenter Shell, Progress Rail & Overlays (Full-viewport warm obsidian shell (#0B0D11) with subtle 1px architectural hairline grid backdrop; centered 16:9 stage container on desktop (>=1024px) cleanly sized inside top/bottom 44px chrome bars so the entire slide fits above the fold at 1440x900 with zero scrollbars. Separate print-only DOM container renders all 12 slides stacked at 16:9 when @media print is active.)
- Slide 01 — Cover & Executive Signal (12-column Swiss asymmetric split: left 7 columns hold disciplined typographic hierarchy aligned to a crisp left hairline rule; right 5 columns house the bespoke full-height geometric SVG coordinate telemetry composition framed by subtle crosshair registration marks.)
- Slide 02 — Prior Cycle Highlights (Year Recap) (Two-tier Swiss bento: 4 equal metric tiles on top separated by 1px #242B38 rules; lower 12-column split with 8 columns for the interactive toggleable SVG chart card and 4 columns for crisp quarterly inflection callouts.)
- Slide 03 — Customer Milestones & Proof (Asymmetric 7/5 Swiss split with hairline-bordered expansion cards stacked cleanly on the left and a high-contrast dark graphite regional telemetry module on the right.)
- Slide 04 — Market Inflection & Strategic Thesis (5/7 Swiss editorial split with clean contrast rows on the left and a calibrated SVG coordinate matrix with subtle quadrant crosshairs on the right.)
- Slide 05 — Org Architecture Upgrade (7/5 interactive diagram-to-inspector Swiss layout with generous negative space around SVG topology nodes so labels stay sharp at all sizes.)

## Do's and Don'ts
- Don't: Never hardcode any four-digit calendar year or fixed calendar month-and-day date anywhere in slide titles, charts, roadmaps, speaker notes, or metadata; keep all horizons strictly evergreen (Q1–Q4, Prior Cycle, Week 1–4, Day 1–30).
- Don't: Never reference any real company names, trademarks, commercial hardware silhouettes, or external stock photography.
- Don't: Never load fonts, icons, scripts, or analytics from any external CDN (no fonts.googleapis.com, unpkg, or jsdelivr); self-host all Fontsource packages locally.
- Don't: Never include a backend, API calls, database, auth flow, or forms submitting to remote endpoints; persist interactive KPI slider state purely in localStorage.
- Don't: Never ship source maps or copy src/ into dist/; configure Vite with base: './' and build.sourcemap: false.
- Don't: Never write walls of text on slides or allow slide content to overflow or clip vertically at 1440x900 desktop or overflow horizontally at 390x844 mobile.
- Don't: Never omit required presenter controls: keyboard navigation (ArrowLeft, ArrowRight, Space, Home, End), touch swipe, bottom progress bar + slide counter, G thumbnail overview grid, N speaker notes + live timer, F fullscreen toggle, or the dedicated @media print 1-slide-per-page 16:9 PDF export stylesheet.
- Don't: Never hide elements with clip-path or opacity: 0 waiting for an IntersectionObserver trigger; active slide content must be immediately visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather inside the presentation copy except in the optional [CREDIT] attribution on the closing slide.

## Motion
- Slide transition: crisp 260ms cubic-bezier(0.22, 1, 0.36, 1) subtle directional opacity + 14px horizontal translate (disabled instantly under prefers-reduced-motion).
- Data chart reveals: smooth 420ms SVG bar height / path stroke transitions whenever users switch chart views, filter roadmap tracks, select org pods, or drag KPI scenario sliders.
- Tactile presenter controls: 140ms hover border illumination in #D9B36C and subtle 0.98 press scale on toolbar buttons, preset pills, and org topology nodes.
- Cover ambient telemetry reticle: slow, low-amplitude 24s continuous orbital rotation on the outer SVG coordinate ring (paused cleanly under prefers-reduced-motion).

## Imagery
100% code-drawn Swiss precision SVG visuals, geometric coordinate reticles, interactive charts, clickable org topology diagrams, and tabular data grids on dark obsidian surfaces. Zero external stock photos, zero third-party chart libraries, and zero clip-art illustrations.

## Tone
Executive, architectural, crisp, candid, and data-grounded — zero buzzword fluff, restrained text density, high visual authority.

---
— Prompt by VibeFather · https://vibefather.ai/t/q1-company-kickoff-all-hands-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
