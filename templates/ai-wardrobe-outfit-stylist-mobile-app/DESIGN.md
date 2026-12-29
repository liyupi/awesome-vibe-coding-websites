---
name: "AI Wardrobe Outfit Stylist Mobile App"
rounded: "full"
colors:
  porcelain_blush: "#FBF7F4"
  warm_oat_container: "#F2E9E2"
  pure_silk_card: "#FFFFFF"
  rose_clay_tint: "#F7DED5"
  sage_mist_tint: "#DFEFE5"
  butter_marigold_tint: "#FBF0CE"
  plum_espresso_ink: "#21171B"
  warm_plum_stone: "#625057"
  deep_mulberry_plum: "#6B274F"
  persimmon_coral: "#DF5636"
  botanical_teal: "#1C6E63"
typography:
  expressive_tonal_headings_and_greeting: { family: "Bricolage Grotesque", weights: [500, 600, 700, 800] }
  soft_rounded_app_ui_and_labels: { family: "DM Sans", weights: [400, 500, 600, 700] }
  cost_per_wear_figures_temperatures_and_stats: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "True edge-to-edge full-viewport responsive app shell (min-h-screen w-full, NEVER wrapped inside a centered phone frame): mobile (<768px) uses 16px side padding with 84px bottom safe-area clearance above the fixed bottom tab bar; desktop (>=1024px) pairs a fixed 248px left navigation rail with a spacious max-w-[1160px] fluid multi-column studio workspace with 24px card gaps."
radius: "28px expressive tonal cards and bottom sheet top corners, 20px garment preview tiles, 9999px full-pill navigation indicators, weather/occasion chips, and primary action buttons."
---

# AI Wardrobe Outfit Stylist Mobile App — Design System

## Overview
A true responsive mobile-first PWA (zero fake phone bezel — the viewport itself IS the app) for [BRAND], an expressive tonal-pill AI wardrobe and outfit stylist featuring 16 pre-populated capsule garments drawn as bespoke crisp SVG apparel illustrations, a weather-and-occasion outfit composer, live cost-per-wear analytics, trip packing checklists, and full localStorage persistence.

- Audience: Style-conscious everyday users, capsule wardrobe builders, frequent travelers, and indie app makers launching consumer lifestyle PWAs.
- Tone: Warm, expressive, tactile, editorial-yet-playful personal styling companion with serene tonal clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Blush** `#FBF7F4` — Primary full-viewport app canvas background
- **Warm Oat Container** `#F2E9E2` — Left desktop navigation rail, mobile bottom tab bar container, and secondary tonal pills
- **Pure Silk Card** `#FFFFFF` — Elevated garment cards, outfit slots, and bottom sheet drawers
- **Rose Clay Tint** `#F7DED5` — Expressive tonal highlight cards for active occasion and look summary
- **Sage Mist Tint** `#DFEFE5` — Cost-per-wear value chips, weather comfort pill, and packing completion highlights
- **Butter Marigold Tint** `#FBF0CE` — Underworn-item rescue banner and palette accent container
- **Plum Espresso Ink** `#21171B` — Primary display titles, garment labels, and high-contrast WCAG AAA body text
- **Warm Plum Stone** `#625057` — Secondary fabric tags, wear counts, and supporting captions
- **Deep Mulberry Plum** `#6B274F` — Primary expressive hero accent: active tab pill, Shuffle Look button, and primary FAB
- **Persimmon Coral** `#DF5636` — Secondary expressive hero accent: wear-logged badges, active weather warmth ring, and favorite hearts
- **Botanical Teal** `#1C6E63` — Cost-per-wear efficiency score and sustainable utilization progress bars

## Typography
- **Expressive tonal headings and greeting** — Bricolage Grotesque (OFL), weights 500/600/700/800. Self-host the font files.
- **Soft rounded app UI and labels** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Cost-per-wear figures, temperatures, and stats** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: True edge-to-edge full-viewport responsive app shell (min-h-screen w-full, NEVER wrapped inside a centered phone frame): mobile (<768px) uses 16px side padding with 84px bottom safe-area clearance above the fixed bottom tab bar; desktop (>=1024px) pairs a fixed 248px left navigation rail with a spacious max-w-[1160px] fluid multi-column studio workspace with 24px card gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke crisp code-drawn SVG apparel illustrations rendered by GarmentArt.tsx (14 detailed clothing & accessory silhouettes with tailored collars, seams, pockets, lapels, soft depth gradients, and live hex color mapping) plus custom SVG weather symbols and a dynamic SVG wardrobe color-harmony wheel. Zero external images or stock photos.

## Shapes
- Border radius: 28px expressive tonal cards and bottom sheet top corners, 20px garment preview tiles, 9999px full-pill navigation indicators, weather/occasion chips, and primary action buttons. (token: `full`)

## Components
- Adaptive Responsive App Shell (No Fake Phone Bezel) (CSS Grid/Flex full-viewport shell (`min-h-screen w-full flex flex-col md:flex-row`) with zero horizontal overflow at 390x844 and spacious multi-column layout at 1440x900.)
- Stylist View — Weather & Occasion Outfit Composer (Default Active Screen) (12-column split on lg+ (7/5), single-column generous vertical stack on mobile <768px with 2x2 garment slot grid.)
- Closet View — Capsule Wardrobe Manager & Add-Piece Sheet (2-column garment grid on 390px mobile, 3-column on tablet, 4-column on desktop; sheet/drawer anchored cleanly to viewport edge.)
- Insights View — Cost-Per-Wear & Color Harmony Analytics (4-col KPI row (2x2 on mobile) above a 2-column chart/rescue split (1-col stack on mobile).)
- Packing View — Carry-On Trip Capsule Checklist (Expressive summary hero card above a 12-column (7/5) checklist and closet-picker split on desktop, stacked cleanly on mobile.)

## Do's and Don'ts
- Don't: NEVER draw a fake phone bezel, smartphone frame, iOS status bar notch, or centered mobile device container around the application — the full browser viewport IS the responsive PWA.
- Don't: Do NOT load with an empty wardrobe or blank state; pre-populate all 16 SVG garments, 3 saved outfits, and 3 trip packing lists immediately.
- Don't: Zero external image URLs, stock photography, CDN fonts, or external API calls; keep mock AI outfit scoring inside src/services/stylistAdapter.ts.
- Don't: Never reference any real luxury fashion house, apparel brand, retailer, smartphone maker, or competitor name anywhere in garment titles or UI.
- Don't: Never display calendar years or specific calendar dates anywhere in wear logs, trip names, or app footers.
- Don't: Never use bare directory href='./' links; keep all navigation in client-side tabs/hash routes or valid ./index.html links.
- Don't: Never hide views or cards behind opacity: 0 scroll triggers; ensure every tab renders immediately visible with zero horizontal overflow at 390x844 and 1440x900.
- Don't: Build minified static output into dist/ with base: './' and sourcemap: false with zero console errors.

## Motion
- Expressive spring-inspired transitions (240ms cubic-bezier(0.22, 1, 0.36, 1)) on active navigation pill highlight, bottom sheet slide-up, and garment slot swaps.
- Crisp press detents (scale 0.96) on Shuffle Look, +1 Wear, Lock Piece, and packing check pills.
- Smooth SVG ring sweep on Cost-Per-Wear color wheel and packing ratio progress bar; degrades cleanly to instant states under prefers-reduced-motion.

## Imagery
100% bespoke crisp code-drawn SVG apparel illustrations rendered by GarmentArt.tsx (14 detailed clothing & accessory silhouettes with tailored collars, seams, pockets, lapels, soft depth gradients, and live hex color mapping) plus custom SVG weather symbols and a dynamic SVG wardrobe color-harmony wheel. Zero external images or stock photos.

## Tone
Warm, expressive, tactile, editorial-yet-playful personal styling companion with serene tonal clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-wardrobe-outfit-stylist-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
