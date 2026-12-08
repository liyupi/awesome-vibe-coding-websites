---
name: "Inventory Management Dashboard"
colors:
  ops_canvas: "#F6F7F9"
  card_pure: "#FFFFFF"
  carbon_ink: "#111827"
  slate_label: "#6B7280"
  industrial_teal: "#0F766E"
  amber_reorder: "#D97706"
  crimson_stockout: "#DC2626"
typography:
  navigation_headings_forms_status_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  sku_codes_bin_locations_po_ids_tabular_stock_counts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp operational density with 236px left rail on desktop (slide-over drawer on mobile), clean 1px border separators (#E5E7EB), tabular-nums everywhere, generous table cell readability."
radius: "6px on inputs/buttons, 10px on cards and dialogs, pill badges for stock status."
---

# Inventory Management Dashboard — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **ops-canvas** `#F6F7F9` — Main light operational workspace canvas
- **card-pure** `#FFFFFF` — Elevated KPI cards, SKU tables, and action modals
- **carbon-ink** `#111827` — Primary headings, SKU names, and tabular metrics
- **slate-label** `#6B7280` — Secondary labels, batch codes, and supplier names
- **industrial-teal** `#0F766E` — Primary actions, active hub state, and healthy fill bars
- **amber-reorder** `#D97706` — Low-stock threshold alerts and in-transit POs
- **crimson-stockout** `#DC2626` — Out-of-stock critical warnings

## Typography
- **Navigation, headings, forms & status labels** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **SKU codes, bin locations, PO IDs & tabular stock counts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp operational density with 236px left rail on desktop (slide-over drawer on mobile), clean 1px border separators (#E5E7EB), tabular-nums everywhere, generous table cell readability.
- Radius: 6px on inputs/buttons, 10px on cards and dialogs, pill badges for stock status.

## Motion
- Instant crisp filtering and warehouse switcher state transitions
- Subtle confirmation toast & row highlight when adjusting stock, transferring units, or receiving a PO

## Imagery
Pure code-drawn operational visuals: SVG Warehouse Fill-Capacity horizontal gauges, 14-day Inbound vs Outbound Stock Velocity chart, crisp vector barcode snippets in SKU detail drawer. Zero external photographs.

## Tone
Clear, utilitarian, crisp, and dependable—tabular monospace SKU codes, scannable status indicators, and zero bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/inventory-management-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
