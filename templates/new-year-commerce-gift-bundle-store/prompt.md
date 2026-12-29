# New Year Commerce Gift Bundle Store

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luxury New Year curated gift-box and seasonal bundle e-commerce flagship for [BRAND], showcasing [COLLECTION_NAME] crafted in [CITY]. Combine warm parchment editorial craft with an interactive visual 5-slot Build-Your-Gift-Box configurator, a live tiered savings progress meter ([TIER_ONE_RULE] and [TIER_TWO_RULE]), a dynamic rolling courier countdown banner computed strictly from the visitor's live clock (zero hardcoded calendar years or fixed calendar dates), curated ready-to-ship bundle cards, an espresso-toned atelier provenance band, and a localStorage-persisted slide-out cart drawer with promo code tester, silk gift-wrap toggle, and instant order receipt preview. Centralize all copy, catalog SKUs, bundle presets, discount thresholds, promo codes, reviews, and FAQ answers in one clean src/content.ts file.

- Audience: Discerning seasonal gift buyers, hospitality hosts, and boutique corporate gifting leads looking for tactile, presentation-ready keepsake gift boxes.
- Goal: Maximize average order value and conversion by guiding shoppers to assemble a multi-item gift box past the $120 (15% off) and $200 (25% off) savings thresholds and preview a complete personalized gift receipt.
- Tone: Warm, tactile, ceremonial luxury editorial — crisp specific provenance details, sensory notes, and restrained confidence without loud discount hype.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve relatively with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Define CSS custom properties in src/index.css for the parchment, vermilion, champagne-gold, espresso, and sage palette, plus a clean @media print stylesheet dedicated to printing the Order Receipt modal cleanly.
  - Centralize all storefront brand metadata, countdown label copy, 5 configurator slot definitions with 3 artisan variants each (15 SKUs total), 3 one-click box presets, 4 ready-to-ship curated bundles, tier discount rules, promo codes, provenance pillars, testimonials, and FAQ items in src/content.ts so merchants can swap everything in 5 minutes.
  - Implement a pure Web Audio API tactile sound synthesizer in src/lib/sound.ts (soft parchment click, brass drawer detent, golden tier-unlock triad chime, wax stamp confirmation thump) initialized strictly on first user gesture with a persistent top-bar mute toggle.
  - Persist the active Build-Your-Gift-Box configuration, cart line items, gift-wrap toggle, applied promo code, and sound mute preference in localStorage under namespaced keys.

## Variables
- [BRAND] — Storefront brand name (default: "Saffron & Gold Provisions"). Fictional luxury gifting and artisanal provisions house.
- [COLLECTION_NAME] — Seasonal gift collection name (default: "New Year Keepsake Collection"). Seasonal campaign title without any calendar year.
- [CITY] — Atelier flagship city (default: "San Francisco, California"). Invented studio headquarters and dispatch city.
- [TIER_ONE_RULE] — First bundle discount tier (default: "Spend $120 for 15% Off"). Threshold and percentage discount for tier one.
- [TIER_TWO_RULE] — Second bundle discount tier (default: "Spend $200 for 25% Off"). Threshold and percentage discount for tier two.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-commerce-gift-bundle-store in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-commerce-gift-bundle-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-commerce-gift-bundle-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
