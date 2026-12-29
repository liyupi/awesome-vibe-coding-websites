---
name: "Nail & Lash Beauty Salon Mini-App"
rounded: "full"
colors:
  alabaster_silk: "#FAF7F4"
  frosted_pearl_glass: "#FFFFFF"
  rose_quartz_veil: "#F2E4E4"
  deep_espresso_velvet: "#241B1D"
  warm_taupe_ash: "#6E5F62"
  glazed_rosewood: "#A64B63"
  champagne_gold: "#B88E5A"
  botanical_sage: "#3B7A62"
typography:
  editorial_view_headings_finish_names_artist_names_and_digital_pass_header: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  navigation_tabs_finish_filter_chips_add_on_descriptions_and_cta_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  appointment_slot_times_session_durations_prices_member_discounts_and_pass_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy 4px boutique spacing inside the 390px mobile viewport: 16px horizontal screen gutters, 12px grid gaps across the 2-column lookbook, 14px frosted card padding, and >=44px tap targets on every finish filter, nail-shape pill, time-slot cell, and bottom tab. On desktop (>640px), spacious 40px viewport padding centering a 410px editorial overview rail and 390px minimalist mobile showcase shell separated by 52px."
radius: "22px on primary frosted lookbook and pass cards, 16px on artist tier cards and booking summary panels, 12px on slot matrix tiles, 9999px on finish filter chips, nail-shape toggles, and deposit CTA buttons, and 36px clean outer radius on the desktop architectural viewport shell."
---

# Nail & Lash Beauty Salon Mini-App — Design System

## Overview
Build [BRAND], a mobile-first boutique nail art, gel manicure, and lash studio lookbook and artist booking mini-app located in [STUDIO_DISTRICT], led by Art Director [ART_DIRECTOR], offering [MEMBER_TIER] savings and a transparent [DEPOSIT_POLICY] checkout. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized editorial overview rail. Core interactive experiences include a filterable nail finish and color-palette lookbook grid (Glazed Pearl, Velvet Cat-Eye, Sheer Blush, and Lash Sets) with live nail-shape silhouette switching, a nail and lash artist tier selector with geometric portrait medallions, a relative-day appointment slot matrix with optional add-ons, and a member deposit checkout that generates a persistent digital booking pass in localStorage with zero external network calls.

- Audience: Boutique nail salon and lash studio clients booking custom gel finishes on mobile, independent beauty studio owners, and hospitality-grade mobile UX designers.
- Tone: Luminous, unhurried, editorial, tactile, and boutique-luxury without clutter or pushy sales urgency.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Silk** `#FAF7F4` — Primary warm alabaster porcelain background for the mobile canvas and desktop studio stage
- **Frosted Pearl Glass** `#FFFFFF` — Translucent frosted glass lookbook cards, artist tiers, booking sheets, and nav bar (84-94% opacity with blur)
- **Rose Quartz Veil** `#F2E4E4` — Soft editorial blush surface wash for selected finish cards, ambient hero sheen, and member perk banners
- **Deep Espresso Velvet** `#241B1D` — Primary editorial serif titles, artist names, tabular totals, and high-contrast WCAG AA body ink
- **Warm Taupe Ash** `#6E5F62` — Secondary finish notes, duration labels, district captions, and inactive tab icons
- **Glazed Rosewood** `#A64B63` — Primary interactive CTA fill, active filter chip, selected time slot pill, and deposit confirmation emphasis
- **Champagne Gold** `#B88E5A` — Master Art Director tier crest, pearlescent glint accents, and member status medallion
- **Botanical Sage** `#3B7A62` — Live open slot availability indicator, confirmed pass verification badge, and studio hygiene cue

## Typography
- **Editorial view headings, finish names, artist names, and digital pass header** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Navigation tabs, finish filter chips, add-on descriptions, and CTA buttons** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Appointment slot times, session durations, prices, member discounts, and pass IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy 4px boutique spacing inside the 390px mobile viewport: 16px horizontal screen gutters, 12px grid gaps across the 2-column lookbook, 14px frosted card padding, and >=44px tap targets on every finish filter, nail-shape pill, time-slot cell, and bottom tab. On desktop (>640px), spacious 40px viewport padding centering a 410px editorial overview rail and 390px minimalist mobile showcase shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn editorial SVG artwork and Lucide iconography with zero external image requests. Includes an original crescent-pearl geometric SVG monogram for [BRAND], intricately layered SVG manicure finish swatches (3 sculpted nail tips with multi-stop pearlescent glaze, magnetic cat-eye velvet band, sheer blush jelly gradient, champagne chrome specular highlight, and fine micro-French tip art that dynamically adapt to the chosen nail silhouette), serene editorial geometric SVG artist portrait medallions, and a crisp deterministic geometric SVG QR pass pattern.

## Shapes
- Border radius: 22px on primary frosted lookbook and pass cards, 16px on artist tier cards and booking summary panels, 12px on slot matrix tiles, 9999px on finish filter chips, nail-shape toggles, and deposit CTA buttons, and 36px clean outer radius on the desktop architectural viewport shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Editorial Showcase (Mobile <=640px: full-viewport flex column with 58px sticky frosted header, independently scrollable main content area, floating selected-look quick bar when applicable, and 68px fixed frosted bottom navigation bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Sticky Studio Header & Active Look Ribbon (58px sticky frosted top bar (bg-white/84 backdrop-blur-md border-b border-[#241B1D]/8) plus compact 16px-inset editorial strip and horizontally scrollable pill row with zero page overflow.)
- Interactive Nail Finish & Color-Palette Lookbook Grid (#/lookbook) (Horizontal filter pill strip, 2-column 12px-gap lookbook card grid with generous 14px padding and >=44px tap targets, plus a sleek bottom sticky summary bar showing selected look + price + 'Choose Artist' CTA.)
- Nail & Lash Artist Tier Selector (#/artists) (Tier filter chips followed by stacked frosted artist cards (16px radius, 14px padding) featuring 56px SVG portrait medallions, metadata badges, and full-width >=44px selection buttons.)
- Appointment Slot Matrix & Member Deposit Checkout (#/book) (Compact relative day selector row, 3-column 44px-tall slot grid, stacked add-on rows, and an elevated frosted pearl receipt ledger card with clear visual separation between Deposit Due Now and Studio Balance.)
- Digital Member Pass & Saved Lookbook Wallet (#/pass) (Hero frosted pass ticket with scalloped editorial divider line, 2-column appointment metadata grid, crisp 96px SVG check-in QR block, and horizontal saved-look chips.)

## Do's and Don'ts
- Don't: Do NOT use any real cosmetics, nail polish, luxury fashion, salon chain, or super-app brand names anywhere; keep every brand, artist, finish title, and district 100% fictional.
- Don't: Do NOT make any external network requests, external CDN font imports, remote image fetches, or backend API calls; bundle everything locally and persist booking state in localStorage.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, status bar clock, or hardware logo on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like 'Today', 'Tomorrow', 'In 2 Days', '14:15', '3–4 weeks wear').
- Don't: Do NOT emit source maps in dist/ or cause horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app copy other than the optional [CREDIT] attribution.

## Motion
- Switching nail shapes (Almond, Oval, Coffin, Squoval) smoothly transitions the SVG nail-tip contour paths across the lookbook grid in 240ms ease-out.
- Hovering or tapping a finish swatch card sweeps a delicate translucent pearlescent specular sheen diagonally across the SVG nail tips in 320ms.
- Selecting an artist tier or toggling member savings smoothly updates the sticky booking summary pill and itemized deposit figures with a 180ms rose-quartz wash.
- Bottom navigation active halo slides in 220ms cubic-bezier(0.22, 1, 0.36, 1) with crisp 160ms view crossfade.
- All shimmer sweeps, transitions, and modal sheet animations honor prefers-reduced-motion: reduce.

## Imagery
100% bespoke code-drawn editorial SVG artwork and Lucide iconography with zero external image requests. Includes an original crescent-pearl geometric SVG monogram for [BRAND], intricately layered SVG manicure finish swatches (3 sculpted nail tips with multi-stop pearlescent glaze, magnetic cat-eye velvet band, sheer blush jelly gradient, champagne chrome specular highlight, and fine micro-French tip art that dynamically adapt to the chosen nail silhouette), serene editorial geometric SVG artist portrait medallions, and a crisp deterministic geometric SVG QR pass pattern.

## Tone
Luminous, unhurried, editorial, tactile, and boutique-luxury without clutter or pushy sales urgency.

---
— Prompt by VibeFather · https://vibefather.ai/t/nail-lash-beauty-salon-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
