# AI Wardrobe Outfit Stylist Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A true responsive mobile-first PWA (zero fake phone bezel — the viewport itself IS the app) for [BRAND], an expressive tonal-pill AI wardrobe and outfit stylist featuring 16 pre-populated capsule garments drawn as bespoke crisp SVG apparel illustrations, a weather-and-occasion outfit composer, live cost-per-wear analytics, trip packing checklists, and full localStorage persistence.

- Audience: Style-conscious everyday users, capsule wardrobe builders, frequent travelers, and indie app makers launching consumer lifestyle PWAs.
- Goal: Deliver an immediately joyful, pre-populated, tactile wardrobe styling app that feels native on 390px mobile and expansive on 1440px desktop while persisting every garment, wear count, look, and packing check locally.
- Tone: Warm, expressive, tactile, editorial-yet-playful personal styling companion with serene tonal clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts.
  - Import @fontsource/bricolage-grotesque (500, 600, 700, 800), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize brand defaults, 16 initial capsule garments, 3 pre-saved outfits, weather/occasion presets, and 3 trip packing lists in src/content.ts keyed off [BRAND], [BRAND_SLUG], [OWNER_NAME], [DEFAULT_CITY], and [CONTACT_EMAIL].
  - Isolate deterministic AI outfit scoring, palette harmony calculation, and styling tips inside a single mock adapter file src/services/stylistAdapter.ts (zero network calls).
  - Build a reusable crisp SVG apparel renderer in src/components/GarmentArt.tsx supporting distinct silhouettes (trench-coat, blazer, overshirt, turtleneck, cardigan, button-shirt, pleated-trouser, wide-denim, slip-skirt, loafer, sneaker, tote-bag, sunglasses, scarf) tinted dynamically by each item's primary and accent hex colors.
  - Persist wardrobe items, wear logs, saved outfits, active look locks, and trip packing states to localStorage under [BRAND_SLUG]_state_v1 with a Reset Demo Data action.

## Variables
- [BRAND] — App name (default: "Looma"). Short expressive name for the AI wardrobe stylist PWA.
- [BRAND_SLUG] — Storage & app slug (default: "looma"). Lowercase identifier used for localStorage key and export filenames.
- [OWNER_NAME] — Profile first name (default: "Nora"). Fictional wardrobe owner's first name shown in the greeting header.
- [DEFAULT_CITY] — Default weather city (default: "Copenhagen"). City label shown alongside the simulated weather temperature pill.
- [CONTACT_EMAIL] — Support email (default: "hello@looma.example"). App info email shown in the compact settings sheet.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-wardrobe-outfit-stylist-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-wardrobe-outfit-stylist-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-wardrobe-outfit-stylist-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
