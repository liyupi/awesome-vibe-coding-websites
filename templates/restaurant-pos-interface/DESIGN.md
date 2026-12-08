---
name: "Restaurant POS Interface"
colors:
  terminal_stone: "#F4F5F7"
  tile_white: "#FFFFFF"
  service_ink: "#111827"
  muted_meta: "#64748B"
  fire_amber: "#D97706"
  ready_emerald: "#059669"
  order_cobalt: "#1D4ED8"
typography:
  menu_item_tiles_table_numbers_terminal_controls: { family: "Inter", weights: [500, 600, 700] }
  prices_ticket_ids_1042_timers_tax_tip_math: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Touch-first terminal layout filling 1440x900 desktop cleanly (compact 56px top bar + 65% Left Workspace [Order Pad / Floor Map / KDS / Shift Report] + 35% Right Active Table Check Rail), collapsing cleanly into tabbed mobile POS on 390x844."
radius: "8px tactile touch tiles and table shapes, 12px settlement & modifier modals."
---

# Restaurant POS Interface — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **terminal-stone** `#F4F5F7` — High-visibility light workspace backdrop
- **tile-white** `#FFFFFF` — Large tappable menu tiles, tables & receipt rail
- **service-ink** `#111827` — Primary menu titles, quantities & totals
- **muted-meta** `#64748B` — Seat counts, elapsed minutes & modifier labels
- **fire-amber** `#D97706` — Course Firing / KDS active status & hold warnings
- **ready-emerald** `#059669` — Paid checks, Available tables & KDS Bump Ready action
- **order-cobalt** `#1D4ED8` — Primary Fire to Kitchen & Settle Payment buttons

## Typography
- **Menu item tiles, table numbers & terminal controls** — Inter (OFL), weights 500/600/700. Self-host the font files.
- **Prices, ticket IDs (#1042), timers & tax/tip math** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Touch-first terminal layout filling 1440x900 desktop cleanly (compact 56px top bar + 65% Left Workspace [Order Pad / Floor Map / KDS / Shift Report] + 35% Right Active Table Check Rail), collapsing cleanly into tabbed mobile POS on 390x844.
- Radius: 8px tactile touch tiles and table shapes, 12px settlement & modifier modals.

## Motion
- Instant snappy tactile tap feedback on menu tiles and modifier pills
- Crisp badge transitions when firing un-sent items to the KDS queue or bumping ready tickets

## Imagery
Pure code-drawn precision hospitality UI: interactive SVG/CSS Architectural Dining Floor Map (round 2-tops, rectangular 4/6-tops, counter bar stools), crisp color-coded category menu tiles, and formatted thermal-style receipt preview. Zero external photos.

## Tone
Crisp, calm, high-contrast operational utility—zero decorative marketing chrome, 100% real floor-service ergonomics.

---
— Prompt by VibeFather · https://vibefather.ai/t/restaurant-pos-interface · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
