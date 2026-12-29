---
name: "Wine Cellar Tasting Notes Mobile App"
rounded: "full"
colors:
  cellar_obsidian: "#141010"
  mahogany_slate: "#1F1918"
  warm_cotton_parchment: "#F5EFE4"
  deep_ink_umber: "#211816"
  ivory_bone: "#F4EDE1"
  burgundy_garnet: "#8E2438"
  antique_brass: "#C89F5D"
  vineyard_sage: "#4B7A5A"
typography:
  editorial_wine_names_fictional_estate_titles_view_headers_and_parchment_folio_titles: { family: "Playfair Display", weights: [500, 600, 700] }
  tasting_notes_prose_pairing_rationales_aroma_chips_and_navigation_labels: { family: "Inter", weights: [400, 500, 600] }
  rack_coordinates_a1_d6_12_8_c_climate_telemetry_100_pt_scores_decant_minutes_and_5_axis_values: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px editorial spacing inside the 390px mobile shell: 16px horizontal screen gutters, 12px vertical rhythm, 14px warm-paper card padding, compact 8px gaps across the 6-column rack matrix with >=44px touch targets on bottle folio actions, sliders, pairing chips, and bottom tabs. On desktop (>640px), generous 40px studio padding centering a 410px dark sommelier overview rail and 390px minimalist mobile viewport shell separated by 52px."
radius: "20px on warm-paper tasting folio cards and the bottle log drawer, 14px on rack housing container and pairing cards, 10px on individual rack slot cells, 9999px on wine-type filters, aroma tags, and Peak Window badges, and 36px clean outer radius on the desktop architectural mobile shell."
---

# Wine Cellar Tasting Notes Mobile App — Design System

## Overview
Build [BRAND], a mobile-first personal wine cellar rack inventory, 5-axis tasting radar journal, food-pairing matcher, and drinking-window companion app for [COLLECTOR_NAME]'s [CELLAR_ROOM] held at [VAULT_CLIMATE] ([SOMMELIER_NOTE]). At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it renders a clean minimalist framed interactive mobile showcase beside a synchronized sommelier overview rail. Core workflows include an interactive 4x6 cellar rack slot visualizer (A1–D6) with color-coded bottle capsules, an interactive SVG 5-axis tasting profile radar (Body, Tannin, Acidity, Fruit, Oak) with live sliders and aroma tags, interactive food-pairing chips with custom glassware SVG silhouettes and seasonal drinking windows ('Peak Window: Ready Now' / 'Hold 2–4 Seasons' — zero calendar years), and a slide-up bottle tasting log drawer backed by localStorage with zero external network calls.

- Audience: Private wine collectors tracking cellar racks at home, sommelier enthusiasts recording structured tasting notes, and hospitality mobile UX teams.
- Tone: Refined, cellar-quiet, tactile, scholarly yet inviting — blending a dark subterranean vault with warm cotton-paper tasting notes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cellar Obsidian** `#141010` — Primary dark subterranean cellar canvas for the mobile shell header, rack housing, and desktop stage
- **Mahogany Slate** `#1F1918` — Elevated dark vault surfaces, recessed rack cubbies, filter rail, and bottom navigation bar
- **Warm Cotton Parchment** `#F5EFE4` — Tactile warm-paper editorial surface for active bottle folio cards, 5-axis radar ledger, and tasting journal sheets
- **Deep Ink Umber** `#211816` — High-contrast WCAG AA serif titles and tasting notes printed on warm-paper parchment cards
- **Ivory Bone** `#F4EDE1` — Crisp primary typography, slot coordinates, and climate readouts on dark obsidian surfaces
- **Burgundy Garnet** `#8E2438` — Primary interactive CTA fill, red bottle capsules, radar polygon fill, and active pairing highlight
- **Antique Brass** `#C89F5D` — White/sparkling capsules, 100-pt score crests, active rack slot ring, and radar axis rings
- **Vineyard Sage** `#4B7A5A` — Peak Window: Ready Now status pills, optimal vault climate indicator, and pairing match badges

## Typography
- **Editorial wine names, fictional estate titles, view headers, and parchment folio titles** — Playfair Display (OFL), weights 500/600/700. Self-host the font files.
- **Tasting notes prose, pairing rationales, aroma chips, and navigation labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Rack coordinates (A1–D6), 12.8°C climate telemetry, 100-pt scores, decant minutes, and 5-axis values** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px editorial spacing inside the 390px mobile shell: 16px horizontal screen gutters, 12px vertical rhythm, 14px warm-paper card padding, compact 8px gaps across the 6-column rack matrix with >=44px touch targets on bottle folio actions, sliders, pairing chips, and bottom tabs. On desktop (>640px), generous 40px studio padding centering a 410px dark sommelier overview rail and 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn editorial cellar SVG artwork and Lucide iconography with zero external image requests. Includes a bespoke geometric cellar-arch & amphora SVG crest for [BRAND], an interactive 4x6 architectural wine rack slot visualizer with circular capsule-foil endcaps (Garnet Red, Antique Gold White, Champagne Ivory, Amber Skin-Contact), a precision 5-axis SVG tasting profile radar pentagon (Body / Tannin / Acidity / Fruit / Oak) with concentric grids and vertex markers, 4 minimalist vector wine-glass silhouettes (Burgundy Bowl, Bordeaux Tall, White Tulip, Sparkling Flute), and mini radar thumbnails inside the tasting journal.

## Shapes
- Border radius: 20px on warm-paper tasting folio cards and the bottle log drawer, 14px on rack housing container and pairing cards, 10px on individual rack slot cells, 9999px on wine-type filters, aroma tags, and Peak Window badges, and 36px clean outer radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Cellar Showcase (Mobile <=640px: full-viewport flex column with 58px sticky dark header, independently scrollable main content, and 68px fixed dark bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Sticky Vault Header & Climate Telemetry Strip (58px sticky dark header (bg-[#141010]/92 backdrop-blur-md border-b border-[#C89F5D]/15) with crisp JetBrains Mono climate badge and >=44px '+ Log' action button.)
- Interactive 4x6 Wine Rack Slot Visualizer (#/cellar) (Horizontal style filter row, 6-column tactile rack grid inside a 14px-radius Mahogany Slate housing (44px+ accessible hit buttons), followed by the high-contrast Warm Cotton Parchment active bottle folio card.)
- SVG 5-Axis Tasting Profile Radar & Aroma Wheel (#/tasting) (Elevated Warm Cotton Parchment ledger card containing the centered 230px SVG 5-axis radar, compact 5-row slider stack, wrap-around aroma tag chips, and score stepper.)
- Food-Pairing Chips & Drinking-Window Guide (#/pairings) (Dark cellar readiness summary bar, wrapping 2-row food-pairing chip selector, and stacked warm-paper matched bottle recommendation cards with 36px SVG glassware icons.)
- Bottle Tasting Log Drawer & Collector Journal (#/journal) (Search/style filter bar above warm-paper tasting ledger cards with mini SVG radar thumbnails, plus a full-height 85% frosted warm-paper slide-up drawer for logging new bottles.)

## Do's and Don'ts
- Don't: Do NOT use any real wineries, real wine labels, Champagne houses, or third-party wine-scanner app names; invent 100% fictional estates and parcel lots.
- Don't: Do NOT display any four-digit calendar years or wine vintage numbers, full calendar dates, or copyright years anywhere in the UI! Always use Estate Lot / Parcel Cuvée labels (e.g. 'Estate Lot IV', 'Single-Parcel Cuvée') and relative drinking windows ('Peak Window: Ready Now', 'Hold 2–4 Seasons', 'Hold 4–6 Seasons').
- Don't: Do NOT make any external network requests, external CDN font links, remote image fetches, or backend API calls; bundle everything locally and persist cellar state in localStorage.
- Don't: Do NOT render a fake commercial smartphone bezel, notch, Dynamic Island, or hardware logo on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Dragging any of the 5-axis tasting sliders (Body, Tannin, Acidity, Fruit, Oak) smoothly morphs the SVG radar polygon vertices and point rings in real time over 160ms ease-out.
- Selecting a bottle capsule in the 4x6 rack visualizer glides an Antique Brass selection ring onto that cubby and crossfades the warm-paper Bottle Folio Card in 200ms.
- Switching food-pairing chips smoothly re-orders matching bottles from the cellar with a crisp 220ms fade-settle.
- Opening the '+ Log Bottle' drawer slides a warm-paper tasting sheet cleanly up from the bottom of the mobile shell in 240ms cubic-bezier(0.22, 1, 0.36, 1).
- All transitions and radar interpolations honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn editorial cellar SVG artwork and Lucide iconography with zero external image requests. Includes a bespoke geometric cellar-arch & amphora SVG crest for [BRAND], an interactive 4x6 architectural wine rack slot visualizer with circular capsule-foil endcaps (Garnet Red, Antique Gold White, Champagne Ivory, Amber Skin-Contact), a precision 5-axis SVG tasting profile radar pentagon (Body / Tannin / Acidity / Fruit / Oak) with concentric grids and vertex markers, 4 minimalist vector wine-glass silhouettes (Burgundy Bowl, Bordeaux Tall, White Tulip, Sparkling Flute), and mini radar thumbnails inside the tasting journal.

## Tone
Refined, cellar-quiet, tactile, scholarly yet inviting — blending a dark subterranean vault with warm cotton-paper tasting notes.

---
— Prompt by VibeFather · https://vibefather.ai/t/wine-cellar-tasting-notes-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
