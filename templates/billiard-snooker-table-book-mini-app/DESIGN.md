---
name: "Billiard Snooker Table Book Mini-App"
rounded: "full"
colors:
  nocturnal_obsidian: "#0B0D0C"
  parlor_velvet_slate: "#131816"
  tournament_baize_velvet: "#143528"
  illuminated_baize_felt: "#1D4A38"
  muted_brass_hairline: "#28332E"
  warm_ivory_chalk: "#F5F1E8"
  club_pewter: "#9BA69F"
  brushed_brass_gold: "#D4AF63"
  velvet_burgundy_rail: "#8B2635"
typography:
  club_wordmark_screen_hero_titles_and_velvet_salon_section_headers: { family: "Playfair Display", weights: [600, 700] }
  table_descriptions_cue_specs_lounge_menu_items_and_tactile_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_qr_table_light_stopwatch_00_42_18_metered_dollars_hourly_rates_cue_oz_weights_and_pass_codes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Unhurried 4px luxury club rhythm inside the 390px viewport: 16px horizontal padding, 12px vertical card separation, 14px velvet card padding, and >=44px touch targets on every floorplan table hit-zone, filter pill, arrival slot button, light-relay toggle, cue rental switch, drink stepper, and bottom tab. On desktop (>640px), balanced 40px breathing room centering a 410px synchronized club-concierge overview rail and a 390px clean dark velvet architectural mobile viewport shell separated by 52px."
radius: "20px on velvet table cards, light timer console, and QR relay pass, 14px on cue rental rows, arrival slots, and lounge menu cards, 9999px on filter capsules, cue-weight pills, and brass status badges, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Billiard Snooker Table Book Mini-App — Design System

## Overview
Build [BRAND], a mobile-first modern billiards and snooker parlor live table booking mini-program at [PARLOR_WING], offering 9-Ball tables from [NINE_BALL_RATE], 12-foot Championship Snooker tables from [SNOOKER_RATE], and live [OPEN_TABLES] floorplan telemetry. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark velvet architectural mobile viewport showcase beside a synchronized club-concierge overview rail. Core workflows include an interactive SVG parlor floorplan highlighting open vs occupied 9-Ball and Snooker tables with relative booking slots, a live QR table-light billing timer with real-time per-minute charge calculation, a pro cue & chalk kit rental selector with cue-weight presets, and an integrated lounge drink & bar-bites tab with multi-player bill splitting — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Billiards and snooker enthusiasts reserving live parlor tables, upscale pool lounges launching member mini-programs, and dark velvet luxury mobile UI builders.
- Tone: Private members velvet club luxury: deep tournament baize emerald, nocturnal obsidian, warm brushed brass illumination, unhurried hospitality clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Nocturnal Obsidian** `#0B0D0C` — Primary deep velvet dark background for the mobile canvas and desktop club stage
- **Parlor Velvet Slate** `#131816` — Elevated surface for the floorplan enclosure, cue cards, lounge drink rows, and bill ledger
- **Tournament Baize Velvet** `#143528` — Signature deep billiard cloth emerald surface for SVG tables and active timer card
- **Illuminated Baize Felt** `#1D4A38` — Lit open table baize highlight and active table selection surface
- **Muted Brass Hairline** `#28332E` — Refined 1px dark luxury card borders, floorplan architectural walls, and receipt dividers
- **Warm Ivory Chalk** `#F5F1E8` — Editorial serif headings, live timer digits, drink titles, and WCAG AAA dark-mode body text
- **Club Pewter** `#9BA69F` — Secondary table specs, cue tip diameters, drink notes, and inactive bottom nav labels
- **Brushed Brass Gold** `#D4AF63` — Primary club CTAs, active navigation accent, overhead pendant lamp glow, and VIP badges
- **Velvet Burgundy Rail** `#8B2635` — Occupied table markers, leather pocket trim accents, and warm nocturnal hospitality depth

## Typography
- **Club wordmark, screen hero titles, and velvet salon section headers** — Playfair Display (OFL), weights 600/700. Self-host the font files.
- **Table descriptions, cue specs, lounge menu items, and tactile buttons** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live QR table-light stopwatch (00:42:18), metered dollars, hourly rates, cue oz weights, and pass codes** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Unhurried 4px luxury club rhythm inside the 390px viewport: 16px horizontal padding, 12px vertical card separation, 14px velvet card padding, and >=44px touch targets on every floorplan table hit-zone, filter pill, arrival slot button, light-relay toggle, cue rental switch, drink stepper, and bottom tab. On desktop (>640px), balanced 40px breathing room centering a 410px synchronized club-concierge overview rail and a 390px clean dark velvet architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn dark velvet luxury SVG artwork and Lucide icons with zero external image fetches. Includes a crossed-cue & brass diamond monogram emblem for [BRAND], a detailed architectural SVG Parlor Floorplan rendering 4 nine-ball tables and 2 larger 12-foot snooker tables with emerald baize cloth, brass corner pockets, burgundy leather rails, and illuminated status rings, a warm pendant billiard-lamp SVG graphic above the billing timer, minimalist vector cue-shaft and chalk diagrams, and a deterministic SVG table-light QR matrix.

## Shapes
- Border radius: 20px on velvet table cards, light timer console, and QR relay pass, 14px on cue rental rows, arrival slots, and lounge menu cards, 9999px on filter capsules, cue-weight pills, and brass status badges, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Velvet Parlor Stage (Mobile <=640px: full-viewport flex column with sticky 58px dark velvet header, independently scrollable parlor pane, and fixed 68px bottom navigation dock. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Velvet Header & Live Open Tables Pill (58px sticky header (bg-[#0B0D0C]/94 backdrop-blur-md border-b border-[#28332E]) with crisp tabular availability badge and zero wrapping at 390px.)
- Interactive Parlor Floorplan: 9-Ball vs Snooker (#/floorplan) (Filter capsule strip, 246px architectural dark velvet SVG parlor floorplan with clearly spaced >=44px tappable tables, compact table detail card, horizontal relative arrival chips, and brass CTA.)
- Live QR Table-Light Billing Timer & Pass (#/timer) (Featured deep-baize velvet timer console card (rounded-[20px], bg-[#143528]/80, border-[#D4AF63]/35) with SVG lamp glow, 3 tactile control buttons, and compact QR relay pass card.)
- Pro Cue Rental Toggle & Cue-Weight Presets (#/cues) (4-pill cue weight selector, 4 velvet bordered equipment toggle cards (rounded-[14px], >=64px tall) with minimalist SVG cue diagrams, subtotal bar, and brass CTA.)
- Lounge Drink Tab & Multi-Player Bill Split (#/tab) (6 compact dark velvet menu rows with >=44px stepper buttons, clean itemized bill summary card, split-player counter strip, brass settle button, and subtle footer credit.)

## Do's and Don'ts
- Don't: Do NOT use any real billiards or snooker federations, real cue/table/cloth manufacturers, real liquor/beer/spirits brand names, or commercial parlor chains; keep every club, cue spec, and lounge drink 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand silhouette on the desktop showcase container; keep desktop framing a clean minimalist dark velvet architectural viewport shell, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use strictly relative labels like 'Light On Now', 'Today 19:30', 'Tomorrow 18:00').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any 9-Ball or Snooker table on the interactive SVG parlor floorplan illuminates its warm Brushed Brass Gold pendant halo in 200ms and refreshes the table inspector card.
- Toggling the QR Table-Light switch ON casts a warm brass overhead lamp cone inside the timer card and starts the live tabular second-by-second billing clock.
- Toggling pro cue rentals or adjusting lounge drink quantities smoothly updates the split-bill per-player total in 180ms.
- Confirming the lounge tab settles the ticket with a refined Brushed Brass Gold club seal micro-pulse.
- All overhead lamp glows and clock transitions strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn dark velvet luxury SVG artwork and Lucide icons with zero external image fetches. Includes a crossed-cue & brass diamond monogram emblem for [BRAND], a detailed architectural SVG Parlor Floorplan rendering 4 nine-ball tables and 2 larger 12-foot snooker tables with emerald baize cloth, brass corner pockets, burgundy leather rails, and illuminated status rings, a warm pendant billiard-lamp SVG graphic above the billing timer, minimalist vector cue-shaft and chalk diagrams, and a deterministic SVG table-light QR matrix.

## Tone
Private members velvet club luxury: deep tournament baize emerald, nocturnal obsidian, warm brushed brass illumination, unhurried hospitality clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/billiard-snooker-table-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
