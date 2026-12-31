# Boutique Bakery Pre-Order Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a tactile, warm-editorial mobile-first pre-order mini-app for [BRAND], an independent neighborhood bakery in [CITY_DISTRICT] led by head baker [HEAD_BAKER], specializing in [SPECIALTY]. Guests browse live daily oven batches with a ticking countdown timer and dynamically updating loaf scarcity counters, assemble custom mix-and-match pastry boxes (4, 6, or 12 pieces), reserve timed walk-up pickup windows at [STREET_ADDRESS], and receive a persistent localStorage-backed perforated QR pickup slip.

- Audience: Neighborhood regulars, morning coffee commuters, weekend brunch hosts, and specialty bread enthusiasts pre-ordering limited-batch sourdough loaves and flaky morning pastries before sell-out.
- Goal: Let customers claim limited oven-batch loaves, assemble custom pastry gift boxes, and reserve a walk-up pickup slot in under sixty seconds on mobile, tablet, or desktop without any backend server.
- Tone: Warm, tactile, unhurried editorial craft — grounded in flour-dusted specificity (hydration percentages, fermentation hours, stone-milled grains, oven pull times) with zero corporate jargon or generic delivery-app clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so all static assets resolve cleanly from any subpath without shipping source maps.
  - Import @fontsource/fraunces (weights 500, 600, 700, plus 500-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never add external font links.
  - Extend tailwind.config.js with semantic bakery tokens (paper, buttercream, espresso, terracotta, ambercrust, sage, rye, linen) and custom tactile spring easing utilities.
  - Centralize all editable bakery copy, variable defaults ([BRAND], [CITY_DISTRICT], [HEAD_BAKER], [SPECIALTY], [STREET_ADDRESS]), oven batches, 12 artisan bakes, box-builder flavors, pickup windows, and one pre-seeded active QR order slip inside a single file src/content.ts.
  - Use hash-based client routing (#/, #/box, #/pickup, #/pass) inside App.tsx with fallback to #/ so deep links and page reloads never 404 on static hosting.
  - Persist cart items, custom built boxes, selected pickup window, restock alert subscriptions, active orders, and sound mute state in localStorage under a single namespaced key (bakery_preorder_state_v1) with safe JSON parsing and reset support.
  - Implement a lightweight Web Audio API helper in src/lib/sound.ts that synthesizes soft wooden/paper mechanical ticks and a warm order confirmation chime purely with oscillators and filtered noise; never auto-start before user gesture and wire a visible mute toggle in the top bar.
  - Implement a deterministic SVG QR code matrix generator in src/lib/qr.ts (21x21 or 25x25 version-1/2 style finder patterns + deterministic data module hashing from orderCode + pickupSlot) so every generated order slip renders a sharp, scannable-looking high-contrast vector QR code with zero external dependencies.
  - Download the 3 VibeFather-generated editorial WebP photos into public/images/ and reference them via relative paths (./images/hero-sourdough-spread.webp, ./images/laminated-viennoiserie-tray.webp, ./images/artisan-pastry-gift-box.webp); document them in ASSETS.md at the project root.

## Variables
- [BRAND] — Bakery name (default: "Levain & Crumb"). Fictional artisan bakery name displayed in the app header, rail, and QR pickup slip.
- [CITY_DISTRICT] — Neighborhood & city (default: "Cobble Hill, Brooklyn"). Local neighborhood shown beneath the brand header and on pickup instructions.
- [HEAD_BAKER] — Head baker name (default: "Clara Lindqvist"). Fictional head baker credited on daily oven batch notes and baker's choice fills.
- [SPECIALTY] — Bakery craft focus (default: "36-hour naturally leavened sourdough & cultured-butter Viennoiserie"). Short editorial descriptor of the bakery's core dough and pastry craft.
- [STREET_ADDRESS] — Walk-up pickup address (default: "148 Alder Lane, Walk-Up Window B"). Invented street address and pickup window name displayed on pickup cards and receipts.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boutique-bakery-pre-order-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boutique-bakery-pre-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boutique-bakery-pre-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
