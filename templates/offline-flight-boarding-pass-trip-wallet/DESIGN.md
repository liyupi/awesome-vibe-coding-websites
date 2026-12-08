---
name: "Offline Flight Boarding Pass Trip Wallet"
colors:
  deep_aviation_navy: "#0B192C"
  tarmac_mist: "#F1F5F9"
  boarding_card_white: "#FFFFFF"
  runway_amber: "#F59E0B"
  gate_emerald: "#10B981"
  signage_slate: "#475569"
typography:
  giant_3_letter_iata_airport_codes_kix_cph_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  trip_tabs_checklist_items_phrase_cards: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  flight_numbers_gates_seat_codes_pnr_countdown_timers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Zero-bezel responsive PWA: full-bleed mobile app shell with sticky bottom 4-tab navigation bar on 390x844 mobile; clean wide 2-column Aviation Command Grid (Left: Active Perforated Pass Stack + Add Flight; Right: Tabbed Timeline / Seat Map / Packing / Phrases Workspace) on 1440x900 desktop."
radius: "Tactile 18px perforated boarding cards with circular side tear-notches, 12px checklist tiles, and pill status badges."
---

# Offline Flight Boarding Pass Trip Wallet — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Deep Aviation Navy** `#0B192C` — Primary app header, active pass top band, and wayfinding authority
- **Tarmac Mist** `#F1F5F9` — Clean daylight mobile & desktop app backdrop
- **Boarding Card White** `#FFFFFF` — Crisp perforated boarding passes and checklist cards
- **Runway Amber** `#F59E0B` — Boarding-soon alerts, priority zone tags, and layover warning indicators
- **Gate Emerald** `#10B981` — On-time flight status, verified offline sync badge, and assigned seat fill
- **Signage Slate** `#475569` — Airport terminal captions, baggage weights, and subtle ticket perforation rules

## Typography
- **Giant 3-letter IATA airport codes (KIX / CPH) & headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Trip tabs, checklist items & phrase cards** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Flight numbers, gates, seat codes, PNR & countdown timers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Zero-bezel responsive PWA: full-bleed mobile app shell with sticky bottom 4-tab navigation bar on 390x844 mobile; clean wide 2-column Aviation Command Grid (Left: Active Perforated Pass Stack + Add Flight; Right: Tabbed Timeline / Seat Map / Packing / Phrases Workspace) on 1440x900 desktop.
- Radius: Tactile 18px perforated boarding cards with circular side tear-notches, 12px checklist tiles, and pill status badges.

## Motion
- Smooth 220ms card-select elevation when tapping between multi-leg passes (instant under prefers-reduced-motion)
- Crisp barcode brightness-boost modal for airport scanner simulation

## Imagery
Pure high-craft aviation vector art: deterministic scannable-style SVG QR & PDF417 boarding barcodes, dotted flight-arc route header, and interactive 2D twin-aisle/single-aisle cabin seat map SVG.

## Tone
Swiss airport wayfinding meets tactile aviation stationery — calm clarity, high-contrast airport signage, effortless thumb ergonomics.

---
— Prompt by VibeFather · https://vibefather.ai/t/offline-flight-boarding-pass-trip-wallet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
