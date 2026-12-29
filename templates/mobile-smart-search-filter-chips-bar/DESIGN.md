---
name: "Mobile Smart Search Filter Chips Bar"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  pure_daylight_surface: "#FFFFFF"
  calm_frost_mist: "#EEF2F7"
  hairline_border: "#E2E8F0"
  daylight_cobalt: "#2563EB"
  emerald_calm: "#059669"
  terracotta_warm: "#D95D39"
  amber_rating_star: "#F59E0B"
  slate_carbon_ink: "#0F172A"
  calm_graphite_meta: "#64748B"
typography:
  card_micro_header_result_item_titles_drawer_headings: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  search_input_filter_chips_material_notes_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  active_count_badge_prices_ratings_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered mobile card container is w-full max-w-[392px] with max-h-[640px] (or calc(100dvh - 88px) on short viewports) featuring a sticky top search + chip header (16px padding, 10px vertical rhythm) above an internally scrollable live result list (12px padding, 8px row gaps)."
radius: "Outer mobile card container 26px (rounded-[26px]), focus-morphing search input full pill (9999px) tightening subtly to 18px on focus, filter chips and count/reset pills full pill (9999px), result row cards 16px (rounded-2xl), SVG thumbnail tiles 12px (rounded-xl), floating bottom-right Controls/Code pill full pill (9999px)."
---

# Mobile Smart Search Filter Chips Bar — Design System

## Overview
A standalone, zero-chrome Mobile Sticky Search Bar & Multi-Filter Chip Tray UI component for [BRAND] centered on a bright frosted-daylight studio canvas (#F5F7FA). Inside a crisp mobile card container with zero fake phone bezel and zero outer page chrome, it features a focus-morphing search input with instant clear pill, spring-animated Category, Price, and Rating filter chips with a live active count badge and quick reset button, sticky header elevation while scrolling, and instant live filtered result rows with crisp geometric SVG icons and optional gesture-unlocked Web Audio micro-clicks.

- Audience: Mobile product designers, frontend engineers, and design-system teams crafting high-conversion mobile search bars, filter trays, and catalog discovery sheets.
- Tone: Frosted daylight, calm minimalist workspace craft, crisp architectural legibility, tactile and effortless.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain** `#F5F7FA` — Pure bright zero-chrome studio stage canvas framing the centered mobile component card
- **Pure Daylight Surface** `#FFFFFF` — Crisp mobile card container surface, result row tiles, and elevated frosted sticky header base
- **Calm Frost Mist** `#EEF2F7` — Recessed search bar idle fill, inactive filter chip pills, and soft SVG thumbnail wells
- **Hairline Border** `#E2E8F0` — 1px precision borders framing the mobile card, chips, sticky header divider, and result rows
- **Daylight Cobalt** `#2563EB` — Default [ACCENT_HEX] active filter chip highlight, focus-morphing search halo, and active count badge
- **Emerald Calm** `#059669` — Optional studio accent swatch and subtle in-stock / fast-dispatch indicator dot
- **Terracotta Warm** `#D95D39` — Optional warm studio accent swatch and warm ceramic/lighting geometric icon tint
- **Amber Rating Star** `#F59E0B` — Crisp star glyph color inside rating filter chips and filtered result rows
- **Slate Carbon Ink** `#0F172A` — High-contrast item titles, typed search text, active prices, and primary headings
- **Calm Graphite Meta** `#64748B` — Secondary material captions, inactive chip labels, placeholder copy, and result counts

## Typography
- **Card micro-header, result item titles & drawer headings** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Search input, filter chips, material notes & controls UI** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Active count badge, prices, ratings & code snippets** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered mobile card container is w-full max-w-[392px] with max-h-[640px] (or calc(100dvh - 88px) on short viewports) featuring a sticky top search + chip header (16px padding, 10px vertical rhythm) above an internally scrollable live result list (12px padding, 8px row gaps).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted-daylight UI with custom minimalist multi-tone geometric SVG studio object thumbnails (architectural desk lamp, acoustic speaker cone, ribbed ceramic vase, tactile rotary keypad, woven wool felt mat) and Lucide React icons. Zero raster images, zero external URLs.

## Shapes
- Border radius: Outer mobile card container 26px (rounded-[26px]), focus-morphing search input full pill (9999px) tightening subtly to 18px on focus, filter chips and count/reset pills full pill (9999px), result row cards 16px (rounded-2xl), SVG thumbnail tiles 12px (rounded-xl), floating bottom-right Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (Full-viewport centered flex canvas (min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center overflow-x-hidden px-3.5 py-5 sm:p-8) framing ONLY the standalone mobile search & filter card (w-full max-w-[392px]).)
- Sticky Focus-Morphing Search Bar Header (Sticky top-0 z-20 inside the mobile card container; switches from crisp white to frosted translucent `bg-white/90 backdrop-blur-md shadow-[0_8px_24px_-12px_rgba(15,23,42,0.12)]` once internal scrollTop > 4px. Input height >= 44px for effortless mobile touch.)
- Spring Multi-Filter Chip Tray with Active Count Badge & Quick Reset (Two compact horizontal chip strips (row 1: Filter badge + active count pill + Category pills; row 2: Price & Rating filter pills + animated `Reset` button when activeCount > 0) with >= 36px–40px comfortable tap pills and crisp 6px–8px gaps, strictly zero horizontal page overflow on 390px mobile.)
- Instant Live Filtered Result Rows (Scrollable vertical feed (`max-h-[380px] sm:max-h-[410px] overflow-y-auto px-3.5 py-3 space-y-2`) with clean hover/tap elevation, clear tabular numbers, and comfortable 12px padding per row.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted white glass popovers (`w-[324px]` Controls, `w-[460px]` Code, `max-w-[calc(100vw-32px)]`) with Escape key and outside-click dismissal.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero headline, marketing description, or page footer outside the centered standalone mobile search & filter chips card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware bezel, notch, dynamic island, or mobile OS status bar around the component card.
- Don't: Do NOT mention any real brand names, real store names, real product trademarks, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, dates, or wall-clock timestamps anywhere on the frontend UI.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; keep sound muted by default until toggled on by the user.
- Don't: Do NOT load external fonts, CDN scripts, remote images, or backend APIs; set base: './' and build.sourcemap: false, and enforce strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Focus-morphing search bar transitions smoothly on focus (220ms cubic-bezier(0.22, 1, 0.36, 1)): background shifts from calm mist #EEF2F7 to crisp white #FFFFFF with a 2px [ACCENT_HEX] focus ring, outer soft ambient shadow, animated icon tint, and spring-appearing clear ('×') pill when text is non-empty
- Filter chips respond with tactile spring press detents (whileTap scale 0.95, stiffness 520, damping 28), smooth fill/text color crossfade when toggled, and an elastic pop-in/out spring for the numeric Active Filter Count badge and Quick Reset button
- Live filtered result rows animate smoothly with Motion AnimatePresence + layout spring transitions (stiffness 420, damping 34) as items enter, reorder, or exit in real time when chips or query text change
- Sticky search + chip tray header dynamically lifts with frosted glass blur (backdrop-blur-md bg-white/90) and a crisp subtle bottom elevation shadow when the internal result tray is scrolled > 4px
- All spring transitions, chip pops, and list reflows strictly respect prefers-reduced-motion by switching to instant crisp opacity transitions with zero bounce

## Imagery
100% pure code-drawn frosted-daylight UI with custom minimalist multi-tone geometric SVG studio object thumbnails (architectural desk lamp, acoustic speaker cone, ribbed ceramic vase, tactile rotary keypad, woven wool felt mat) and Lucide React icons. Zero raster images, zero external URLs.

## Tone
Frosted daylight, calm minimalist workspace craft, crisp architectural legibility, tactile and effortless.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-smart-search-filter-chips-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
