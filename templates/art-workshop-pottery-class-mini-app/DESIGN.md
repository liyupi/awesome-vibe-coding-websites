---
name: "Art Workshop Pottery Class Mini-App"
rounded: "full"
colors:
  raw_stoneware_washi: "#F4EFE7"
  unbleached_linen_card: "#FAF7F1"
  clay_dust_atelier_wash: "#E8E0D3"
  kiln_iron_charcoal: "#231F1B"
  ash_glaze_stone: "#6F655B"
  terracotta_bisque_clay: "#A94E32"
  celadon_glaze_sage: "#5A7665"
  shino_ochre_glaze: "#B88642"
typography:
  atelier_wordmark_editorial_screen_titles_workshop_names_and_glaze_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  class_descriptions_slot_buttons_solo_duo_bundle_controls_and_pickup_steps: { family: "DM Sans", weights: [400, 500, 600, 700] }
  firing_temperatures_1220_c_kiln_batch_ids_k_108_bench_seats_left_and_bundle_savings: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Unhurried 4px editorial craft grid inside the 390px viewport: 16px horizontal gutters, 14px vertical card rhythm, 14px card internal padding, 1px hairline clay borders (#231F1B at 10% opacity), and >=44px tap targets on every discipline chip, weekend slot pill, glaze swatch tile, Solo/Duo toggle, and bottom nav tab. On desktop (>640px), generous 40px viewport padding centering a 410px atelier overview rail and a 390px minimalist mobile viewport shell separated by 52px."
radius: "18px on workshop cards, glaze preview stage, and kiln pickup cards, 12px on craft vignette frames and slot buttons, 9999px on ceramic glaze test tiles, discipline pills, and Ready-for-Pickup badges, and 34px clean outer corner radius on the desktop architectural viewport shell."
---

# Art Workshop Pottery Class Mini-App — Design System

## Overview
Build [BRAND], a mobile-first weekend pottery wheel, rug-tufting, and soy-candle craft workshop booking mini-app located at [STUDIO_QUARTER], guided by [LEAD_MAKER], with [SOLO_PRICE] single seats and [DUO_DISCOUNT] paired tickets. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized studio overview rail. All class slot selections, interactive ceramic glaze colorway preferences, solo/duo ticket bookings, and kiln-firing ready-for-pickup statuses persist to localStorage with zero external network calls.

- Audience: Weekend craft enthusiasts booking pottery wheel, rug-tufting, or candle workshops with friends, ceramicists managing studio kiln pickups, and creative workshop founders.
- Tone: Wabi-sabi tranquility, warm tactile paper, editorial craft magazine poise, unhurried and handmade.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Raw Stoneware Washi** `#F4EFE7` — Primary warm wabi-sabi paper background inside the mobile viewport
- **Unbleached Linen Card** `#FAF7F1` — Elevated workshop cards, glaze swatch studio stage, booking receipts, and kiln status cards
- **Clay Dust Atelier Wash** `#E8E0D3` — Desktop architectural backdrop, inset SVG craft vignettes, and soft tactile pill wells
- **Kiln Iron Charcoal** `#231F1B` — Primary Cormorant Garamond headings, active tabs, firing specs, and WCAG AAA body text
- **Ash Glaze Stone** `#6F655B` — Secondary instructor notes, firing cone metadata, seat counts, and inactive tab labels
- **Terracotta Bisque Clay** `#A94E32` — Primary Reserve Bench CTAs, active kiln firing ember indicator, Duo Discount badges, and glaze highlights
- **Celadon Glaze Sage** `#5A7665` — Ready-for-Pickup kiln confirmation badges, confirmed studio passes, and ceramic glaze showcase accent
- **Shino Ochre Glaze** `#B88642` — Soy-candle warmth tags, rug-tufting accents, glaze rim highlights, and limited-seat pills

## Typography
- **Atelier wordmark, editorial screen titles, workshop names, and glaze titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Class descriptions, slot buttons, Solo/Duo bundle controls, and pickup steps** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Firing temperatures (1220°C), kiln batch IDs (#K-108), bench seats left, and bundle savings** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Unhurried 4px editorial craft grid inside the 390px viewport: 16px horizontal gutters, 14px vertical card rhythm, 14px card internal padding, 1px hairline clay borders (#231F1B at 10% opacity), and >=44px tap targets on every discipline chip, weekend slot pill, glaze swatch tile, Solo/Duo toggle, and bottom nav tab. On desktop (>640px), generous 40px viewport padding centering a 410px atelier overview rail and a 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn tactile wabi-sabi SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist pottery-wheel & kiln-arch SVG emblem for [BRAND], 3 bespoke craft discipline SVG vignettes (pottery wheel with concentric throwing grooves, wooden rug-tufting frame with wavy wool yarn tufts, stoneware soy-candle vessel with dried cedar sprig), an interactive multi-layer SVG Stoneware Vessel Glaze Studio supporting 4 vessel forms x 5 authentic ceramic glaze colorways + dipped rim accents, a 4-stage visual Kiln Firing Timeline diagram, and a deterministic SVG Shelf Pickup QR pass.

## Shapes
- Border radius: 18px on workshop cards, glaze preview stage, and kiln pickup cards, 12px on craft vignette frames and slot buttons, 9999px on ceramic glaze test tiles, discipline pills, and Ready-for-Pickup badges, and 34px clean outer corner radius on the desktop architectural viewport shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px warm-paper header, scrollable main screen, and fixed 68px bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.)
- Sticky Atelier Masthead & Kiln Ready Pill (58px sticky header (bg-[#F4EFE7]/94 backdrop-blur-md border-b border-[#231F1B]/10) with crisp alignment and zero wrap at 390px.)
- Weekend Craft Workshops & Slot Picker (#/classes) (Discipline filter strip above 14px-gapped editorial linen cards with 1px hairline borders, custom SVG vignettes, and inline tappable slot pills.)
- Interactive Ceramic Glaze Colorway Swatch Studio (#/glaze) (Vessel silhouette tabs, 220px live SVG stoneware preview stage, 5 circular ceramic test-tile swatches with ring highlights, rim chips, and glaze spec card.)
- Solo / Duo Ticket Bundle Checkout & Slot Confirmation (#/book) (Selected craft + glaze mini recap card, horizontal slot picker pills, side-by-side Solo vs. Duo bundle comparison cards, optional add-on switches, and itemized booking CTA.)
- Kiln-Firing Ready-for-Pickup Status Card & Studio Passes (#/kiln) (Prominent Ready-for-Pickup status card with 4-stage horizontal kiln stepper, pickup window chips + SVG QR block, secondary active kiln card, and confirmed studio passes list.)

## Do's and Don'ts
- Don't: Do NOT use any real pottery studios, ceramic supply companies, fragrance brands, craft chains, or commercial super-app names; keep every studio, glaze, instructor, and class 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels such as 'This Sat · 10:30', 'Sun Afternoon · 14:00', 'Today 16:00–19:00', 'Ready on Shelf B-04').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Selecting a ceramic glaze colorway swatch smoothly cross-fades the stoneware vessel SVG gradient, iron speckle pattern, and kiln sheen over 260ms cubic-bezier(0.22, 1, 0.36, 1).
- Switching vessel silhouettes (Tea Bowl / Bud Vase / Pour-Over Mug / Serving Pitcher) transitions the ceramic form smoothly without layout shift.
- Toggling Solo vs. Duo Ticket Bundle triggers a crisp 180ms savings pill pop and smoothly updates the live bundle receipt total.
- Advancing a kiln piece or confirming a pickup window animates the 4-stage firing bar into Celadon Glaze Sage over 240ms.
- All transitions and kiln ember glow pulses respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn tactile wabi-sabi SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist pottery-wheel & kiln-arch SVG emblem for [BRAND], 3 bespoke craft discipline SVG vignettes (pottery wheel with concentric throwing grooves, wooden rug-tufting frame with wavy wool yarn tufts, stoneware soy-candle vessel with dried cedar sprig), an interactive multi-layer SVG Stoneware Vessel Glaze Studio supporting 4 vessel forms x 5 authentic ceramic glaze colorways + dipped rim accents, a 4-stage visual Kiln Firing Timeline diagram, and a deterministic SVG Shelf Pickup QR pass.

## Tone
Wabi-sabi tranquility, warm tactile paper, editorial craft magazine poise, unhurried and handmade.

---
— Prompt by VibeFather · https://vibefather.ai/t/art-workshop-pottery-class-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
