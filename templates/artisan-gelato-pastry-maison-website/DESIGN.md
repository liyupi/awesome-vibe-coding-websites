---
name: "Artisan Gelato Pastry Maison Website"
rounded: "none"
colors:
  sunlit_alabaster: "#F7F3EC"
  warm_travertine: "#EFE8DC"
  espresso_umber: "#231A16"
  bronte_pistachio: "#4D6B45"
  amarena_crimson: "#9E2A3B"
  burnished_honey_gold: "#C28D42"
  limestone_hairline: "#DDD3C4"
typography:
  display_headings: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_and_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  nutrition_and_price_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Generous gallery rhythm with max-w-[1320px] container, 24px mobile / 48px desktop horizontal padding, and 88px–120px vertical section spacing separated by crisp 1px #DDD3C4 hairlines."
radius: "Refined sculptural corners: 2px sharp-editorial edges on large photographic frames and index dividers, 12px soft travertine corners on interactive flavor cards and drawers, and 9999px pills for allergen tags and buttons."
---

# Artisan Gelato Pastry Maison Website — Design System

## Overview
A sunlit Milanese artisanal gelato and pastry maison DTC website crafted in an Alabaster Sculptural aesthetic. It combines bespoke macro culinary photography, an interactive 4- or 6-flavor seasonal box builder with live calorie and allergen breakdowns, a regional ingredient provenance dossier, a slide-out tasting bag drawer, and a tasting salon table reservation flow.

- Audience: Design-conscious culinary buyers, neighborhood regulars, gourmet gift shoppers, and travelers booking an afternoon gelato and pastry tasting salon.
- Tone: Warm, sensory, unhurried, and tactile—like a curated Milanese design gallery crossed with a morning pastry counter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Alabaster** `#F7F3EC` — Primary gallery background across all sections
- **Warm Travertine** `#EFE8DC` — Elevated tasting cards, tray wells, and salon surfaces
- **Espresso Umber** `#231A16` — Primary display headlines, body text, and crisp dark buttons
- **Bronte Pistachio** `#4D6B45` — Signature culinary accent in hero botanical ribbon, flavor selection rings, and vegan/origin pills
- **Amarena Crimson** `#9E2A3B` — Secondary vibrant hero accent for seasonal harvest seal, active box summary, and reservation CTA hover
- **Burnished Honey Gold** `#C28D42` — Subtle tasting temperature badges, hairline accents, and numeric callouts
- **Limestone Hairline** `#DDD3C4` — 1px architectural dividers and card outlines

## Typography
- **Display headings** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Body and UI controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Nutrition and price specs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous gallery rhythm with max-w-[1320px] container, 24px mobile / 48px desktop horizontal padding, and 88px–120px vertical section spacing separated by crisp 1px #DDD3C4 hairlines.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three cohesive bespoke sunlit editorial photographs downloaded locally into public/images/: hero.webp (16:9 macro gelato and brioche still life on travertine), craft.webp (4:3 close-up roasted pistachios, hazelnuts, chocolate, and gelato ribbons), and salon.webp (4:3 sunlit Milanese travertine tasting counter interior). All frames share warm morning Mediterranean raking light and alabaster plaster backdrops.

## Shapes
- Border radius: Refined sculptural corners: 2px sharp-editorial edges on large photographic frames and index dividers, 12px soft travertine corners on interactive flavor cards and drawers, and 9999px pills for allergen tags and buttons. (token: `none`)

## Components
- Sticky Maison Header (Fixed 76px full-width bar in translucent Sunlit Alabaster (#F7F3EC/92) with backdrop-blur and 1px bottom Limestone Hairline (#DDD3C4).)
- Sunlit Editorial Split Hero (Asymmetric 12-column desktop split (5 cols typography / 7 cols hero photograph), stacked gracefully on mobile with the hero image immediately prominent above or right below the headline so the first screen carries strong photographic presence.)
- Interactive Seasonal Flavor Box Builder (12-column responsive workbench: 2-column flavor card grid on the left and a sticky Warm Travertine (#EFE8DC) summary column on the right with 1px borders and tabular JetBrains Mono readouts.)
- Morning Pastry Vitrine Strip (4-column architectural card row on desktop (2×2 tablet, 1-column mobile) separated by uniform 1px Limestone Hairline borders on Sunlit Alabaster ground.)
- Ingredient Provenance & Craft Dossier (12-column editorial split (6 cols craft.webp framed at 4:3 with figure caption / 6 cols tabbed dossier in Warm Travertine with JetBrains Mono provenance telemetry).)
- The Tasting Salon & Private Reservation (Asymmetric 12-column gallery block (5 cols salon details & quick slots / 7 cols salon.webp photograph) with generous breathing room.)

## Do's and Don'ts
- Don't: Do not use any backend, live checkout API, external form submission, or third-party booking iframe; simulate bag confirmation and table reservation strictly in local state and localStorage.
- Don't: Do not load Google Fonts, external scripts, analytics, or hotlinked stock photography from Unsplash, Pexels, or Pixabay; download the 3 bespoke .webp images locally into public/images/ and document them in ASSETS.md.
- Don't: Do not emit source maps in production builds or use absolute root paths (/images/...) that break when hosted in a subdirectory; always use relative paths (./images/hero.webp) and Vite base: './'.
- Don't: Do not display calendar dates or years anywhere on the storefront, footer, or menu cards.
- Don't: Do not use real Italian gelateria or pastry brand names, recognizable celebrity chef portraits, or generic food-delivery app discount banners.
- Don't: Do not hide full sections with clip-path or opacity: 0 waiting on IntersectionObserver in a way that leaves content blank; keep all content visible by default.
- Don't: Do not mention VibeFather anywhere in storefront copy other than the optional [CREDIT] footer link.

## Motion
- Subtle entrance fade-and-rise (280ms–480ms cubic-bezier(0.22, 1, 0.36, 1)) on section scroll using IntersectionObserver while keeping content visible by default.
- Tactile scoop-slot pop animation (220ms spring settle) when adding or removing a flavor inside the seasonal box tray.
- Smooth horizontal slide-over transition (300ms ease-out) for both the Tasting Bag drawer and Salon Reservation drawer with translucent backdrop blur.
- Full prefers-reduced-motion fallback disabling transforms and settling transitions immediately.

## Imagery
Three cohesive bespoke sunlit editorial photographs downloaded locally into public/images/: hero.webp (16:9 macro gelato and brioche still life on travertine), craft.webp (4:3 close-up roasted pistachios, hazelnuts, chocolate, and gelato ribbons), and salon.webp (4:3 sunlit Milanese travertine tasting counter interior). All frames share warm morning Mediterranean raking light and alabaster plaster backdrops.

## Tone
Warm, sensory, unhurried, and tactile—like a curated Milanese design gallery crossed with a morning pastry counter.

---
— Prompt by VibeFather · https://vibefather.ai/t/artisan-gelato-pastry-maison-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
