# Fresh Flower Bouquet Express Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first same-day artisan bouquet builder, handwritten gift-card studio, and chilled floral express delivery mini-program for [BRAND] in [ATELIER_DISTRICT]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a warm alabaster architectural framed mobile viewport alongside an interactive quick-scenario showcase deck.

- Audience: Thoughtful gift-givers, design-conscious shoppers, and boutique floral atelier operators who want bespoke stem composition, tactile handwritten gift notes, transparent 2-hour express windows, and live chilled courier tracking.
- Goal: Let shoppers visually compose a custom bouquet from stems, wrap papers, and satin ribbons in real time, preview a handwritten wax-seal gift card, choose a 2-hour express delivery window, place an order via slide-up checkout, and track chilled studio delivery persisted in localStorage.
- Tone: Sculptural, tactile, sunlit, poetic, and quietly luxurious—like a linen-bound botanical print atelier turned into a joyful pocket gifting ritual.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve over relative paths with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700 and 500-italic/600-italic), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly inside src/main.tsx.
  - Centralize all florist copy, atelier metadata, botanical stems, curated bouquet presets, wrap papers, ribbon tints, wax seals, 2-hour delivery slots, note templates, and saved recipients inside src/content.ts so variable swaps cleanly rewrite every view.
  - Persist custom stem quantities, wrap paper, ribbon color, handwritten gift card copy, wax seal choice, express delivery slot, active delivery tracking step, and saved recipients in localStorage under a namespace derived from [BRAND], with a one-click reset inside the desktop showcase panel.
  - Craft layered pure SVG botanical blooms and warm-paper hairline borders with strict WCAG AA contrast and full prefers-reduced-motion support that pauses ambient canvas light particles gracefully.

## Variables
- [BRAND] — Florist atelier brand name (default: "PetalCraft Florist"). Fictional boutique floral studio or express florist name.
- [ATELIER_DISTRICT] — Studio neighborhood & city (default: "Mercer Row, Boston"). Fictional studio street and city shown in the top header.
- [SIGNATURE_BOUQUET] — Featured signature bouquet name (default: "Dawn Peony Study"). Default pre-selected curated bouquet composition.
- [DELIVERY_PROMISE] — Same-day express courier promise (default: "2-Hour Chilled Express"). Express delivery guarantee displayed in status pills.
- [BLOOM_ORIGIN] — Fresh harvest studio badge (default: "Morning Cut · Fresh Batch"). Freshness caption shown in the atelier status strip.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fresh-flower-bouquet-express-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fresh-flower-bouquet-express-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fresh-flower-bouquet-express-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
