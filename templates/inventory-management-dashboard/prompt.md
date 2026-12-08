# Inventory Management Dashboard

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp, operational multi-warehouse SKU inventory management console with live facility switching, stock adjustments, inter-warehouse transfers, automated low-stock reorder PO creation & receiving, SVG warehouse capacity charts, CSV export, and an immutable stock movement audit ledger persisted in localStorage.

- Audience: Operations managers, hardware and D2C founders, and supply-chain developers building internal warehouse and purchase-order tooling.
- Goal: Deliver a tactile, genuinely functional inventory control workspace where every stock adjustment, transfer, and received purchase order mathematically updates live SKU balances across hubs.
- Tone: Clear, utilitarian, crisp, and dependable—tabular monospace SKU codes, scannable status indicators, and zero bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Operations brand name (default: "CrateLine Ops"). Invented inventory/supply-chain company name
- [PRIMARY_HUB] — Primary warehouse hub (default: "Newark East Hub"). First fulfillment center location
- [SECONDARY_HUB] — Secondary warehouse hub (default: "Reno West Hub"). Second fulfillment center location
- [PRODUCT_CATEGORY] — Core SKU domain (default: "Precision Audio & Desk Gear"). Physical goods tracked in inventory
- [CURRENCY_SYMBOL] — Valuation currency (default: "$"). Currency symbol for unit cost and valuation
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/inventory-management-dashboard in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/inventory-management-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/inventory-management-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
