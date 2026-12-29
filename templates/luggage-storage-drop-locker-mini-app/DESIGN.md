---
name: "Luggage Storage Drop Locker Mini-App"
rounded: "full"
colors:
  swiss_daylight_porcelain: "#F4F5F7"
  frosted_transit_glass: "#FFFFFF"
  architectural_grid_hairline: "#DDE1E7"
  swiss_charcoal_ink: "#101318"
  concourse_slate: "#57606F"
  swiss_transit_vermilion: "#E03121"
  transit_emerald: "#0E9F6E"
  glacier_metro_blue: "#0284C7"
  day_cap_amber: "#D97706"
typography:
  brand_mark_screen_titles_hub_headlines_locker_tier_names_and_primary_ctas: { family: "Space Grotesk", weights: [500, 600, 700] }
  hub_access_notes_baggage_fit_guidance_insurance_protection_details_and_lock_instructions: { family: "Inter", weights: [400, 500, 600] }
  open_bay_counts_14_open_locker_dimensions_58x40x35_cm_hourly_meter_totals_bay_ids_b_19_and_keypad_pins: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Disciplined 4px Swiss modular grid inside the 390px viewport: 16px side gutters, 12px card rhythm, 14px frosted module padding, and >=44px touch targets on every map hub pin, filter pill, size card, hourly meter button, unlock control, and bottom tab. Never overlap cards with floating bars: dock CTAs cleanly above the 68px bottom nav with matching scroll padding. On desktop (>640px), generous 40px margins centering a 410px synchronized live booking manifest rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px."
radius: "18px on frosted hub cards, size picker tiles, and unlock QR pass, 12px on vector map container, hourly presets, and bay badges, 9999px on hub filter pills and live availability capsules, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Luggage Storage Drop Locker Mini-App — Design System

## Overview
Build [BRAND], a mobile-first city transit-hub luggage drop-off and smart locker booking mini-program serving [CITY_DISTRICT] with flagship kiosks at [FEATURED_HUB], hourly rates starting at [HOURLY_RATE]/hr, and standard baggage protection up to [INSURANCE_CAP]. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted-daylight architectural mobile viewport container beside a synchronized live locker booking manifest rail. Core workflows include a rich interactive SVG vector neighborhood hub map with live open bay pins, a Carry-On vs Large Trunk dimensional size picker with orthographic SVG locker cutaway, a live hourly rate meter with daily cap logic and insurance badge, and a one-tap bay unlock QR pass — all persisted to localStorage with zero external requests and zero calendar dates.

- Audience: Day-trippers, rail and ferry commuters storing bags between check-out and departure, transit hospitality operators deploying automated locker kiosks, and Swiss minimal mobile UI builders.
- Tone: Swiss International Typographic precision, crisp frosted daylight glass, calm architectural transit-wayfinding clarity, authoritative tabular metering, and sharp Transit Vermilion accents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Swiss Daylight Porcelain** `#F4F5F7` — Primary crisp frosted-daylight architectural canvas for the mobile screen and desktop stage
- **Frosted Transit Glass** `#FFFFFF` — Translucent white hub detail cards, size picker modules, hourly meter card, and unlock QR pass
- **Architectural Grid Hairline** `#DDE1E7` — Precision 1px Swiss borders, map street grid contours, and meter divider lines
- **Swiss Charcoal Ink** `#101318` — Primary display numerals, hub names, centimeter dimensions, and WCAG AAA body text
- **Concourse Slate** `#57606F` — Secondary walking distances, street block labels, rate footnotes, and inactive nav icons
- **Swiss Transit Vermilion** `#E03121` — Signature Swiss accent for active hub pins, selected size highlights, primary booking CTA, and Line A rail trace
- **Transit Emerald** `#0E9F6E` — Open locker bay counters, verified baggage insurance shield, and unlocked bay confirmation state
- **Glacier Metro Blue** `#0284C7` — Secondary transit corridor line, river cartography tint, and Carry-On compartment badge
- **Day-Cap Amber** `#D97706` — Low-bay warning chip (<=4 bays left) and Daily Rate Cap unlocked highlight

## Typography
- **Brand mark, screen titles, hub headlines, locker tier names, and primary CTAs** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Hub access notes, baggage fit guidance, insurance protection details, and lock instructions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Open bay counts (14 Open), locker dimensions (58x40x35 cm), hourly meter totals, bay IDs (B-19), and keypad PINs** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Disciplined 4px Swiss modular grid inside the 390px viewport: 16px side gutters, 12px card rhythm, 14px frosted module padding, and >=44px touch targets on every map hub pin, filter pill, size card, hourly meter button, unlock control, and bottom tab. Never overlap cards with floating bars: dock CTAs cleanly above the 68px bottom nav with matching scroll padding. On desktop (>640px), generous 40px margins centering a 410px synchronized live booking manifest rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn Swiss frosted-daylight SVG cartography and technical illustrations with zero external image fetches. Includes a crisp modular square-bay emblem for [BRAND], a rich 270px-tall interactive Swiss Vector Neighborhood Transit Hub Map featuring architectural blocks, river channel, 3 colored rail/tram corridors, street coordinates, and 5 clickable hub pins with live open bay badges, an orthographic SVG Carry-On vs Large Trunk Locker Dimension Cutaway with suitcase silhouettes and cm callouts, and a deterministic high-contrast SVG Bay Unlock QR matrix.

## Shapes
- Border radius: 18px on frosted hub cards, size picker tiles, and unlock QR pass, 12px on vector map container, hourly presets, and bay badges, 9999px on hub filter pills and live availability capsules, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Swiss Showcase (Mobile <=640px: full-viewport flex column with sticky 56px frosted header, independently scrollable active screen, and fixed 68px frosted Swiss bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 fitting cleanly inside 1440x900.)
- Sticky Frosted Swiss Header & Insurance Readiness Pill (56px sticky frosted header (bg-white/92 backdrop-blur-md border-b border-[#DDE1E7]) with strict single-line alignment and zero wrap at 390px.)
- Interactive Vector Neighborhood Hub Map & Bay Picker (#/map) (Full-bleed-inset 270px interactive SVG map card (rounded-[18px], border-[#DDE1E7]), single-row filter capsules, frosted hub detail card with 3-column bay availability counters, and full-width primary CTA.)
- Carry-On vs Large Trunk Size Picker & Orthographic Diagram (#/sizes) (168px orthographic SVG locker dimension card, stacked frosted size cards with active Vermilion left bar and mono pricing, quick-fit chips, bay count stepper, and primary CTA.)
- Live Hourly Rate Meter & Baggage Insurance Protection (#/meter) (Frosted Swiss meter card with 12-segment bar and preset pills, 2x2 relative drop-off chips (>=44px height), insurance shield card with toggle, mono itemized ledger, and primary CTA.)
- One-Tap Bay Unlock QR & Smart Latch Control (#/unlock) (Centered high-contrast QR pass card with Swiss framing ticks, mono PIN + copy row, bold full-width One-Tap Unlock toggle button, 2-column quick actions, and compact receipt summary.)

## Do's and Don'ts
- Don't: Do NOT use any real luggage storage networks, transit authorities, rail operators, or commercial smart-locker brands; keep every hub, district, transit line, and brand 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist frosted architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels like '4 Hours', 'Drop Now', 'In 30 min', 'Today').
- Don't: Do NOT overlap cards with floating bars or squeeze the opening vector map into a tiny faint graphic; keep the SVG hub map rich, legible, and cleanly separated from scrollable cards.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any neighborhood hub pin on the SVG vector map centers a subtle Swiss Vermilion pulse ring over 200ms and smoothly swaps the open-bay summary card below.
- Switching between Carry-On, Large Trunk, and Oversize sizes smoothly morphs the highlighted locker bay silhouette and centimeter ruler guides inside the orthographic SVG cutaway in 220ms.
- Dragging or stepping the Hourly Rate Meter updates the segmented hour blocks and Day Cap savings badge instantaneously with tabular mono numerals.
- Tapping One-Tap Unlock Bay slides the latch indicator from Charcoal Locked to Transit Emerald Bay Open over 200ms with a subtle expanding ring.
- All map beacon pulses and locker transitions strictly honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn Swiss frosted-daylight SVG cartography and technical illustrations with zero external image fetches. Includes a crisp modular square-bay emblem for [BRAND], a rich 270px-tall interactive Swiss Vector Neighborhood Transit Hub Map featuring architectural blocks, river channel, 3 colored rail/tram corridors, street coordinates, and 5 clickable hub pins with live open bay badges, an orthographic SVG Carry-On vs Large Trunk Locker Dimension Cutaway with suitcase silhouettes and cm callouts, and a deterministic high-contrast SVG Bay Unlock QR matrix.

## Tone
Swiss International Typographic precision, crisp frosted daylight glass, calm architectural transit-wayfinding clarity, authoritative tabular metering, and sharp Transit Vermilion accents.

---
— Prompt by VibeFather · https://vibefather.ai/t/luggage-storage-drop-locker-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
