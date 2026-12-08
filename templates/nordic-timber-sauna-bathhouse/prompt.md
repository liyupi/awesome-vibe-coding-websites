# Nordic Timber Sauna Bathhouse

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tranquil architectural Nordic sauna and cold-plunge thermal bathhouse flagship website for [BRAND] ([FJORD_LOCATION]), anchored by 4 original Nano Banana photographs downloaded from https://media.vibefather.ai/assets/7f020a41-9e65-4bbb-bfde-1c3b16a511ae/. Atmospheric thermal architecture palette: fjord basalt charcoal (#14181C), wet slate surface (#1D242B), warm glowing red cedar (#C98A54), misty northern slate (#8FA3B3), and raw oatmeal linen (#F3EFE8). Sections in serene editorial cadence: (1) Minimal Transparent-to-Slate Sticky Header with clean sauna-slat geometric emblem + [BRAND], links (#architecture, #circuit-planner, #rituals, #sessions), live Fjord Water & Stove Temp telemetry pill ('88°C Cedar · 6°C Fjord'), and 'Reserve Bath' drawer CTA; (2) Full-Bleed Twilight Fjord Hero above the fold at 1440x900 using sauna-hero-fjord-pavilion.webp (glowing vertical-slat cedar pavilion perched on wet basalt pier on right, calm misty fjord negative space on left holding serene Cormorant Garamond serif headline '[HERO_HEADLINE]', concise elevation/water note, 'Reserve a Thermal Session' amber-cedar CTA, and 'Plan Your Contrast Circuit' ghost link); (3) Architectural Spaces & Thermal Chambers (#architecture): monograph 2-photo spread pairing sauna-cedar-benches-interior.webp (Panoramic Aspen & Cedar Stove Room, 88°C) and sauna-basalt-plunge-steam.webp (Honed Basalt Cold Plunge & Steam Basin, 6°C) with interactive chamber temperature/humidity/wood-species tabs; (4) Interactive Contrast-Therapy Heat & Cold Circuit Planner (#circuit-planner): allows guests to select intensity (Gentle Introduction / Classic Nordic 3-Round / Deep Athletic Recovery) and optional Cold Plunge preference (Basalt Pool 8°C vs Open Fjord Steps 5°C), dynamically rendering a 3-round Heat -> Cold -> Rest timeline with exact minute splits, heart-rate calm notes, and an animated SVG thermal wave curve; (5) Aufguss Botanical Steam & Linen Rituals (#rituals): editorial pairing with sauna-linen-birch-ritual.webp detailing birch-leaf whisking, pine-needle steam infusions, and waffle-linen quiet lounge etiquette; (6) Public Sessions & Private Pavilion Pass Cards (#sessions): 3 structured thermal passes (Morning Fjord Dip, Twilight 90-Min Contrast Pass, Private 8-Guest Cedar Pavilion) opening the interactive Reservation Drawer Modal (date window without calendar years, time slot selector, guest count, optional birch whisk add-on, instant booking confirmation persisted in localStorage) + serene minimal footer ([CONTACT_EMAIL]).

- Audience: Architectural bathhouses, Nordic contrast-therapy spas, boutique eco-lodges, and contemporary wellness hospitality operators.
- Goal: Deliver a breathtaking, sensory-calm thermal hospitality flagship where twilight Nordic photography seamlessly leads into a practical contrast-circuit planner and reservation flow.
- Tone: Still, elemental, tactile, deeply architectural — steam, cold sea water, untreated cedar, and quiet northern twilight.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 bathhouse photographs from https://media.vibefather.ai/assets/7f020a41-9e65-4bbb-bfde-1c3b16a511ae/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Centralize architectural chambers, contrast-circuit presets, botanical steam rituals, and pass tiers in src/content.ts; persist active reservations in localStorage.

## Variables
- [BRAND] — Bathhouse name (default: "Kald & Ved"). Fictional Nordic sauna bathhouse name
- [FJORD_LOCATION] — Coastal location label (default: "Lysefjord Pier · Norway"). Fictional Nordic waterfront setting
- [HERO_HEADLINE] — Hero editorial headline (default: "Warm cedar heat beside still northern water."). Serene 6-8 word bathhouse headline
- [CONTACT_EMAIL] — Concierge reservation email (default: "bathhouse@kaldved.example"). Fictional hospitality contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/nordic-timber-sauna-bathhouse in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/nordic-timber-sauna-bathhouse?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/nordic-timber-sauna-bathhouse · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
