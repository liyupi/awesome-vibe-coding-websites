# Luxury Fashion Lookbook Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Parisian haute-minimalism 12-slide 16:9 capsule lookbook and wholesale showroom buyer keynote for [HOUSE_NAME], a fictional architectural tailoring and knitwear house presenting [CAPSULE_TITLE] from its [SHOWROOM_CITY] salon. Grounded in alabaster silk ivory (#F7F5F0), runway obsidian (#121212), warm camel taupe (#A68A6B), and oxidized burgundy (#6E262E) with Cormorant Garamond + DM Sans + JetBrains Mono typography. Pairs four cohesive zero-text atelier photographs (./images/fashion-showroom-coat-rack.webp, ./images/fashion-cashmere-wool-macro.webp, ./images/fashion-tailoring-bench-shears.webp, ./images/fashion-stone-runway-corridor.webp) across 12 refined 16:9 slides: (01) Showroom Cover Monograph (./images/fashion-showroom-coat-rack.webp with calm left plaster negative space framing [HOUSE_NAME], [CAPSULE_TITLE], [SHOWROOM_CITY], and wholesale lookbook index); (02) Creative Direction & Silhouette Manifesto (3 architectural proportion theses); (03) Capsule Architecture — 28-Piece Tight Edit (Outerwear 8 / Tailoring 9 / Fine Knitwear 7 / Leather 4); (04) Material Provenance & Mill Spec Plate (./images/fashion-cashmere-wool-macro.webp — 540g Double-Faced Cashmere, Barathea Virgin Wool, Raw Silk Crepe); (05) Architectural Tailoring & Atelier Craft (./images/fashion-tailoring-bench-shears.webp — canvas interlining, horn buttons, pick-stitched lapels); (06) Showroom Silhouette Study (./images/fashion-stone-runway-corridor.webp paired with 4 hero SKU wholesale/RRP callouts); (07) Color Story & Capsule Palette Matrix (Obsidian, Raw Ivory, Warm Camel, Smoked Taupe, Deep Oxblood); (08) Signature Interactive Slide — Wholesale Buyer Assortment & Margin Planner (configure Boutique Door Count 1–12, Assortment Tier Core Edit / Full Runway / Flagship Exclusive, and Retail Markup Multiplier 2.3x–2.8x to live-calculate Wholesale Order Total $, Projected Retail Sell-Through Margin %, Units per Category, and an interactive SVG Category Allocation Bar Chart); (09) Retail Partner Merchandising & Visual Display Guidelines; (10) Production Lead Times & Delivery Windows (Drop I Pre-Collection → Drop II Mainline → Drop III Capsule, zero calendar years); (11) Global Press, Stockist Footprint & Sell-Through Benchmarks; (12) Private Showroom Appointments & Buyer Desk ([SHOWROOM_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, hairline bottom progress bar, G overview grid, N speaker notes + live timer, F fullscreen, and @media print 16:9 landscape PDF export.

- Audience: Luxury fashion founders, creative directors, wholesale showroom agents, and independent apparel labels pitching department-store buyers.
- Goal: Give fashion labels an editorial-magazine caliber digital showroom keynote with an interactive wholesale margin & assortment planner buyers can model live during appointments.
- Tone: Poised, sculptural, restrained, tactile — Paris showroom quiet luxury meets sharp commercial wholesale clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 4 generated showroom and textile photographs into public/images/ and reference via ./images/<file>.
  - Centralize all 12 slides, hero SKU wholesale/RRP tables, buyer assortment formulas, and showroom speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [HOUSE_NAME] — Fashion house name (default: "Maison Vael"). Fictional minimalist luxury fashion house name
- [CAPSULE_TITLE] — Capsule collection title (default: "Capsule IV · Architectural Wool"). Timeless capsule title without calendar years
- [SHOWROOM_CITY] — Showroom city (default: "Paris · Le Marais Salon"). Fictional wholesale showroom location
- [MIN_ORDER] — Opening wholesale minimum (default: "€18,000 Opening Buy"). Wholesale buyer opening order minimum
- [SHOWROOM_EMAIL] — Wholesale buyer desk email (default: "buyers@maisonvael.example"). Fictional showroom contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/luxury-fashion-lookbook-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/luxury-fashion-lookbook-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/luxury-fashion-lookbook-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
