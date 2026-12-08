# Architectural Specialty Coffee Roastery

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An architectural specialty coffee roastery and tasting-bar flagship website for [BRAND] ([CITY_ORIGIN]) anchored by 5 custom-generated Nano Banana photographs downloaded from https://media.vibefather.ai/assets/6d053427-0732-4bce-9bb7-01008ea97c0a/. Warm architectural palette: limewashed stone (#F6F3EC), honed travertine (#EAE4D7), roasted espresso umber (#231A14), sun-baked terracotta (#B85D3B), and washed sage (#5B6E58). Sections in exact rhythm: (1) Quiet Sticky Editorial Header with minimal pour-over vessel emblem + [BRAND], links (#lots, #craft, #brew-lab, #subscription, #tasting-bar), 'Book Tasting' button, and live Roast Bag counter opening the slide-over cart drawer; (2) Full-Bleed Architectural Hero above the fold at 1440x900 using coffee-hero-tasting-bar.webp (travertine bar with amber carafe on right third, calm morning plaster negative space on left holding serene serif headline '[HERO_HEADLINE]', concise elevation/roast descriptor, 'Explore Micro-Lots' primary button, and 'Brew Ratio Lab' ghost link); (3) Single-Origin Micro-Lot Explorer (#lots): filter tabs (All / Washed / Natural / Honey) across 6 fictional high-elevation micro-lots (e.g. Gedeb Halo Beriti, Huila El Mirador, Tarrazu Las Lajas, Kirinyaga Peaberry, Boquete Volcan, Sidama Daye) with altitude, varietal, 5-axis SVG Flavor Radar (Floral, Citrus, Stone Fruit, Cocoa, Sweetness), grind selector (Whole Bean / Pour-Over / Espresso), and working 'Add to Roast Bag' persisted in localStorage; (4) Small-Batch Drum Craft & Roast Progression Editorial Spread (#craft): asymmetric 2-image visual story pairing coffee-drum-roaster-craft.webp and coffee-origin-beans-triptych.webp with an interactive 3-stage Roast Progression toggle (Green Raw -> Light Nordic -> Medium Chestnut) updating first-crack temperature, development %, and cup profile; (5) Interactive Pour-Over Brew Ratio & Extraction Lab (#brew-lab): paired with coffee-pourover-bloom-macro.webp — sliders for Coffee Dose (12g-36g), Brew Ratio (1:14 to 1:18), and Water Temp (88-96C) outputting exact Water Target (ml), Bloom Pour weight, 3 timed pour stages, and an interactive live SVG Pour-Over Temperature/Extraction curve; (6) Standing Roaster's Subscription Builder (#subscription): paired with coffee-minimal-pouches-shelf.webp — select Roast Profile (Filter Light / Espresso Balance / Explorer Mix), Bag Count (1-3 bags), and Cadence (Weekly / Bi-Weekly / Monthly) with live savings % calculation and one-click 'Add Subscription to Bag'; (7) Tasting Room Architecture & Reservation Modal (#tasting-bar): quiet visiting hours, travertine bar flight menu, interactive seat booking drawer modal, and clean minimal footer ([CONTACT_EMAIL], zero calendar years).

- Audience: Specialty coffee roasters, boutique tasting bars, direct-trade micro-lot importers, and architectural hospitality lifestyle brands.
- Goal: Deliver an unmistakably tactile, high-conversion specialty coffee flagship where editorial photography meets genuinely useful brew-ratio tools and smooth cart/subscription UX.
- Tone: Serene, tactile, terroir-obsessed, unhurried — architectural monograph meets Kyoto third-wave coffee craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 5 coffee photographs from https://media.vibefather.ai/assets/6d053427-0732-4bce-9bb7-01008ea97c0a/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Centralize micro-lot catalog, flavor radar data, roast progression stages, brew-lab formulas, and subscription tiers in src/content.ts; persist Roast Bag in localStorage.

## Variables
- [BRAND] — Roastery brand name (default: "Kama Coffee Lab"). Fictional specialty coffee roastery name
- [CITY_ORIGIN] — Roastery city (default: "Kyoto & Copenhagen"). Roastery architectural location
- [HERO_HEADLINE] — Hero editorial headline (default: "High-altitude lots roasted for quiet mornings."). Calm 6-8 word specialty coffee headline
- [CONTACT_EMAIL] — Roastery contact email (default: "tasting@kamacoffeelabs.example"). Fictional roastery email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-specialty-coffee-roastery in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-specialty-coffee-roastery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-specialty-coffee-roastery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
