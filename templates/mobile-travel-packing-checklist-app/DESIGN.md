---
name: "Mobile Travel Packing Checklist App"
rounded: "full"
colors:
  morning_alabaster_mist: "#F3F6FA"
  frosted_daylight_glass: "#FFFFFF"
  soft_cloud_hairline: "#DEE6F0"
  deep_slate_ink: "#111827"
  calm_horizon_gray: "#5A677A"
  nordic_sky_blue: "#2563EB"
  eucalyptus_packed_green: "#10B981"
  indigo_tech_slate: "#6366F1"
  carry_on_caution_amber: "#D97706"
  overweight_coral: "#E11D48"
typography:
  app_wordmark_trip_title_category_headers_and_primary_action_buttons: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  packing_item_labels_preset_descriptions_quick_add_form_fields_and_cabin_checklist_tips: { family: "Inter", weights: [400, 500, 600] }
  carry_on_weight_telemetry_6_42_10_0_kg_item_gram_weights_240_g_packed_ratios_9_16_and_climate_temps: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Airy 4px calm modular spacing inside the 390px viewport: 16px side gutters, 12px card rhythm, 14px frosted card padding, and >=44px touch targets on every checklist item row, quantity stepper, climate/duration chip, category pill, and bottom nav tab. On desktop (>640px), balanced 40px outer padding centering a 410px synchronized packing overview rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px."
radius: "20px on frosted category cards and weight meter panels, 14px on preset tiles, quick-add inputs, and packing cube compartments, 9999px on climate/duration chips and packed check badges, and 36px clean outer corner radius on the desktop architectural mobile shell."
---

# Mobile Travel Packing Checklist App — Design System

## Overview
Build [BRAND], a mobile-first smart trip packing checklist and carry-on weight planner pre-configured for [TRIP_NAME] under a [CARRYON_LIMIT] cabin allowance in a [BAG_SHELL] tuned for [CLIMATE_PRESET]. At viewports <=640px it renders 100% edge-to-edge as a native mobile app with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted-daylight architectural mobile viewport container beside a synchronized trip and carry-on weight overview rail. Core workflows include trip-climate and duration preset chips, a live segmented carry-on kg weight bar, satisfying tap-to-pack category cards (Clothing / Tech / Docs / Toiletries), an interactive SVG packing cube blueprint with heavy-item trim controls, and custom item quick-add — all persisted to localStorage with zero external calls and zero calendar dates.

- Audience: One-bag travelers, remote workers planning carry-on trips, frequent flyers managing cabin weight limits, and calm minimal mobile UI builders.
- Tone: Calm modular daylight workspace, airy frosted translucency, peaceful Scandinavian editorial clarity, crisp tabular weight precision, and zero visual noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Morning Alabaster Mist** `#F3F6FA` — Primary calm frosted-daylight canvas for the mobile screen and desktop stage
- **Frosted Daylight Glass** `#FFFFFF` — Translucent white category cards, live carry-on weight meter card, preset tiles, and quick-add panel
- **Soft Cloud Hairline** `#DEE6F0` — Delicate 1px modular card borders, weight bar tracks, and subtle category dividers
- **Deep Slate Ink** `#111827` — Primary headings, item titles, weight numerals, and high-contrast readable copy
- **Calm Horizon Gray** `#5A677A` — Secondary gram labels, climate tags, subtitles, and inactive tab icons
- **Nordic Sky Blue** `#2563EB` — Primary active preset chips, Clothing weight segment, active tab highlights, and quick-add CTA
- **Eucalyptus Packed Green** `#10B981` — Checked-off item fill state, Toiletries segment, and under-limit cabin readiness badge
- **Indigo Tech Slate** `#6366F1` — Tech category badge and carry-on weight bar segment accent
- **Carry-On Caution Amber** `#D97706` — Approaching weight ceiling (>85%) warning pill and Docs category indicator
- **Overweight Coral** `#E11D48` — Over-allowance (>100%) weight alert bar and trim suggestion highlight

## Typography
- **App wordmark, trip title, category headers, and primary action buttons** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Packing item labels, preset descriptions, quick-add form fields, and cabin checklist tips** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Carry-on weight telemetry (6.42 / 10.0 kg), item gram weights (240 g), packed ratios (9/16), and climate temps** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Airy 4px calm modular spacing inside the 390px viewport: 16px side gutters, 12px card rhythm, 14px frosted card padding, and >=44px touch targets on every checklist item row, quantity stepper, climate/duration chip, category pill, and bottom nav tab. On desktop (>640px), balanced 40px outer padding centering a 410px synchronized packing overview rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn calm frosted-daylight SVG artwork and Lucide icons with zero external image fetches. Includes a crisp minimalist folded-tag geometric emblem for [BRAND], a proportional interactive SVG Top-Down Carry-On Packing Cube Blueprint showing Clothing, Tech, Docs, and Toiletries compartment weights, clean hairline climate iconography (sun, clouds, snowflake, raindrop), and a circular SVG packed-progress ring.

## Shapes
- Border radius: 20px on frosted category cards and weight meter panels, 14px on preset tiles, quick-add inputs, and packing cube compartments, 9999px on climate/duration chips and packed check badges, and 36px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Calm Showcase (Mobile <=640px: full-viewport flex column with sticky 58px frosted header, independently scrollable active screen, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Frosted Header & Trip Climate Chip (58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#DEE6F0]) with crisp alignment and zero wrap at 390px.)
- Live Carry-On Weight Bar & Tap-to-Pack Category Cards (#/checklist) (Sticky-feel top weight meter card (rounded-[20px], p-4, bg-white/94, border-[#DEE6F0]), horizontal preset & category filter pills, and stacked frosted category cards with >=48px tappable item rows.)
- Trip-Climate & Duration Preset Studio (#/presets) (2x2 frosted climate cards, 4-pill duration segmented control, 3-pill weight ceiling row, tare toggle strip, and diff preview card with primary Apply CTA.)
- Carry-On Weight Breakdown & SVG Packing Cube Map (#/weight) (Frosted 210px SVG packing cube blueprint card, category share progress rows, cabin liquids status pill, and heavy-item trim action rows.)
- Custom Item Quick-Add & One-Tap Extras Shelf (#/add) (Clean frosted composer form with >=44px touch inputs and preset weight pills, 2-column quick-add extras chips, return-trip utility button, and subtle credit footer.)

## Do's and Don'ts
- Don't: Do NOT use any real luggage, airline, consumer electronics, or outdoor apparel brand names or trademarks; keep every bag, gadget, garment, and app label 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist frosted architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels like '3 Days', '5 Days', '7 Days', 'Return Trip').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any packing item row triggers a crisp 180ms eucalyptus checkbox fill, subtle horizontal settle, and live recalculation of packed count and weight progress.
- Adjusting quantities or adding/removing items smoothly interpolates each category segment inside the live carry-on kg weight bar over 240ms.
- Switching trip-climate or duration presets highlights updated clothing recommendations in 200ms with a calm confirmation pill.
- Tapping compartments inside the SVG Carry-On Packing Cube Blueprint highlights matching category rows and weight shares in 180ms.
- All spring checks and progress bar animations strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn calm frosted-daylight SVG artwork and Lucide icons with zero external image fetches. Includes a crisp minimalist folded-tag geometric emblem for [BRAND], a proportional interactive SVG Top-Down Carry-On Packing Cube Blueprint showing Clothing, Tech, Docs, and Toiletries compartment weights, clean hairline climate iconography (sun, clouds, snowflake, raindrop), and a circular SVG packed-progress ring.

## Tone
Calm modular daylight workspace, airy frosted translucency, peaceful Scandinavian editorial clarity, crisp tabular weight precision, and zero visual noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-travel-packing-checklist-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
