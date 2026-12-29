---
name: "Barber Grooming Chair Booking Mini App"
rounded: "none"
colors:
  espresso_charcoal_void: "#14110F"
  smoked_walnut_canvas: "#1F1A17"
  roasted_espresso_card: "#2B231E"
  aged_brass_hairline: "#44372E"
  warm_paper_ticket: "#F5EFE4"
  warm_paper_recessed: "#E8DEC9"
  cognac_saddle_leather: "#C67B43"
  burnished_amber_gold: "#E3A765"
  forest_sage_live: "#4EA274"
  bone_ivory_ink: "#F4EDE2"
  warm_ash_muted: "#B0A292"
  espresso_ticket_ink: "#1B1410"
typography:
  editorial_serif_masthead_barber_names_and_ticket_headers: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  service_menus_tactile_controls_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  chair_numbers_prices_durations_and_time_slots: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Dual responsive mobile/mini-program layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px horizontal padding, zero outer frame, zero horizontal overflow, 84px bottom safe clearance above fixed tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural mobile showcase viewport with a 340px companion scenario-control rail separated by a 40px gap."
radius: "32px outer neutral showcase viewport on desktop (0px edge-to-edge on mobile <=640px), 18px service and barber cards, 14px warm-paper ticket notches and slot cells, 9999px filter pills and availability badges."
---

# Barber Grooming Chair Booking Mini App — Design System

## Overview
An interactive mobile-first classic barbershop and master stylist appointment booking mini-program for [BRAND] in [NEIGHBORHOOD]. Delivers a native edge-to-edge mobile shell on <=640px viewports and a sleek neutral framed interactive mobile showcase paired with scenario controls on desktop (1440x900). Features multi-service haircut and beard bundling with automatic duration and price savings, master barber portfolio cards with live chair availability dots, a tactile relative-day and time-slot booking grid, a warm-paper perforated appointment reminder pass, and an 8-stamp loyalty cut counter backed by localStorage.

- Audience: Independent barbershops, craft grooming parlors, boutique salons, and indie builders shipping local-service booking mini-programs and mobile web apps.
- Tone: Refined, warm, heritage craft grooming — unhurried editorial serif elegance paired with crisp modern booking precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Espresso Charcoal Void** `#14110F` — Desktop studio stage backdrop and deep mobile frame shell surround
- **Smoked Walnut Canvas** `#1F1A17` — Primary mobile app background surface and barber portfolio screen
- **Roasted Espresso Card** `#2B231E` — Service menu tiles, barber cards, and selectable time-slot surfaces
- **Aged Brass Hairline** `#44372E` — 1px architectural card borders, dividers, and neutral showcase frame edge
- **Warm Paper Ticket** `#F5EFE4` — High-contrast tactile warm-paper appointment reminder ticket and loyalty stamp card
- **Warm Paper Recessed** `#E8DEC9` — Secondary ticket stub strip, perforated divider backing, and unstamped loyalty wells
- **Cognac Saddle Leather** `#C67B43` — Primary hero accent: selected service chips, active tab bar glow, primary booking CTA, and loyalty wax stamp
- **Burnished Amber Gold** `#E3A765` — Secondary hero accent: bundle savings badge, star ratings, and editorial serif ornaments
- **Forest Sage Live** `#4EA274` — Live chair availability pulse dot and confirmed booking status pill
- **Bone Ivory Ink** `#F4EDE2` — Primary high-contrast headings and labels on dark espresso surfaces
- **Warm Ash Muted** `#B0A292` — Secondary service descriptions, duration tags, and chair metadata
- **Espresso Ticket Ink** `#1B1410` — Crisp WCAG AAA typography printed on Warm Paper ticket and loyalty surfaces

## Typography
- **Editorial serif masthead, barber names, and ticket headers** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Service menus, tactile controls, and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Chair numbers, prices, durations, and time slots** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Dual responsive mobile/mini-program layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px horizontal padding, zero outer frame, zero horizontal overflow, 84px bottom safe clearance above fixed tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural mobile showcase viewport with a 340px companion scenario-control rail separated by a 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn SVG craft artwork in GroomingArt.tsx: crossed straight-razor & alder-leaf brand crest, 4 editorial duotone chiaroscuro SVG master barber medallions, 3 haircut/beard geometric style contour illustrations, perforated paper ticket check-in code, and embossed loyalty wax stamps. Zero external images or stock photography.

## Shapes
- Border radius: 32px outer neutral showcase viewport on desktop (0px edge-to-edge on mobile <=640px), 18px service and barber cards, 14px warm-paper ticket notches and slot cells, 9999px filter pills and availability badges. (token: `none`)

## Components
- Dual-Mode Mobile Shell & Desktop Framed Studio Stage (Mobile <=640px: single full-bleed column (`100vw`, `overflow-x-hidden`). Desktop >=641px: centered horizontal studio flex (`min-h-screen items-center justify-center gap-10 px-8 py-6`) keeping the entire framed mobile showcase and scenario controls comfortably visible inside 1440x900.)
- Book View — Editorial Hero Strip & Bundled Service Menu (Default Screen) (Compact vertical mobile card stack (`12px` gaps, `16px` padding) with 100% crisp readability at `390px` width and zero overflow.)
- Barbers View — Master Barber Portfolio Cards & Style Sheet (Full-width stacked portfolio cards with left 64px SVG medallion and right details + live status pill; slide-up sheet constrained strictly within the mobile frame on desktop or viewport bottom on mobile.)
- Tactile Date & Time Slot Sheet — Chair Reservation Checkout (Scrollable bottom-sheet drawer (`max-h-[88%]`) with fixed header and fixed Cognac Leather confirmation button footer.)
- Ticket View — Warm Paper Perforated Appointment Reminder Pass (Centered full-width warm-paper ticket card framed by generous dark Smoked Walnut breathing room so the warm paper pops unmistakably.)
- Card View — 8-Stamp Loyalty Cut Counter & Grooming Profile (4x2 loyalty stamp grid inside a tactile rounded paper-and-leather card above a clean 2-column grooming notes card.)

## Do's and Don'ts
- Don't: NEVER draw a recognizable commercial smartphone hardware silhouette (no iPhone Dynamic Island, no hardware side buttons, no trademarked OS home-bar clone) — on desktop use a clean neutral architectural glass-and-brass showcase frame paired with interactive scenario controls; on mobile <=640px render 100% edge-to-edge native shell with zero outer frame.
- Don't: NEVER display calendar years (such as 2024, 2025, 2026) or specific calendar month/day dates anywhere on the frontend UI, booking tickets, or visit history; use only relative day labels (Today, Tomorrow, Thu, Fri, Sat) and visit counters (#1–#8).
- Don't: Zero external network requests: no stock photos, no CDN fonts, no external icon URLs, no backend API calls, and no external audio files.
- Don't: Never use plain initials-only circles for master barber cards; always render the bespoke editorial SVG craft medallions in GroomingArt.tsx.
- Don't: Never mention real barbershop chains, commercial grooming brands, booking platforms, or competitor names anywhere in code or copy.
- Don't: Never load with an empty booking bundle, empty ticket tab, or empty loyalty card; pre-populate realistic fictional data immediately and persist changes to localStorage.
- Don't: Never hide elements behind opacity: 0 scroll triggers; ensure zero horizontal overflow at 390x844 and crisp above-the-fold framing at 1440x900.
- Don't: Build minified static output into dist/ with base: './', sourcemap: false, and zero console errors.

## Motion
- Tactile spring transitions (220ms cubic-bezier(0.22, 1, 0.36, 1)) on active tab switch, service bundle summary bar rise, and slide-up booking confirmation sheet.
- Subtle live availability dot pulse (2.4s calm opacity ring) on open barber chairs; disabled cleanly under prefers-reduced-motion.
- Physical wax-stamp drop detent (scale 1.18 -> 0.96 -> 1.0 over 260ms) when adding a loyalty check-in stamp.

## Imagery
100% pure code-drawn SVG craft artwork in GroomingArt.tsx: crossed straight-razor & alder-leaf brand crest, 4 editorial duotone chiaroscuro SVG master barber medallions, 3 haircut/beard geometric style contour illustrations, perforated paper ticket check-in code, and embossed loyalty wax stamps. Zero external images or stock photography.

## Tone
Refined, warm, heritage craft grooming — unhurried editorial serif elegance paired with crisp modern booking precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/barber-grooming-chair-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
