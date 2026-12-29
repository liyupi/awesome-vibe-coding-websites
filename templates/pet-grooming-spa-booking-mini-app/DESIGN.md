---
name: "Pet Grooming Spa Booking Mini-App"
rounded: "full"
colors:
  buttercream_ground: "#FFF9EC"
  warm_cream_card: "#FFFFFF"
  honey_linen: "#F9EED3"
  botanical_soft_teal: "#0E7C7B"
  deep_pine_teal: "#0A5858"
  sunlit_marigold: "#F2A42C"
  terracotta_coral: "#E26A54"
  espresso_teal_ink: "#172B2D"
  sage_slate: "#526A6C"
  oat_hairline: "#E8DAC0"
typography:
  display_section_headings: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  body_mini_app_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  prices_durations_pickup_codes: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Mobile inner horizontal padding 16px, vertical section gap 16px, card padding 16px, bottom nav clearance 84px, minimum interactive touch target 44px x 44px. On desktop (>=1024px), a 1280px max-width studio showcase grid pairs a 380px scenario control rail with a centered 402px x 820px architectural framed mobile viewport card separated by 40px gap."
radius: "Generous friendly geometry: 28px outer architectural viewport frame on desktop, 22px hero and tracker cards, 18px pet profile and package cards, 14px time-slot tiles, and 999px pills for add-on chips, mini-program capsule controls, and CTA buttons."
---

# Pet Grooming Spa Booking Mini-App — Design System

## Overview
An interactive mobile-first pet grooming spa, bath package, and daycare booking mini-app for [BRAND] ([STUDIO_DISTRICT]). Runs edge-to-edge as a native mini-program on mobile (<=640px) and inside a sleek architectural framed interactive mobile stage with scenario controls on desktop (1440x900). Features switchable multi-pet profile cards with custom geometric SVG pet portraits, a coat-type and spa add-on package configurator, named groomer and time-slot booking with confirmation bottom sheets, and an interactive 5-step live grooming progress tracker.

- Audience: Urban pet parents booking recurring baths, coat trims, and calm half-day daycare sessions for dogs and cats from their phones.
- Tone: Warm, reassuring, joyful, and craft-forward consumer hospitality with crystal-clear pricing and tactile mini-program polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Buttercream Ground** `#FFF9EC` — Primary mobile app canvas and warm editorial desktop stage ground
- **Warm Cream Card** `#FFFFFF` — Elevated surface for pet cards, package sheets, groomer tiles, and tracker steps
- **Honey Linen** `#F9EED3` — Soft tonal container fill for pet badge medallions, slot chips, and desktop stage backdrop accents
- **Botanical Soft Teal** `#0E7C7B` — Primary brand accent for hero feature card, active tabs, CTAs, and active tracker nodes
- **Deep Pine Teal** `#0A5858` — Pressed/hover teal state and rich tonal contrast layer inside the hero card
- **Sunlit Marigold** `#F2A42C` — Secondary warm accent for hero sunlight ribbons, coat badges, star ratings, and step badges
- **Terracotta Coral** `#E26A54` — Warm status accent for live session pulse dot, heart favorites, and add-on savings tags
- **Espresso Teal Ink** `#172B2D` — Primary high-contrast heading and body text (>11:1 contrast on Buttercream)
- **Sage Slate** `#526A6C` — Muted secondary labels, helper notes, and metadata text
- **Oat Hairline** `#E8DAC0` — Subtle 1px warm borders separating cards, bottom bar, and sheet controls

## Typography
- **Display & Section Headings** — Bricolage Grotesque (OFL), weights 600/700/800. Self-host the font files.
- **Body & Mini-App UI Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Prices, Durations & Pickup Codes** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Mobile inner horizontal padding 16px, vertical section gap 16px, card padding 16px, bottom nav clearance 84px, minimum interactive touch target 44px x 44px. On desktop (>=1024px), a 1280px max-width studio showcase grid pairs a 380px scenario control rail with a centered 402px x 820px architectural framed mobile viewport card separated by 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn geometric SVG artwork with zero external image requests: bespoke multi-layered rounded geometric vector portraits for each pet (Shiba Inu Mochi, Apricot Toy Poodle Pippin, Blue British Shorthair cat Bramble, plus 4 selectable vector pet avatar presets when adding a new pet), geometric botanical towel/bubble hero illustration inside the featured teal-and-marigold spa card, original illustrated vector studio medallions for the 4 named senior groomers, and bespoke animated SVG vignettes for each of the 5 grooming tracker stages.

## Shapes
- Border radius: Generous friendly geometry: 28px outer architectural viewport frame on desktop, 22px hero and tracker cards, 18px pet profile and package cards, 14px time-slot tiles, and 999px pills for add-on chips, mini-program capsule controls, and CTA buttons. (token: `full`)

## Components
- Responsive Dual-Stage Container (On <=640px: block w-full min-h-dvh bg-[#FFF9EC] overflow-x-hidden. On >=1024px: min-h-screen w-full bg-[#F7ECD4] with soft radial buttercream glow, centered flex/grid container (max-w-[1160px] mx-auto px-8 py-6 items-center justify-center gap-10) holding the left 380px scenario control card and the right 402px x 820px scrollable mobile app viewport.)
- Mini-Program Sticky Top Bar (Sticky top bar (56px height, px-4) with translucent #FFF9EC/92 backdrop-blur and 1px #E8DAC0 bottom hairline; left brand lockup + right rounded-full pill capsule (border #E8DAC0, bg-white).)
- Switchable Multi-Pet Profile Ribbon (Horizontal snap-scroll flex strip (gap-3, px-4, zero page-level horizontal overflow) of 148px-wide rounded-[18px] cards on white surface; selecting any pet immediately updates personalized pricing, recommended packages, and active tracker header across the app.)
- Live Grooming Session Banner (Full-width rounded-[18px] card inside px-4 with Honey Linen (#F9EED3) background, 1px #E8DAC0 border, live pulse dot, 5-bar progress strip in #0E7C7B, and compact right chevron button.)
- Featured Two-Tone Spa Hero Card (Rounded-[22px] card (p-5, mx-4) with layered radial teal gradient (#0E7C7B to #0A5858), crisp SVG artwork anchored top-right, high-contrast white headline and marigold pill CTA.)
- Quick Service & Daycare Bento Grid (2-column CSS grid (grid-cols-2 gap-3 px-4) of white rounded-[18px] cards with 1px #E8DAC0 borders and generous tap targets (>=44px), followed by a compact 4-tab persistent bottom navigation bar (Home, Book, Tracker, Pets) fixed to the bottom of the mobile shell.)

## Do's and Don'ts
- Don't: Never draw a recognizable commercial smartphone hardware silhouette, camera notch, dynamic island, side volume buttons, or branded OS signal/battery status bar around the desktop showcase frame — use a clean architectural rounded viewport container only.
- Don't: Never allow horizontal overflow on 390x844 mobile or show desktop showcase padding/sidebars on <=640px screens; <=640px must be 100% edge-to-edge native mobile app layout.
- Don't: Never display any calendar years, formatted dates, or month names anywhere on the frontend UI — use relative labels only (Today, Tomorrow, This Weekend, Morning, Every 4 weeks).
- Don't: Never mention any real pet-care brand, booking platform, marketplace, or third-party app name.
- Don't: Never load external fonts, external images, CDN scripts, or backend APIs; bundle every font via Fontsource and draw all portraits, badges, and illustrations purely in inline SVG.
- Don't: Never emit source maps in production build (build.sourcemap: false) or use absolute root asset URLs (always set base: './').
- Don't: Never hide page content with opacity: 0 or clip-path waiting for IntersectionObserver triggers; every visible element must render immediately by default.
- Don't: Never use VibeFather inside app copy or variable defaults (only the subtle optional [CREDIT] link in the studio footer).

## Motion
- Spring-detent press feedback (scale 0.97 on active, 160ms cubic-bezier(0.22, 1, 0.36, 1)) on pet cards, package rows, add-on chips, and time slots.
- Smooth tab indicator glide (240ms ease-out) and subtle fade-slide view swap (180ms translateY 8px -> 0) between Home, Book, Tracker, and Pets screens.
- Bottom-sheet slide-up drawer (260ms cubic-bezier(0.16, 1, 0.3, 1)) with soft scrim backdrop for Booking Summary confirmation and Add Pet creation.
- Ambient bespoke SVG stage animations in the 5-step Grooming Tracker (rising translucent soap bubbles in Bath, gentle warm air arcs in Blow Dry, soft twinkle sparkles in Trim, pulsing botanical leaf aura in Paw Balm, celebratory confetti ribbon burst in Ready for Pickup) — all paused cleanly under prefers-reduced-motion.

## Imagery
100% crisp code-drawn geometric SVG artwork with zero external image requests: bespoke multi-layered rounded geometric vector portraits for each pet (Shiba Inu Mochi, Apricot Toy Poodle Pippin, Blue British Shorthair cat Bramble, plus 4 selectable vector pet avatar presets when adding a new pet), geometric botanical towel/bubble hero illustration inside the featured teal-and-marigold spa card, original illustrated vector studio medallions for the 4 named senior groomers, and bespoke animated SVG vignettes for each of the 5 grooming tracker stages.

## Tone
Warm, reassuring, joyful, and craft-forward consumer hospitality with crystal-clear pricing and tactile mini-program polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/pet-grooming-spa-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
