# Personal Wardrobe Capsule Outfit App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a minimalist luxury capsule wardrobe organizer, interactive 3-slot outfit mix-and-match lookbook studio, cost-per-wear ROI tracker, and smart trip packing capsule web app. Users browse and filter an 18-piece curated wardrobe across Outerwear, Tops, Trousers, Footwear, and Accessories, log wears with one tap, compose outfits while watching an automatic color-harmony palette meter score undertone and tonal balance, analyze cost-per-wear rankings, and generate interchangeable travel packing checklists persisted to localStorage.

- Audience: Design-conscious professionals, minimalist dressers, stylists, and frequent travelers who want a calm editorial companion to organize a high-utility capsule wardrobe on phone, tablet, and desktop.
- Goal: Deliver an immediately interactive, pre-populated editorial PWA where studio flat-lay photography anchors the first screen, every wear increment dynamically updates cost-per-wear telemetry everywhere using one single source of truth, and mixing garments feels tactile and visually illuminating.
- Tone: Quiet luxury, architectural, editorial, warm, and disciplined — like a Copenhagen tailoring lookbook printed on matte travertine paper with crisp technical garment notes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets and public/images/*.webp resolve cleanly under any subpath with no source maps emitted.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure font-display, font-sans, and font-mono in tailwind.config.js.
  - Download the 3 generated studio flat-lay WebP photographs into public/images/ (flatlay-outerwear-look.webp, flatlay-linen-capsule.webp, flatlay-travel-edit.webp), reference them via relative paths './images/...' so Vite serves them locally with zero hotlinks, and record them in ASSETS.md.
  - Centralize all brand variables ([BRAND], [BRAND_SLUG], [TAGLINE], [CURRENCY_SYMBOL], [TARGET_CPW]), the 18 curated starter garments, 3 editorial saved lookbook edits, trip preset templates, and copy inside one clean src/content.ts file.
  - Implement deterministic HSL/RGB color-harmony scoring inside src/lib/harmony.ts so the Lookbook Studio calculates real neutral anchor ratios, warm/cool undertone cohesion, tonal contrast spread, and harmony archetype names from any garment combination.
  - Implement localStorage persistence under key `${BRAND_SLUG}_wardrobe_v1` inside src/storage/wardrobeStore.ts with defensive fallback, single-source-of-truth derived metrics (total capsule value, average cost-per-wear, total wears, category breakdown), and a clean reset helper.
  - Use hash-based view routing (#/, #/lookbook, #/value, #/packing) synced with window.location.hash so direct navigation and browser history work seamlessly from static files.

## Variables
- [BRAND] — App name (default: "Atelier Closet"). Short fictional editorial wardrobe app name shown in the navigation rail, mobile header, and document title.
- [BRAND_SLUG] — Storage identifier slug (default: "atelier-closet"). Lowercase hyphenated slug used for localStorage keys and copied packing list headers.
- [TAGLINE] — Editorial subtitle (default: "Fewer pieces, finer harmony, measured by wear"). Short quiet-luxury motto displayed beneath the brand lockup.
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Currency symbol used across purchase prices and cost-per-wear telemetry (e.g. $, €, £).
- [TARGET_CPW] — Target cost per wear (default: "10"). Default cost-per-wear goal benchmark used in ROI progress bars and leaderboards.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/personal-wardrobe-capsule-outfit-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/personal-wardrobe-capsule-outfit-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/personal-wardrobe-capsule-outfit-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
