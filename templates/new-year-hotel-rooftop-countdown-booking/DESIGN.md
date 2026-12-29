---
name: "New Year Hotel Rooftop Booking Site"
rounded: "none"
colors:
  warm_obsidian_night: "#0B0A09"
  smoked_basalt: "#141210"
  velvet_espresso: "#1D1916"
  harbor_midnight_teal: "#15323B"
  brushed_champagne_brass: "#D4AF6A"
  candlelit_gold: "#F2CF88"
  warm_alabaster: "#F4ECE0"
  smoked_linen: "#A99E8E"
  emerald_open_beacon: "#3FB07E"
  burgundy_reserved: "#9E464A"
typography:
  editorial_display_course_headings: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  concierge_ui_tasting_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  seat_codes_sightlines_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1360px with generous 96px desktop / 56px mobile vertical section rhythm, crisp 1px brushed-brass hairline rules (#D4AF6A at 18%–28% opacity), and structured 24px–32px internal card padding."
radius: "Architectural restraint: sharp 2px–4px radii on blueprint panels, tasting folios, and embossed VIP passes; 9999px pill radii reserved exclusively for zone filter chips, status dots, and audio mute controls."
---

# New Year Hotel Rooftop Booking Site — Design System

## Overview
A dark-luxury five-star hotel rooftop New Year Eve gala reservation flagship for [BRAND] at [HOTEL_NAME]. Features a live procedural Canvas2D nocturnal skyline and champagne-gold fireworks hero, an evergreen midnight gala countdown, a museum-grade interactive architectural SVG rooftop terrace floorplan with 14 clickable Front-Row Skyline Tables, Champagne Cabanas, and Fire-Pit Lounges showing live availability and dynamic fireworks sightline cones, an interactive multi-course tasting menu and vintage pairing add-on configurator, synthesized Web Audio crystal-chime tactile feedback with a mute toggle, localStorage booking persistence, an offline downloadable 2x PNG VIP QR table pass, and single-file src/content.ts customization with zero hardcoded calendar years or dates.

- Audience: Discerning luxury hotel guests, couples, executive hosts, and celebratory groups booking high-tier rooftop gala tables and private terrace cabanas for New Year Eve.
- Tone: Architectural five-star nocturnal hospitality — unhurried, tactile, candlelit, and crisp, like an engraved brass invitation paired with a private concierge desk.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Night** `#0B0A09` — Primary full-bleed page canvas and nocturnal backdrop
- **Smoked Basalt** `#141210` — Architectural floorplan stage, ledger panels, and section surfaces
- **Velvet Espresso** `#1D1916` — Elevated concierge inspector cards, add-on trays, and reservation modal
- **Harbor Midnight Teal** `#15323B` — Secondary jewel-toned sky and water reflection gradient anchoring the hero horizon
- **Brushed Champagne Brass** `#D4AF6A` — Primary accent: hairline borders, active table contours, primary buttons, and pass foil
- **Candlelit Gold** `#F2CF88` — Fireworks sightline cones, hover luminescence, and countdown numeral highlights
- **Warm Alabaster** `#F4ECE0` — Primary serif headlines, body copy, and high-contrast labels
- **Smoked Linen** `#A99E8E` — Secondary tasting descriptions, technical captions, and subtle blueprint indices
- **Emerald Open Beacon** `#3FB07E` — Live available table indicator on the architectural floorplan
- **Burgundy Reserved** `#9E464A` — Reserved table hatch and muted occupancy badge

## Typography
- **Editorial Display & Course Headings** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Concierge UI & Tasting Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Seat Codes, Sightlines & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1360px with generous 96px desktop / 56px mobile vertical section rhythm, crisp 1px brushed-brass hairline rules (#D4AF6A at 18%–28% opacity), and structured 24px–32px internal card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn nocturnal architectural craft: a live procedural HTML5 Canvas2D panoramic harbor skyline with shimmering water and gilded champagne fireworks behind the hero; an intricate bespoke architectural SVG rooftop terrace deck blueprint with structural columns, glass balustrade, sunken fire pits, reflection pool, curved banquettes, and dynamic sightline geometry; bespoke inline SVG sun-compass crest emblems; and an offline high-DPI 1600x900 Canvas2D VIP QR table pass renderer. Zero external photos or stock URLs.

## Shapes
- Border radius: Architectural restraint: sharp 2px–4px radii on blueprint panels, tasting folios, and embossed VIP passes; 9999px pill radii reserved exclusively for zone filter chips, status dots, and audio mute controls. (token: `none`)

## Components
- Sticky Concierge Navigation Bar (Fixed 72px header bar with obsidian translucent backdrop (#0B0A09/88 with subtle backdrop-blur-md) and bottom 1px brass hairline (#D4AF6A/20).)
- Cinematic Harbor Skyline Hero & Midnight Countdown (Min-height 680px (max 860px) desktop hero ensuring the full headline, countdown, CTAs, spotlight card, and skyline fireworks canvas compose cleanly above the 1440x900 fold; stacks vertically on 390px mobile with zero horizontal overflow.)
- Interactive Architectural SVG Rooftop Floorplan & Table Concierge (Asymmetric 7/5 desktop grid inside a Smoked Basalt architectural frame with 1px brass border; responsive legend bar below the SVG explaining Available, Selected, Reserved, and Your Table states; clean vertical stack on 390px mobile with generous touch targets on every table node.)
- Five-Course Gala Tasting Folio & Vintage Pairing Upgrades (Structured editorial split on desktop: 7-column tasting ledger alongside 5-column stacked upgrade cards with sticky subtotal summary footer bar; clean single-column stack on mobile.)
- Nocturnal Gala Program Timeline & Concierge Essentials (Balanced 6/6 two-column desktop layout with delicate vertical brass line dividers; stacks cleanly on 390px mobile.)
- Reservation Confirmation Modal, Saved Passes Drawer & 2x PNG QR Pass Studio (Centered luxury modal (max-w-3xl, 92vw on mobile, scrollable body) with subtle obsidian backdrop blur; crisp 16:9 boarding-pass aspect card preview.)

## Do's and Don'ts
- Don't: NEVER include any hardcoded calendar years (such as 2024, 2025, 2026, 2027, 2028) or specific calendar dates (such as Dec 31 or Jan 1) anywhere in the title, hero, countdown, booking slots, schedule, QR pass, or footer — keep all copy evergreen ('New Year Eve', 'Midnight Gala', 'Evening Seating').
- Don't: NEVER mention real luxury hotel chains, trademarked champagne or spirit houses, real skyscrapers, or recognizable city landmarks; use strictly invented fictional names.
- Don't: NEVER leave the hero as plain text on a flat background; the procedural nocturnal harbor skyline and gilded fireworks Canvas2D backdrop plus the live sightline preview card must anchor the first screen immediately.
- Don't: NEVER use external CDN links, Google Fonts <link> tags, stock photo URLs, external audio MP3/WAV files, backend APIs, or payment gateway redirects — everything runs 100% offline as static files in dist/.
- Don't: NEVER use generic blue-purple AI neon gradients, cheesy emoji icons, fake phone frames, or scroll-triggered clip-path/opacity-0 hiding that leaves sections blank during viewport scrolling.
- Don't: NEVER ship source maps or unminified source files inside dist/; ensure Vite uses base: './' and build.sourcemap: false.
- Don't: NEVER scatter venue copy, menu items, or floorplan data across multiple components — centralize all editable venue data in src/content.ts.
- Don't: NEVER fail at 390px mobile width: ensure zero horizontal overflow, legible SVG floorplan tap targets, and accessible >=44px controls.

## Motion
- Hero HTML5 Canvas2D nocturnal harbor skyline renders slow drifting candlelit bokeh and periodic understated champagne-gold starburst fireworks with subtle water reflection ripples at 60fps; degrades to a poised static gilded skyline frame under prefers-reduced-motion.
- Hovering or clicking any table node on the architectural SVG floorplan animates a radial brass selection halo (220ms cubic-bezier(0.22, 1, 0.36, 1)) and smoothly sweeps the translucent fireworks sightline cone toward the harbor axis.
- Switching dietary menu tracks or toggling sommelier add-ons triggers crisp 180ms opacity/translate transitions and smoothly interpolates the live booking subtotal with tabular-nums.
- All interactive floorplan selections, filter changes, add-on toggles, and pass confirmations emit subtle Web Audio crystal clicks or warm brass chimes only after user interaction when sound is unmuted.
- Every content block renders visible by default at opacity 1 without scroll-hiding traps so desktop and mobile views are immediately legible.

## Imagery
100% code-drawn nocturnal architectural craft: a live procedural HTML5 Canvas2D panoramic harbor skyline with shimmering water and gilded champagne fireworks behind the hero; an intricate bespoke architectural SVG rooftop terrace deck blueprint with structural columns, glass balustrade, sunken fire pits, reflection pool, curved banquettes, and dynamic sightline geometry; bespoke inline SVG sun-compass crest emblems; and an offline high-DPI 1600x900 Canvas2D VIP QR table pass renderer. Zero external photos or stock URLs.

## Tone
Architectural five-star nocturnal hospitality — unhurried, tactile, candlelit, and crisp, like an engraved brass invitation paired with a private concierge desk.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-hotel-rooftop-booking-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
