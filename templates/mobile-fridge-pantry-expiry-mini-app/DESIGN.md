---
name: "Mobile Fridge Pantry Expiry Mini-App"
rounded: "full"
colors:
  warm_oat_parchment: "#F5F3EC"
  crisp_ceramic_surface: "#FCFBF7"
  sunlit_sage_meadow: "#E7ECE3"
  deep_pine_canopy: "#1E2B22"
  soft_lichen_gray: "#5A6B5E"
  fresh_basil_green: "#2E7D4F"
  ripening_honey_amber: "#D48A1F"
  persimmon_rescue_rust: "#C84E31"
typography:
  brand_wordmark_calm_screen_headings_recipe_titles_and_big_streak_numerals: { family: "Fraunces", weights: [500, 600, 700] }
  zone_tabs_inventory_cards_storage_tips_quick_add_form_controls_and_recipe_steps: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_tags_use_today_2d_left_streak_counters_savings_totals_and_match_percentages: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Calm 4px grid inside the 390px viewport: 16px outer horizontal gutters, 12px vertical card rhythm, 14px internal card padding, generous breathing whitespace around freshness bars, and >=44px tap targets on every zone tab, Used consume button, Add Item trigger, recipe action, and bottom nav tab. On desktop (>640px), balanced 40px padding centering a 410px kitchen overview rail and a 390px minimalist mobile viewport shell separated by 52px."
radius: "18px on inventory cards and rescue recipe panels, 12px on botanical produce icon tiles and zone selector tabs, 9999px on freshness countdown bars, urgency chips, and category presets, 24px top radius on the Quick Category Add bottom drawer, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Mobile Fridge Pantry Expiry Mini-App — Design System

## Overview
Build [BRAND], a mobile-first zero-waste smart fridge, freezer, and pantry freshness countdown mini-app for [HOUSEHOLD_NAME], tracking [STREAK_GOAL], [SAVINGS_GOAL], and [KITCHEN_NOTE] storage cues. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized calm kitchen overview rail. All shelf items, quick-added groceries, tap-to-consume streaks, rescued grocery savings, one-tap cooked recipes, and restock items persist to localStorage with zero external network calls.

- Audience: Home cooks reducing household food waste, wellness-oriented families tracking fresh produce and pantry staples, and indie makers building calm everyday mobile utilities.
- Tone: Warm paper, biophilic calm workspace, sunlit botanical clarity, encouraging and clutter-free.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Oat Parchment** `#F5F3EC` — Primary warm-paper mobile app canvas providing calm eye-friendly contrast
- **Crisp Ceramic Surface** `#FCFBF7` — Elevated inventory cards, rescue recipe cards, streak widgets, and quick-add drawer
- **Sunlit Sage Meadow** `#E7ECE3` — Desktop architectural studio backdrop, soft botanical chip fills, and zone switcher wells
- **Deep Pine Canopy** `#1E2B22` — Primary Fraunces headings, item names, tabular countdown digits, and WCAG AAA body copy
- **Soft Lichen Gray** `#5A6B5E` — Secondary shelf storage hints, quantity captions, prep times, and inactive tab labels
- **Fresh Basil Green** `#2E7D4F` — Peak freshness bars (5d+), tap-to-consume checkmarks, streak growth ring, and primary Add CTA
- **Ripening Honey Amber** `#D48A1F` — Use-Soon freshness bars (2–4d left), medium urgency pills, and recipe match accents
- **Persimmon Rescue Rust** `#C84E31` — Use-Today critical freshness bars (<=1d left), urgent rescue count pill, and priority ingredient chips

## Typography
- **Brand wordmark, calm screen headings, recipe titles, and big streak numerals** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Zone tabs, inventory cards, storage tips, quick-add form controls, and recipe steps** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown tags (Use Today, 2d left), streak counters, savings totals, and match percentages** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Calm 4px grid inside the 390px viewport: 16px outer horizontal gutters, 12px vertical card rhythm, 14px internal card padding, generous breathing whitespace around freshness bars, and >=44px tap targets on every zone tab, Used consume button, Add Item trigger, recipe action, and bottom nav tab. On desktop (>640px), balanced 40px padding centering a 410px kitchen overview rail and a 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn botanical and kitchen SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist sprouted-leaf-on-shelf SVG emblem for [BRAND], 12 charming warm-paper botanical SVG produce & pantry icons (spinach leaves, oat milk carton, halved avocado, scored sourdough boule, yogurt bowl, crisp apple, wild berries, broth cubes, edamame pods, vine cherry tomatoes, tahini jar, oat grain bowl), 5 overhead plated Rescue Recipe SVG illustrations, and a circular botanical SVG Zero-Waste Streak Growth Ring.

## Shapes
- Border radius: 18px on inventory cards and rescue recipe panels, 12px on botanical produce icon tiles and zone selector tabs, 9999px on freshness countdown bars, urgency chips, and category presets, 24px top radius on the Quick Category Add bottom drawer, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px warm-paper header, scrollable main content area, and fixed 68px bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.)
- Sticky Botanical Top Bar & Live Streak Pill (58px sticky header (bg-[#F5F3EC]/94 backdrop-blur-md border-b border-[#1E2B22]/8) with crisp single-line alignment and zero text wrap at 390px.)
- Color-Coded Use-Soon Freshness Shelves (#/shelves) (Compact urgency callout banner, 3-zone segmented switcher, and breathable 12px-gapped ceramic cards with horizontal freshness bars and clear right-aligned consume controls.)
- Quick Category Add Bottom Drawer (Warm-paper modal bottom sheet (rounded-t-[24px], max-h-[84%], overflow-y-auto, p-5) with 44px+ pill controls and generous vertical breathing room.)
- Instant Expiring-Ingredient Rescue Recipes (#/recipes) (Horizontal filter pills over spacious 18px-radius recipe cards combining crisp SVG dish vignettes, scannable ingredient match chips, and full-width cook buttons.)
- Tap-to-Consume Streak & Waste Impact (#/streak) (Centered botanical SVG progress ring card, 3-column mono KPI grid, compact 7-day dot strip card, and hairline-divided rescued log with Undo pills.)

## Do's and Don'ts
- Don't: Do NOT use any real grocery chains, appliance manufacturers, food brands, recipe networks, or commercial super-app names; keep every brand, item, and recipe 100% fictional or generic.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative countdowns such as 'Use Today', '1d left', '2d left', '6d left', 'Mon–Sun').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Switching Fridge, Freezer, and Pantry zone tabs glides the warm ceramic pill indicator in 200ms cubic-bezier(0.22, 1, 0.36, 1) while smoothly transitioning shelf items.
- Tapping the Used button on an expiring item triggers a gratifying 220ms Fresh Basil checkmark pop, collapses the consumed card cleanly, and briefly elevates the Streak badge.
- Opening the Quick Category Add drawer slides the warm-paper sheet up over 240ms cubic-bezier(0.16, 1, 0.3, 1); dragging the shelf-life countdown slider smoothly shifts the live preview freshness bar color across Persimmon Rust, Honey Amber, and Fresh Basil.
- Cooking a Rescue Recipe animates a calm confirmation banner and updates all matched ingredient pills in 180ms.
- All transitions and botanical ring progress animations respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn botanical and kitchen SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist sprouted-leaf-on-shelf SVG emblem for [BRAND], 12 charming warm-paper botanical SVG produce & pantry icons (spinach leaves, oat milk carton, halved avocado, scored sourdough boule, yogurt bowl, crisp apple, wild berries, broth cubes, edamame pods, vine cherry tomatoes, tahini jar, oat grain bowl), 5 overhead plated Rescue Recipe SVG illustrations, and a circular botanical SVG Zero-Waste Streak Growth Ring.

## Tone
Warm paper, biophilic calm workspace, sunlit botanical clarity, encouraging and clutter-free.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-fridge-pantry-expiry-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
