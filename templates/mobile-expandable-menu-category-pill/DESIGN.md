---
name: "Mobile Expandable Menu Category Pill"
rounded: "full"
colors:
  warm_alabaster: "#F7F3EC"
  linen_surface: "#FFFDF9"
  oat_recess: "#EFE8DC"
  hairline_sand: "#E3D9C8"
  roasted_espresso: "#231B15"
  terracotta_kiln: "#C4552D"
  sage_leaf: "#3F6E58"
  warm_umber: "#6F6256"
typography:
  category_pills_filter_chips_menu_titles_drawer_ui: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  compact_bakehouse_catalog_editorial_micro_title: { family: "Newsreader Variable", weights: [500, 600] }
  live_tabular_item_counters_prices_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component shell max-w-[404px] w-full with 16px internal horizontal padding, 44px minimum touch targets on category pills and right-pinned chevron toggle, and generous 10px–12px grid gutters inside the expandable 2-column all-categories overlay."
radius: "Outer component chassis 28px (rounded-[28px]), horizontal category pills full pill (9999px), right-pinned chevron button 14px (rounded-[14px]), expanded category picker cards 18px (rounded-[18px]), compact menu rows 16px (rounded-[16px]), corner Controls/Code pill full pill (9999px)."
---

# Mobile Expandable Menu Category Pill — Design System

## Overview
A standalone, zero-chrome mobile horizontal category pill strip with an expandable frosted all-categories overlay grid for [BRAND], centered on a clean warm alabaster (#F7F3EC) studio canvas. Features a smoothly scrollable 7-category strip with a spring-animated sliding active pill/underline indicator, a right-pinned rotating chevron toggle button, an unfolded-by-default frosted-glass full-category picker grid with live synchronized item counters and availability filters, a compact blurred menu preview tray underneath, optional gesture-unlocked Web Audio tactile ticks, and a compact bottom-right Controls & Code pill.

- Audience: Mobile product designers, frontend engineers, and commerce UI teams building thumb-friendly sticky category filter bars with expandable full-grid category drawers.
- Tone: Warm humanist, tactile paper craft, editorial minimal, crisp, and effortlessly responsive.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#F7F3EC` — Pure zero-chrome studio stage background providing calm tactile warmth
- **Linen Surface** `#FFFDF9` — Elevated sticky category bar chassis and crisp frosted overlay glass base
- **Oat Recess** `#EFE8DC` — Subtle recessed pill track, chevron toggle well, and inactive counter badges
- **Hairline Sand** `#E3D9C8` — 1px tactile dividers, card outlines, and glass edge refraction borders
- **Roasted Espresso** `#231B15` — Primary ink, active filled category pill surface, and high-contrast headings
- **Terracotta Kiln** `#C4552D` — Warm humanist accent for sliding underline mode, active live dot, and highlighted filter badges
- **Sage Leaf** `#3F6E58` — Subtle in-stock availability dot and botanical secondary accent
- **Warm Umber** `#6F6256` — Secondary category descriptions, item counts, and muted metadata copy

## Typography
- **Category pills, filter chips, menu titles & drawer UI** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Compact bakehouse/catalog editorial micro-title** — Newsreader Variable (OFL), weights 500/600. Self-host the font files.
- **Live tabular item counters, prices & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component shell max-w-[404px] w-full with 16px internal horizontal padding, 44px minimum touch targets on category pills and right-pinned chevron toggle, and generous 10px–12px grid gutters inside the expandable 2-column all-categories overlay.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn warm-paper tactile UI surfaces, hairline sand borders, translucent warm frosted glass (backdrop-blur-xl) layered over live compact menu preview rows, crisp Lucide React category iconography, and subtle warm radial ambient depth on the #F7F3EC alabaster stage. Zero raster images or external URLs.

## Shapes
- Border radius: Outer component chassis 28px (rounded-[28px]), horizontal category pills full pill (9999px), right-pinned chevron button 14px (rounded-[14px]), expanded category picker cards 18px (rounded-[18px]), compact menu rows 16px (rounded-[16px]), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Warm Alabaster Studio Stage (Full-viewport centered flex canvas (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) holding ONLY the standalone centered Mobile Expandable Menu Category Pill component (w-full max-w-[404px], 0px horizontal overflow at 390x844 and 1440x900).)
- Sticky Horizontal Category Pill Strip & Chevron Toggle (Pinned top zone of the rounded-[28px] Linen Surface (#FFFDF9) card with Hairline Sand (#E3D9C8) border and soft warm drop shadow; horizontal overflow-x-auto scrollbar-none flex row with right-pinned sticky chevron button separated by a subtle gradient mask and 1px hairline.)
- Expandable Frosted All-Categories Overlay Grid & Preview Tray (Relative container inside the component card so the frosted overlay smoothly expands over the compact preview tray with zero page-level overflow; 2-column CSS grid (grid-cols-2 gap-2.5) with generous touch height (>= 62px per card) and crisp 1px borders.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening warm linen/dark popover drawers (w-[328px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered standalone category pill component.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F7F3EC studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, dynamic island, or mobile OS status bar around the component.
- Don't: Do NOT mention any real food delivery apps, restaurant chains, tech brands, or competitor names anywhere in copy, comments, or code.
- Don't: Do NOT display any calendar dates, years, or timestamps anywhere on the frontend UI.
- Don't: Do NOT load external fonts, images, CDN scripts, remote audio files, or network APIs — bundle fonts via Fontsource and synthesize optional tactile clicks locally with the Web Audio API.
- Don't: Do NOT emit source maps in production build and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Shared-layout Motion spring (stiffness 480, damping 34, mass 0.72) smoothly glides either the Filled Pill (#231B15) or Sliding Underline (#C4552D) active indicator across all 7 horizontal category pills while auto-scrolling the tapped pill toward the horizontal center of the strip
- Clicking the right-pinned chevron toggle smoothly rotates the chevron 180deg (240ms spring) and unfolds/collapses the frosted-glass All-Categories Overlay Grid using animated opacity, subtle y-translation (-8px to 0px), and smooth height expansion with staggered 24ms category card entrance
- Switching availability quick-filter chips (All / In Stock / [FILTER_HIGHLIGHT]) animates live tabular item counters across both the top pill strip and every category card in the overlay grid with a crisp 160ms vertical numeric tick transition
- Selecting a category inside the expanded overlay flashes a gentle terracotta ring confirmation, triggers a subtle Web Audio tactile paper-click detent (when enabled), synchronizes the horizontal pill strip, and gracefully collapses the overlay to reveal the selected category's compact item preview rows
- All spring transitions, stagger delays, and backdrop reveals strictly honor prefers-reduced-motion by degrading to crisp 100ms crossfades with zero translate or scale overshoot

## Imagery
100% pure code-drawn warm-paper tactile UI surfaces, hairline sand borders, translucent warm frosted glass (backdrop-blur-xl) layered over live compact menu preview rows, crisp Lucide React category iconography, and subtle warm radial ambient depth on the #F7F3EC alabaster stage. Zero raster images or external URLs.

## Tone
Warm humanist, tactile paper craft, editorial minimal, crisp, and effortlessly responsive.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-menu-category-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
