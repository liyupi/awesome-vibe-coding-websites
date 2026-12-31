---
name: "Luxury Eco-Resort Investment Pitch Deck"
rounded: "full"
colors:
  warm_linen_paper: "#F5F0E6"
  travertine_cream: "#EAE2D3"
  sandstone_hairline: "#D4C8B4"
  deep_espresso_ink: "#1E1B18"
  weathered_stone_ink: "#5C544B"
  deep_aegean_teal: "#114B5F"
  burnt_terracotta_clay: "#B85A3A"
  mediterranean_olive: "#4E6E58"
typography:
  monograph_display_slide_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  editorial_body_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  financial_figures_coordinates_slide_index: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Desktop (>= 768px) displays a centered 16:9 presentation monograph canvas (1280x720 scaled cleanly inside 100vw x 100vh on a #EAE2D3 warm-stone surround with 18px outer gutter and a slim 50px docked presenter HUD bar strictly outside the canvas). Internal slide padding is 48px horizontal and 38px vertical on a disciplined 12-column editorial grid with 22px gutters. Mobile (< 768px) renders each slide cleanly inside a warm-paper viewport above a 56px fixed touch control bar (minimum 44px touch targets), with all captions and eyebrows at >= 11px and numeric callouts >= 14px, zero horizontal overflow, and zero accidental overflow scroll on Slide 01."
radius: "Refined architectural geometry: 2px for monograph photographs and framed ledger tables, 4px for buttons, tabs, and material swatch cards, 8px for the outer 16:9 stage bezel, and 9999px only for contour zone pins and range slider thumbs."
---

# Luxury Eco-Resort Investment Pitch Deck — Design System

## Overview
A 12-slide 16:9 editorial architectural investment pitch deck for [BRAND], a fictional ultra-luxury cliffside coastal sanctuary eco-resort in [REGION] sponsored by [SPONSOR_GROUP]. Blends collectible warm-paper architectural monograph aesthetics with institutional hospitality underwriting: full keyboard/click/swipe presentation ergonomics, overview thumbnail grid, timed speaker notes drawer, 16:9 print-to-PDF mode, three cohesive coastal architectural photographs, and four interactive sandboxes covering topographic elevation contours, tactile FF&E materiality, RevPAR x Occupancy x ADR sensitivity modeling, and 5-year IRR cash-yield waterfall analysis.

- Audience: Hospitality private equity investment committees, family office real-estate principals, sovereign development partners, and luxury resort debt lenders reviewing a capital raise.
- Tone: Composed, institutional, monograph-grade architectural restraint; precise financial underwriting paired with understated coastal luxury elegance.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Paper** `#F5F0E6` — Primary 16:9 editorial slide stage background with subtle fine paper warmth
- **Travertine Cream** `#EAE2D3` — Outer desktop matte surround, elevated ledger cards, and docked bottom HUD tray
- **Sandstone Hairline** `#D4C8B4` — 1px monograph editorial borders, table dividers, and topographic baseline contours
- **Deep Espresso Ink** `#1E1B18` — Primary serif headlines, key financial metrics, and high-contrast body ink (WCAG AAA)
- **Weathered Stone Ink** `#5C544B` — Secondary editorial captions, footnotes, chart axes, and speaker notes copy
- **Deep Aegean Teal** `#114B5F` — Primary signature hero accent: primary buttons, active tabs, revenue bars, and coastal contour depth lines
- **Burnt Terracotta Clay** `#B85A3A` — Secondary signature hero accent: architectural section callouts, active RevPAR matrix highlight, IRR targets, and LP equity tranche
- **Mediterranean Olive** `#4E6E58` — Regenerative eco-infrastructure metrics, positive cash-yield curves, and green-loan highlights

## Typography
- **Monograph Display & Slide Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Editorial Body & Controls** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Financial Figures, Coordinates & Slide Index** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Desktop (>= 768px) displays a centered 16:9 presentation monograph canvas (1280x720 scaled cleanly inside 100vw x 100vh on a #EAE2D3 warm-stone surround with 18px outer gutter and a slim 50px docked presenter HUD bar strictly outside the canvas). Internal slide padding is 48px horizontal and 38px vertical on a disciplined 12-column editorial grid with 22px gutters. Mobile (< 768px) renders each slide cleanly inside a warm-paper viewport above a 56px fixed touch control bar (minimum 44px touch targets), with all captions and eyebrows at >= 11px and numeric callouts >= 14px, zero horizontal overflow, and zero accidental overflow scroll on Slide 01.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive, zero-people, zero-text serene coastal limestone architectural photographs generated by VibeFather (stored locally in public/images/ as lightweight <160KB WebP files) anchoring Slides 01, 04, and 07, paired with crisp monograph-style architectural SVG diagrams (topographic elevation contours, procedural material swatches, circadian wellness timeline, RevPAR heatmap, 5-year IRR waterfall, and capital stack column).

## Shapes
- Border radius: Refined architectural geometry: 2px for monograph photographs and framed ledger tables, 4px for buttons, tabs, and material swatch cards, 8px for the outer 16:9 stage bezel, and 9999px only for contour zone pins and range slider thumbs. (token: `full`)

## Components
- Monograph Deck Shell, Presenter Controls, Overview Grid, Speaker Notes & Print Mode (Desktop (>= 768px): fixed 100vw x 100vh #EAE2D3 surround centering the crisp 16:9 #F5F0E6 monograph canvas via min(calc(100vw - 36px), calc((100vh - 82px) * 16 / 9)) with 1px #D4C8B4 frame and soft architectural paper shadow; 50px docked HUD bar below. Mobile (< 768px): responsive warm-paper single-slide view fitting cleanly between the top edge and fixed 56px bottom touch bar (all text >= 11px, values >= 14px, zero horizontal overflow).)
- Slide 01 — Cover Monograph & Cliffside Sanctuary Hero (Balanced 5/7 asymmetric editorial monograph spread inside the 16:9 warm-paper canvas; vertical 1px sandstone divider rule separates typographic left column from the golden-hour architectural photograph on the right. On mobile (< 768px), displays the hero photo cleanly in a 16:9 frame above the concise serif headline, 3 KPI pills, and CTA so the entire cover fits comfortably without accidental scroll.)
- Slide 02 — Investment Thesis & Ultra-Luxury Supply Scarcity (Two-band 16:9 monograph layout: top 3-column stat strip over a hairline sandstone rule; bottom 12-column split with season-lens selector and narrative thesis callout on the left (4 cols) and the SVG competitive positioning chart on the right (8 cols).)
- Slide 03 — Topographic Site Elevation & Masterplan Contours (Sandbox #1) (7/5 architectural drafting-table split inside 16:9 frame; left SVG contour map framed by hairline coordinate ticks and legend; right ledger card styled like an architectural title block on #EAE2D3 travertine tint.)
- Slide 04 — Architectural Monograph & Villa Pavilion Key Mix (7/5 editorial spread with the architectural photograph dominating upper-left, typology tabs tucked neatly beneath, and the right-hand specification ledger aligned to the exact top and bottom margins.)
- Slide 05 — Tactile Architectural Material & FF&E Palette Board (Sandbox #2) (Balanced 6/6 architectural studio layout: tactile 3x2 swatch grid on left with warm paper mat margins; structured provenance table and FF&E budget breakdown on right.)

## Do's and Don'ts
- Don't: Do NOT hardcode any calendar years, seasonal opening dates, or date stamps anywhere in the deck, charts, tables, roadmap, or speaker notes (never write 2024, 2025, 2026, 2027, 2028, 2029, 2030, or Q1-Q4; strictly use relative Year 1–5 and Phase 01–04 / Months 1–36).
- Don't: Do NOT reference any real luxury hotel brands, hospitality operators, architectural firms, or real-world resort properties.
- Don't: Do NOT hotlink external image URLs; download all three VibeFather WebP images into public/images/ and reference them via relative './images/...' paths, recording them in ASSETS.md.
- Don't: Do NOT include any backend, API calls, analytics, external form submissions, or CDN script/font/stylesheet links.
- Don't: Do NOT leave source maps in dist/ (set build.sourcemap: false) or use root-absolute asset paths (set base: './').
- Don't: Do NOT place decorative credit text inside the bottom presenter HUD bar or below the mobile Slide 01 fold where it causes unwanted vertical scroll; keep optional [CREDIT] subtle inside the Overview Grid footer and Slide 12 bottom margin only.
- Don't: Do NOT render unreadable micro-text on mobile (< 768px): keep captions and eyebrow labels >= 11px and KPI values >= 14px, with zero horizontal overflow across all 12 slides.
- Don't: Do NOT hide slide content behind opacity: 0 or clip-path IntersectionObserver triggers; active slide content must be immediately visible at first paint.
- Don't: Do NOT mention VibeFather anywhere inside the presentation UI, slides, or speaker notes except the optional [CREDIT] slot.

## Motion
- Slide transition: understated 280ms cubic-bezier(0.22, 1, 0.36, 1) warm cross-fade with gentle 10px directional horizontal glide matching navigation direction; active slide content is immediately visible at opacity 1 without scroll-trap reveals.
- Interactive financial sandboxes (RevPAR sliders, sensitivity cells, 5-year IRR scenario toggles, capital stack tranches): crisp 180ms SVG bar/line interpolation and immediate tabular numeric recalculation.
- Architectural diagrams (topographic contour pins, tactile material swatches, circadian journey timeline): tactile 160ms elevation lift and burnt-terracotta active ring highlight.
- Modal & drawer ergonomics: 4x3 Overview Grid opens with 220ms gentle fade-scale; Speaker Notes drawer glides open over 240ms without obscuring the active slide header.

## Imagery
Three cohesive, zero-people, zero-text serene coastal limestone architectural photographs generated by VibeFather (stored locally in public/images/ as lightweight <160KB WebP files) anchoring Slides 01, 04, and 07, paired with crisp monograph-style architectural SVG diagrams (topographic elevation contours, procedural material swatches, circadian wellness timeline, RevPAR heatmap, 5-year IRR waterfall, and capital stack column).

## Tone
Composed, institutional, monograph-grade architectural restraint; precise financial underwriting paired with understated coastal luxury elegance.

---
— Prompt by VibeFather · https://vibefather.ai/t/luxury-eco-resort-investment-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
