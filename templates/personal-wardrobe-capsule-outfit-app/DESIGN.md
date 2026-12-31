---
name: "Personal Wardrobe Capsule Outfit App"
rounded: "full"
colors:
  travertine_paper: "#F4EFE6"
  alabaster_linen: "#FCF9F4"
  warm_stone_sand: "#E8E0D2"
  atelier_charcoal_ink: "#1C1917"
  taupe_slate: "#625A51"
  deep_oxblood_burgundy: "#6E232B"
  burnished_cognac: "#A45B2A"
  olive_tailoring_moss: "#4A5D4E"
  slate_merino_navy: "#28394B"
typography:
  editorial_display_titles_view_headings_lookbook_edition_names_and_drawer_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_navigation_garment_metadata_filter_pills_descriptions_and_form_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  cost_per_wear_figures_wear_counts_harmony_scores_swatch_hex_codes_and_packing_ratios_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "8px editorial baseline grid. Desktop left rail 248px wide (84px compact icon rail on 768–1199px tablets); main workspace uses 28px–36px padding on desktop and 16px horizontal padding on mobile with 84px bottom clearance above the fixed mobile bottom tab bar. Crisp 1px `#D8CEBC` architectural dividers and generous 18px–24px card padding."
radius: "Refined tailoring restraint: 20px for editorial photography frames and primary studio cards, 14px for garment cards and drawers, 9999px pills for category filters, swatch chips, and primary action buttons, and 10px for inputs and ROI progress tracks."
---

# Personal Wardrobe Capsule Outfit App — Design System

## Overview
Build [BRAND], a minimalist luxury capsule wardrobe organizer, interactive 3-slot outfit mix-and-match lookbook studio, cost-per-wear ROI tracker, and smart trip packing capsule web app. Users browse and filter an 18-piece curated wardrobe across Outerwear, Tops, Trousers, Footwear, and Accessories, log wears with one tap, compose outfits while watching an automatic color-harmony palette meter score undertone and tonal balance, analyze cost-per-wear rankings, and generate interchangeable travel packing checklists persisted to localStorage.

- Audience: Design-conscious professionals, minimalist dressers, stylists, and frequent travelers who want a calm editorial companion to organize a high-utility capsule wardrobe on phone, tablet, and desktop.
- Tone: Quiet luxury, architectural, editorial, warm, and disciplined — like a Copenhagen tailoring lookbook printed on matte travertine paper with crisp technical garment notes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Travertine Paper** `#F4EFE6` — Primary full-viewport warm editorial paper background matching the travertine studio photography
- **Alabaster Linen** `#FCF9F4` — Elevated surface for garment cards, lookbook canvas, navigation rail, drawers, and mobile bottom tab bar
- **Warm Stone Sand** `#E8E0D2` — Recessed garment illustration frames, filter wells, slider tracks, and crisp 1px architectural hairlines (#D8CEBC)
- **Atelier Charcoal Ink** `#1C1917` — Primary Cormorant Garamond headings, garment titles, and high-contrast body text (WCAG AAA on Travertine Paper)
- **Taupe Slate** `#625A51` — Secondary fabric composition notes, atelier labels, metric captions, and inactive tab icons
- **Deep Oxblood Burgundy** `#6E232B` — Primary strong editorial accent: primary CTAs, active tab indicator, lookbook editorial badges, and priority action pills
- **Burnished Cognac** `#A45B2A` — Second strong hero accent: color-harmony meter arc, ROI leader highlights, leather accents, and wear increment badges
- **Olive Tailoring Moss** `#4A5D4E` — Optimal harmony indicator, packed-item completion checkmarks, and target-met ROI tags
- **Slate Merino Navy** `#28394B` — Secondary analytical bar series and cool-weather season badge accent

## Typography
- **Editorial display titles, view headings, lookbook edition names, and drawer titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI navigation, garment metadata, filter pills, descriptions, and form controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Cost-per-wear figures, wear counts, harmony scores, swatch hex codes, and packing ratios (tabular-nums)** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 8px editorial baseline grid. Desktop left rail 248px wide (84px compact icon rail on 768–1199px tablets); main workspace uses 28px–36px padding on desktop and 16px horizontal padding on mobile with 84px bottom clearance above the fixed mobile bottom tab bar. Crisp 1px `#D8CEBC` architectural dividers and generous 18px–24px card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive bespoke studio overhead garment flat-lay WebP photographs shot on warm pale travertine stone in soft diffused north daylight (flatlay-outerwear-look.webp, flatlay-linen-capsule.webp, flatlay-travel-edit.webp — zero text, zero logos, zero people) paired with crisp original fine-line technical SVG garment silhouettes dynamically tinted to each garment's exact fabric hex color swatch, plus 1.5px stroke Lucide icons.

## Shapes
- Border radius: Refined tailoring restraint: 20px for editorial photography frames and primary studio cards, 14px for garment cards and drawers, 9999px pills for category filters, swatch chips, and primary action buttons, and 10px for inputs and ROI progress tracks. (token: `full`)

## Components
- Adaptive Editorial App Shell (Left Navigation Rail on Desktop/Tablet, Top Bar + Bottom Tab Bar on Mobile) (Full-viewport responsive layout (`min-h-screen w-full bg-[#F4EFE6]`) with zero horizontal overflow at 390×844 and 1440×900. Desktop uses `grid-cols-[248px_1fr]`; mobile uses sticky top bar, scrollable workspace (`pb-24`), and fixed bottom tab bar.)
- Hero Capsule Editorial Banner & Live Telemetry Strip (12-column editorial feature card at the top of the Closet workspace (6 columns photograph + 6 columns typography/KPIs on desktop; clean image-first stack on mobile that remains balanced and crisp above the fold).)
- Modular Garment Library Grid, Category Filters & Garment Dossier Drawer (Responsive grid: 3 columns on desktop (`xl:grid-cols-3 lg:grid-cols-2`), 2 compact scannable columns on mobile (`grid-cols-2 gap-3`) with clean minimum card width and >=44px tap buttons so nothing truncates awkwardly.)
- Interactive 3-Slot Outfit Canvas & Automatic Color-Harmony Palette Meter (12-column desktop split (`lg:grid-cols-12 gap-6`); cleanly stacked 3-slot canvas above compact expandable harmony card on mobile.)
- Curated Editorial Lookbook Gallery & Saved Outfits (3-column editorial gallery grid on desktop (`grid-cols-1 md:grid-cols-3 gap-5`), single crisp column on mobile with `aspect-[4/3]` studio flat-lay photography.)
- Wardrobe Value KPI Ribbon & Target CPW Threshold Control (4-column grid on desktop, 2×2 grid on mobile with tabular-nums JetBrains Mono readouts.)

## Do's and Don'ts
- Don't: Never draw a fake smartphone mockup, phone bezel, notch, status bar, or desktop device frame around the app — the viewport itself is the responsive application.
- Don't: Never mention or imitate any real luxury fashion house, designer brand name, clothing label, or trademarked bag/shoe silhouette; invent strictly fictional atelier names (e.g. Atelier Nord, Maison Vela, Kanso Mill, Loom & Stone, Canto Leather, Vespera Knit).
- Don't: Never display hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar month-day dates anywhere in the UI, lookbook, value charts, or trip planner; use timeless labels like Cool Weather, Mild Season, Day 1, Day 2, and wear counts.
- Don't: Never hotlink external image URLs or use Unsplash/Pexels/stock sites; download the three specified media.vibefather.ai WebP files locally into public/images/ and reference them with relative paths (`./images/...`).
- Don't: Never display contradictory totals across views — compute total pieces, average cost-per-wear, total wears, and capsule value from one shared selector on the live wardrobe state.
- Don't: Never leave the Closet, Lookbook, Value, or Packing views empty on first load — pre-populate all 18 curated pieces, 3 editorial looks, and default trip selections in src/content.ts and persist changes in localStorage.
- Don't: Never use backend servers, external APIs, external CDN fonts, or production source maps (`build.sourcemap: false`, Vite `base: './'`).
- Don't: Never cause horizontal overflow at 390×844 mobile or 1440×900 desktop, and never shrink mobile bottom tab targets or checklist touch rows below 44px height.
- Don't: Never hide sections with clip-path or opacity 0 waiting on IntersectionObserver triggers; all content must render visible by default and respect prefers-reduced-motion.
- Don't: List the three downloaded studio photographs, all npm packages, and all self-hosted fonts with their exact licenses in ASSETS.md at the project root.

## Motion
- Crisp tailored easing (cubic-bezier(0.22, 1, 0.36, 1), 240ms) on garment card hover elevation, bottom-sheet reveal, and tab pill transitions.
- Smooth slot-swap crossfade (180ms) and live SVG meter arc sweep when cycling garments in the 3-slot Lookbook Builder.
- Tactile micro-pulse feedback on `+1 Wear` pills with immediate smooth number and ROI bar recalculation.
- Respect prefers-reduced-motion: replace transitions and arc sweeps with instant clean state updates.

## Imagery
Three cohesive bespoke studio overhead garment flat-lay WebP photographs shot on warm pale travertine stone in soft diffused north daylight (flatlay-outerwear-look.webp, flatlay-linen-capsule.webp, flatlay-travel-edit.webp — zero text, zero logos, zero people) paired with crisp original fine-line technical SVG garment silhouettes dynamically tinted to each garment's exact fabric hex color swatch, plus 1.5px stroke Lucide icons.

## Tone
Quiet luxury, architectural, editorial, warm, and disciplined — like a Copenhagen tailoring lookbook printed on matte travertine paper with crisp technical garment notes.

---
— Prompt by VibeFather · https://vibefather.ai/t/personal-wardrobe-capsule-outfit-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
