---
name: "Shared Powerbank Rental Map Mini-App"
rounded: "full"
colors:
  porcelain_daylight_mist: "#F4F7F6"
  frosted_alabaster_glass: "#FFFFFF"
  tonal_sage_well: "#E7EFEA"
  volt_charge_emerald: "#00B87C"
  deep_forest_ink: "#0E1B16"
  slate_mineral_ink: "#556760"
  kinetic_citrus_amber: "#F59E0B"
  transit_beacon_blue: "#2563EB"
  daylight_hairline: "#D6E1DC"
typography:
  display_headers_kiosk_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_copy_touch_controls: { family: "Inter", weights: [400, 500, 600] }
  timers_slot_counters_fare_meters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy native mobile spacing on <=640px with 14px floating card insets, 12px vertical rhythm, >=44px touch targets, and a 68px frosted bottom tab bar. On desktop (>640px), centered two-column daylight studio showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport and 420px scenario deck cleanly within 1440x900."
radius: "Soft tonal expressive geometry: 22px for frosted station bottom sheets and unlock modals, 16px for kiosk detail cards and wallet tiles, 9999px for map filter pills and station count badges, and 36px for the unbranded desktop showcase viewport."
---

# Shared Powerbank Rental Map Mini-App — Design System

## Overview
A mobile-first urban portable power-bank kiosk map, instant QR cabinet unlock, and active rental tracking mini-program for [BRAND] across [DISTRICT]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a native mini-app with zero outer frame and zero horizontal overflow; on desktop (>640px) it presents a refined unbranded frosted architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: Urban commuters, travelers, cafe patrons, and shared micro-mobility product teams who need fast station discovery, transparent slot availability, animated kiosk eject feedback, and effortless return-bay matching.
- Tone: Crisp, airy, tactile, trustworthy, and instantaneous—like a precision daylight urban transit utility built for one-handed thumb navigation.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight Mist** `#F4F7F6` — Primary mobile app canvas and airy vector map base
- **Frosted Alabaster Glass** `#FFFFFF` — Translucent floating headers, bottom sheets, and station cards
- **Tonal Sage Well** `#E7EFEA` — Recessed map parks, cabinet slot wells, and inactive filter chips
- **Volt Charge Emerald** `#00B87C` — Primary CTA buttons, charged battery LEDs, and active unlock progress
- **Deep Forest Ink** `#0E1B16` — High-contrast headings, mono counters, and dark cabinet hardware chassis
- **Slate Mineral Ink** `#556760` — Secondary labels, street names, walking distance captions, and tariff notes
- **Kinetic Citrus Amber** `#F59E0B` — Fast-charge 65W badges, low-battery slot alerts, and return-priority highlights
- **Transit Beacon Blue** `#2563EB` — User location marker, dashed walking route polyline, and selected focus rings
- **Daylight Hairline** `#D6E1DC` — Crisp 1px tonal borders, dividers, and architectural viewport frame seam

## Typography
- **Display Headers & Kiosk Titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Touch Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Timers, Slot Counters & Fare Meters** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy native mobile spacing on <=640px with 14px floating card insets, 12px vertical rhythm, >=44px touch targets, and a 68px frosted bottom tab bar. On desktop (>640px), centered two-column daylight studio showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport and 420px scenario deck cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn visuals with zero external requests: a richly layered SVG urban neighborhood street & riverfront map with selectable kiosk pins and dynamic walking path, an 8-bay portable battery cabinet schematic SVG with glowing charge bars and animated ejecting cartridge, deterministic geometric SVG QR station code, circular battery telemetry ring, and Lucide vector icons.

## Shapes
- Border radius: Soft tonal expressive geometry: 22px for frosted station bottom sheets and unlock modals, 16px for kiosk detail cards and wallet tiles, 9999px for map filter pills and station count badges, and 36px for the unbranded desktop showcase viewport. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Desktop Scenario Showcase (CSS breakpoint switch at 640px (`sm:`). Mobile renders full-bleed flex-col viewport (`h-[100dvh] w-full overflow-hidden`). Desktop centers the two-column showcase (`min-h-screen flex items-center justify-center px-8 py-5 gap-12`) so both mobile frame and controls stay cleanly framed inside 1440x900.)
- Floating Frosted Map Header & Quick Filter Bar (Compact 54px floating frosted header inset 12px from edges with 1px #D6E1DC border, paired with a 36px pill filter row below.)
- Map Tab — Interactive Vector Neighborhood Map & Station Pin Layer (Full-bleed interactive SVG canvas occupying the upper ~56% of the mobile viewport, with interactive pan/zoom scale transform and >=44px clickable pin hit targets.)
- Map Tab — Frosted Station Card & 8-Bay Cabinet Visualizer (Frosted rounded-t-[22px] sheet with subtle drag handle indicator, structured 8-column bay grid, compact metadata pills, and 48px primary CTA button.)
- Animated QR Scan & Mechanical Slot-Eject Unlock Sheet (Full-height frosted overlay modal confined cleanly inside the mobile viewport shell (never breaking outside the desktop frame) with centered 180px SVG cabinet stage.)
- Rental Tab — Live Active Rental Meter & Nearby Return Stations (High-contrast dark telemetry card (rounded-2xl) above a tonal frosted return-station list with clear mono slot counters and 44px action buttons.)

## Do's and Don'ts
- Don't: No backend, map tile servers, third-party map SDKs, external APIs, external images, or CDN font links; every map tile, icon, QR matrix, and cabinet illustration must be 100% code-drawn locally.
- Don't: No calendar dates, month names, or years anywhere in receipts, active rental timers, pass cards, or footers.
- Don't: No real power-bank sharing brands, real coffee/retail chain names, or recognizable commercial phone hardware bezels/notches on the desktop showcase viewport.
- Don't: Never render a desktop phone frame or scenario control panel on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production output (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on load; pre-populate all 6 kiosks, default selected station, active demo rental session, wallet pass balance, and completed receipts immediately.
- Don't: Never start Web Audio before a user interaction, and always expose a visible mute/unmute toggle.
- Don't: Never hide visible UI with opacity: 0 or clip-path waiting for IntersectionObserver; honor prefers-reduced-motion cleanly.
- Don't: No mention of VibeFather inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 220ms cubic-bezier(0.22, 1, 0.36, 1) spring slide-up for station detail drawer, QR scan modal, and return confirmation sheet
- Animated SVG power-bank bay-eject sequence (650ms latch LED sweep followed by smooth 520ms upward cartridge rise from Slot #04)
- Subtle 2.2s expanding radial pulse on the user location beacon and gentle dash-offset flow along the walking route polyline to the selected kiosk
- Crisp 150ms tactile scale press feedback (active:scale-[0.97]) on station pins, filter chips, and bottom navigation tabs

## Imagery
100% original code-drawn visuals with zero external requests: a richly layered SVG urban neighborhood street & riverfront map with selectable kiosk pins and dynamic walking path, an 8-bay portable battery cabinet schematic SVG with glowing charge bars and animated ejecting cartridge, deterministic geometric SVG QR station code, circular battery telemetry ring, and Lucide vector icons.

## Tone
Crisp, airy, tactile, trustworthy, and instantaneous—like a precision daylight urban transit utility built for one-handed thumb navigation.

---
— Prompt by VibeFather · https://vibefather.ai/t/shared-powerbank-rental-map-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
