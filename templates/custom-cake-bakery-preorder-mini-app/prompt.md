# Custom Cake Bakery Preorder Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first patisserie custom celebration cake builder and chilled store pickup mini-program for [BRAND] in [NEIGHBORHOOD]. On mobile viewports (<=640px) it runs edge-to-edge as a native mobile bakery app with zero horizontal overflow; on desktop (>640px) it presents a refined unbranded architectural mobile viewport paired with an interactive quick-scenario showcase panel.

- Audience: Celebration shoppers, gift buyers, and boutique patisserie owners who want a joyful visual cake customizer with instant size/flavor/plaque preview and frictionless chilled counter pickup scheduling.
- Goal: Let customers configure custom 4/6/8-inch cakes visually in pure SVG, write a live piped plaque message, add candles and gift ribbons, browse signature cakes, pick a relative-day pickup window, and retrieve a QR claim pass backed by localStorage.
- Tone: Warm humanist, artisan patisserie elegance, appetizing, tactile, and calm—evoking whipped meringue, linen bakery boxes, and thoughtful hand-piped craftsmanship.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all bundled assets load over relative static paths with zero source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all patisserie copy, boutique pickup counters, cake size specs, sponge & compote flavor profiles, frosting hex palettes, piping motifs, candle add-ons, signature cakes, pickup windows, and default confirmed order inside src/content.ts.
  - Persist current cake configuration, preorder bag items, selected pickup window, and confirmed pickup orders in localStorage under a namespace derived from [BRAND] slug, with one-click reset in the desktop scenario panel.
  - Provide crisp CSS spring transitions and prefers-reduced-motion media queries that calm candle flame shimmer and stage transitions automatically.

## Variables
- [BRAND] — Patisserie brand name (default: "Crumb & Velvet"). Fictional artisan bakery or patisserie name.
- [NEIGHBORHOOD] — Bakery neighborhood & city (default: "Linden Square, Seattle"). Fictional boutique location shown in the header.
- [SIGNATURE_CAKE] — House signature cake name (default: "Velvet Berry Shortcake"). Flagship celebration cake featured in the menu.
- [BOUTIQUE] — Primary pickup counter name (default: "Linden Flagship Counter"). Main store pickup desk name.
- [BAKE_LEAD] — Minimum fresh-bake notice (default: "24h Fresh-Bake"). Short studio craft badge in the top bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/custom-cake-bakery-preorder-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/custom-cake-bakery-preorder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/custom-cake-bakery-preorder-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
