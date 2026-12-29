# Mobile Smart Search Filter Chips Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Sticky Search Bar & Multi-Filter Chip Tray UI component for [BRAND] centered on a bright frosted-daylight studio canvas (#F5F7FA). Inside a crisp mobile card container with zero fake phone bezel and zero outer page chrome, it features a focus-morphing search input with instant clear pill, spring-animated Category, Price, and Rating filter chips with a live active count badge and quick reset button, sticky header elevation while scrolling, and instant live filtered result rows with crisp geometric SVG icons and optional gesture-unlocked Web Audio micro-clicks.

- Audience: Mobile product designers, frontend engineers, and design-system teams crafting high-conversion mobile search bars, filter trays, and catalog discovery sheets.
- Goal: Present one singular, museum-grade standalone frosted-daylight mobile sticky search and multi-filter chip bar component centered on a pure #F5F7FA stage, opening in its active filtered state with live interactive search, spring chips, active count badge, and instant TSX/CSS code export.
- Tone: Frosted daylight, calm minimalist workspace craft, crisp architectural legibility, tactile and effortless.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults ([BRAND], [SEARCH_PLACEHOLDER], [CATALOG_LABEL], [ACCENT_HEX], [CURRENCY_SYMBOL]), the 10-item fictional catalog (each with id, name, category, materialNote, price, rating, reviewCount, deliveryBadge, and iconKind), category/price/rating chip definitions, accent presets, state presets, and clean copyable TSX/CSS snippets inside src/content.ts.
  - Isolate subtle procedural Web Audio API tactile micro-click and soft chip-snap sounds inside src/lib/sound.ts, strictly initialized on user gesture and muted by default.
  - Organize modular components cleanly: src/components/SmartSearchFilterCard.tsx (sticky frosted header, focus-morphing search input, spring filter chip tray, active count badge, quick reset button, and live animated filtered result rows), src/components/CatalogGlyph.tsx (custom crisp geometric SVG thumbnail artwork per item category), and src/components/StageControls.tsx (floating fixed bottom-4 right-4 Controls & Code pill with mandatory data-vf-stage-chrome).

## Variables
- [BRAND] — Fictional catalog brand name (default: "KinoShelf"). Invented minimalist studio-goods brand shown subtly in the card micro-header.
- [SEARCH_PLACEHOLDER] — Search bar placeholder copy (default: "Search lamps, ceramics, audio..."). Concise placeholder inside the focus-morphing mobile search input.
- [CATALOG_LABEL] — Catalog section micro-label (default: "Studio Objects"). Short 2-word label displayed beside the live matching count.
- [ACCENT_HEX] — Primary active chip accent hex (default: "#2563EB"). Primary frosted-daylight active chip fill, focus ring, and count badge accent color.
- [CURRENCY_SYMBOL] — Currency prefix symbol (default: "$"). Currency symbol used on price filter chips and live filtered result row prices.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-smart-search-filter-chips-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-smart-search-filter-chips-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-smart-search-filter-chips-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
