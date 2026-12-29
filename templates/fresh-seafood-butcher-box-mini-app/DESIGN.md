---
name: "Fresh Seafood Butcher Box Mini-App"
rounded: "full"
colors:
  unbleached_linen_paper: "#F6F1E7"
  ivory_cotton_card: "#FCF9F2"
  butcher_twine_hairline: "#DFD5C5"
  espresso_charcoal_ink: "#1F1B16"
  weathered_driftwood: "#6B6054"
  terracotta_butcher_stamp: "#B84A27"
  coastal_harbor_navy: "#1E3A5F"
  herb_sage_botanical: "#3F6A4E"
  smoked_brass_amber: "#B47B2B"
typography:
  brand_masthead_dawn_drop_headlines_cut_titles_and_paired_chef_recipe_titles: { family: "Fraunces", weights: [500, 600, 700] }
  provenance_notes_cut_prep_descriptions_cold_chain_insulation_details_and_recipe_steps: { family: "Inter", weights: [400, 500, 600] }
  live_batch_stock_counts_4_left_weights_450_g_crate_temperature_1_5_c_prices_and_cook_timers: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Unhurried 4px warm editorial rhythm inside the 390px viewport: 16px side margins, 12px card rhythm, 16px ivory card padding, and >=44px touch targets on every filter tab, add/prep control, weight pill, delivery window tile, pantry checkbox, and bottom nav tab. Never overlap cards with floating bars: dock CTAs cleanly inside scroll flow with generous bottom padding. On desktop (>640px), spacious 40px margins centering a 410px synchronized cold-chain crate ledger rail and a 390px minimalist warm-paper architectural mobile viewport shell separated by 52px."
radius: "18px on ivory cotton freshness cards and editorial recipe folios, 12px on weight tiers, delivery window cards, and cold-chain box schematic, 9999px on provenance tags and batch stock pills, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Fresh Seafood Butcher Box Mini-App — Design System

## Overview
Build [BRAND], a mobile-first artisanal morning-catch seafood and craft butcher delivery mini-program operating from [PORT_MARKET], curated by [HEAD_FISHMONGER], featuring daily drops led by [SIGNATURE_CUT] shipped inside [COLD_TEMP] insulated boxes. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist warm-paper architectural mobile viewport container beside a synchronized live cold-chain crate ledger rail. Core workflows include live small-batch freshness cards with bespoke editorial SVG illustrations and stock counters, custom weight and butcher/fishmonger cut prep configurators, an insulated cold-chain relative delivery window selector, and a dynamically paired editorial chef recipe card with servings scaler — all persisted to localStorage with zero external calls and zero calendar dates.

- Audience: Home cooks ordering dayboat seafood and dry-aged craft meats, independent fishmongers and pasture butchers launching direct mobile crates, and warm editorial commerce UI builders.
- Tone: Warm unbleached paper, organic artisanal craft market warmth, refined culinary print editorial restraint, tactile butcher-twine dividers, and trustworthy cold-chain precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Unbleached Linen Paper** `#F6F1E7` — Primary warm organic paper canvas for the mobile screen and desktop stage
- **Ivory Cotton Card** `#FCF9F2` — Elevated freshness cards, butcher prep bench, delivery window tiles, and recipe folio
- **Butcher Twine Hairline** `#DFD5C5` — Delicate 1px warm paper borders, editorial rule lines, and recipe dividers
- **Espresso Charcoal Ink** `#1F1B16` — Primary Fraunces editorial headings, cut titles, stock numerals, and WCAG AAA body text
- **Weathered Driftwood** `#6B6054` — Secondary boat/pasture provenance labels, cook times, prep notes, and inactive tabs
- **Terracotta Butcher Stamp** `#B84A27` — Craft butcher badges, primary reserve CTAs, active cut prep selections, and dispatch seal
- **Coastal Harbor Navy** `#1E3A5F` — Morning-catch seafood badges, cold-chain temperature pills, and ice-liner diagram accents
- **Herb Sage Botanical** `#3F6A4E` — Pasture-raised & wild-caught verification chips, free cold-chain badge, and checked pantry items
- **Smoked Brass Amber** `#B47B2B` — Low-batch stock counter alert pills (<=4 packs left) and dry-aged callouts

## Typography
- **Brand masthead, dawn-drop headlines, cut titles, and paired chef recipe titles** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Provenance notes, cut prep descriptions, cold-chain insulation details, and recipe steps** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live batch stock counts (4 Left), weights (450 g), crate temperature (1.5°C), prices, and cook timers** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Unhurried 4px warm editorial rhythm inside the 390px viewport: 16px side margins, 12px card rhythm, 16px ivory card padding, and >=44px touch targets on every filter tab, add/prep control, weight pill, delivery window tile, pantry checkbox, and bottom nav tab. Never overlap cards with floating bars: dock CTAs cleanly inside scroll flow with generous bottom padding. On desktop (>640px), spacious 40px margins centering a 410px synchronized cold-chain crate ledger rail and a 390px minimalist warm-paper architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn warm-paper editorial woodcut-style SVG illustrations and Lucide icons with zero external image fetches. Includes a crisp stamped anchor-and-crate emblem for [BRAND], a rich opening Dawn-Drop editorial illustration banner (stylized coastal trawl boat, tide waves, and butcher twine border), six generous custom engraved-style SVG plates for Salmon Fillet, Sea Scallops, Halibut, Dry-Aged Ribeye, Heritage Pork Chop, and Herb Lamb Rack, an orthographic SVG Insulated Wool & Gel-Pack Crate Cutaway diagram, and a botanical skillet & herb-sprig illustration for the paired chef recipe card.

## Shapes
- Border radius: 18px on ivory cotton freshness cards and editorial recipe folios, 12px on weight tiers, delivery window cards, and cold-chain box schematic, 9999px on provenance tags and batch stock pills, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Editorial Showcase (Mobile <=640px: full-viewport flex column with sticky 56px warm-paper header, independently scrollable active screen, and fixed 68px editorial bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Warm-Paper Header & Live Cold-Chain Pill (56px sticky warm-paper header (bg-[#F6F1E7]/94 backdrop-blur-md border-b border-[#DFD5C5]) with strict single-line alignment and zero wrap at 390px.)
- Morning-Catch & Craft Butcher Freshness Cards (#/catch) (138px illustrated editorial dawn-drop banner, single-row filter pills, stacked ivory freshness cards (rounded-[18px], bg-[#FCF9F2], border-[#DFD5C5]) with generous 84px SVG illustration plates and live stock pills, plus docked flow CTA.)
- Custom Weight & Butcher/Fishmonger Prep Bench (#/prep) (Horizontal active-cut selector pills, 112px SVG thickness diagram + 3-column weight tier tiles, tactile prep option checkboxes (>=44px rows), compact note input, and primary CTA.)
- Insulated Cold-Chain Delivery Window & Crate Checkout (#/delivery) (136px SVG cold-chain cutaway card, 2x2 relative delivery window tiles (>=52px height), drop-preference pills, mono itemized receipt, confirm CTA, and stamped dispatch confirmation block.)
- Paired Editorial Chef Recipe Card & Pantry Checklist (#/recipe) (Editorial ivory recipe folio (rounded-[18px], border-[#DFD5C5]) with bespoke SVG botanical header, segmented servings scaler, tappable pantry rows (>=44px), numbered step cards, and pairing footnote.)

## Do's and Don'ts
- Don't: Do NOT use any real meat box subscriptions, seafood delivery startups, grocery chains, or culinary brand names; keep every boat, farm, purveyor, and stall 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist warm-paper architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels like 'Landed 3 hrs ago', 'Today 15:00–17:00', 'Tomorrow 08:00–10:00').
- Don't: Do NOT overlap cards with floating bottom bars or shrink the editorial SVG cut plates into tiny faint icons; keep every SVG illustration generous, warm, and legible.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Adding a cut or adjusting pack count smoothly decrements the live small-batch stock counter pill and gently pulses the Terracotta crate badge over 180ms.
- Switching custom weight tiers (300 g / 450 g / 900 g) smoothly resizes the SVG portion-thickness preview and recalculates subtotal in 200ms.
- Selecting a relative cold-chain delivery window shifts the Coastal Harbor Navy border and updates the chilled dispatch stamp in 180ms.
- Changing recipe servings (2 / 4 / 6) smoothly updates every ingredient measurement inline; tapping pantry ingredients strikes them gently in Herb Sage.
- All editorial reveals and micro-detents strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn warm-paper editorial woodcut-style SVG illustrations and Lucide icons with zero external image fetches. Includes a crisp stamped anchor-and-crate emblem for [BRAND], a rich opening Dawn-Drop editorial illustration banner (stylized coastal trawl boat, tide waves, and butcher twine border), six generous custom engraved-style SVG plates for Salmon Fillet, Sea Scallops, Halibut, Dry-Aged Ribeye, Heritage Pork Chop, and Herb Lamb Rack, an orthographic SVG Insulated Wool & Gel-Pack Crate Cutaway diagram, and a botanical skillet & herb-sprig illustration for the paired chef recipe card.

## Tone
Warm unbleached paper, organic artisanal craft market warmth, refined culinary print editorial restraint, tactile butcher-twine dividers, and trustworthy cold-chain precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/fresh-seafood-butcher-box-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
