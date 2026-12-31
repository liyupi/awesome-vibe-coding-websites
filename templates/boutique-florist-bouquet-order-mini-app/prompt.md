# Boutique Florist Bouquet Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luxury warm-paper editorial mobile-first web app for [BRAND], an independent botanical florist studio in [NEIGHBORHOOD], [CITY] led by head designer [CURATOR]. The mini-app enables customers to browse curated seasonal arrangements, compose bespoke hand-tied bouquets stem by stem with real-time color harmony analysis, pair Japanese linen or mulberry kraft wraps with silk ribbons, preview a handwritten calligraphic gift-note card, schedule same-day courier delivery or studio pickup, and manage orders in a localStorage-backed bag—rendered natively across mobile, tablet, and desktop viewports with zero fake phone frames.

- Audience: Design-conscious gift givers, local hospitality hosts, and botanical enthusiasts ordering same-day bespoke hand-tied bouquets in [CITY].
- Goal: Guide visitors effortlessly from seasonal floral discovery to tactile bouquet customization, calligraphic note writing, and confident same-day courier order placement.
- Tone: Quiet, tactile, botanical-editorial luxury—warm and unhurried like a fine-paper florist monograph, grounded with crisp pricing, honest stem notes, and effortless interactive clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/caveat (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all bundled JS, CSS, fonts, and public/images/* assets resolve cleanly via relative paths from static hosting.
  - Import self-hosted Fontsource CSS in src/main.tsx: @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic, 500-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), @fontsource/caveat (400, 500, 600), and @fontsource/jetbrains-mono (400, 500). Never load external CDN fonts.
  - Keep every piece of studio copy, curated bouquet catalog, seasonal stem metadata, wrapping fabrics, silk ribbons, gift-note templates, courier zones, relative delivery windows, care accordion items, and pre-populated seed data inside one cleanly typed src/content.ts file, parameterized by the template variables.
  - Create a dedicated src/storage.ts persistence module wrapping localStorage with safe JSON fallback and initial realistic seed data (1 curated bouquet + 1 custom bouquet in the bag, 2 saved custom recipes, and 1 recent delivered studio order) so no view ever opens blank.
  - Use hash-based client routing (#/, #/compose, #/studio, #/bag) synchronized with window.location.hash so direct links and browser back/forward work cleanly; default empty or unknown hashes to #/.
  - Download the 3 VibeFather editorial botanical photographs listed in Assets into public/images/ during project setup, reference them via ./images/<file>.webp, and record them in ASSETS.md at the project root.

## Variables
- [BRAND] — Florist studio name (default: "Atelier Petal"). Fictional artisanal floral studio name displayed in the masthead, rail, order tickets, and embossed card seal.
- [CITY] — Delivery city (default: "Portland"). City served by the florist's same-day courier fleet.
- [NEIGHBORHOOD] — Flagship studio district (default: "Cedar Lane Studio"). Invented street or neighborhood for studio pickup and footer address.
- [CURATOR] — Head floral designer (default: "Maren Sato"). Fictional founder or lead florist credited on the Studio craft note and bouquet signature tags.
- [CURRENCY] — Display currency code (default: "USD"). Three-letter currency code (USD, GBP, EUR) paired with formatted prices across stems, wraps, and bag totals.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boutique-florist-bouquet-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boutique-florist-bouquet-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boutique-florist-bouquet-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
