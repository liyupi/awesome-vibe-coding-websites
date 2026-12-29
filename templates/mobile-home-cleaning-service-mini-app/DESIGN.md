---
name: "Mobile Home Cleaning Service Mini-App"
rounded: "full"
colors:
  morning_linen: "#F4F6FA"
  frosted_white: "#FFFFFF"
  cloud_well: "#E8EEF5"
  daylight_cobalt: "#2563EB"
  fresh_eucalyptus: "#059669"
  sunlit_amber: "#D97706"
  obsidian_slate: "#111827"
  quiet_pewter: "#4B5563"
  frost_hairline: "#D6E0EB"
typography:
  display_modular_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_checklist_controls: { family: "Inter", weights: [400, 500, 600] }
  hourly_math_room_counts_ticket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp calm modular mobile cadence on <=640px with 16px horizontal gutters, 12px vertical card gaps, >=44px tap targets, and a 68px frosted sticky bottom tab bar. On desktop (>640px), centered two-column sunlit studio showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport beside a 420px scenario control deck."
radius: "Clean frosted modular geometry: 20px for primary frosted cards and bottom sheets, 14px for floorplan box, add-on tiles, and pro cards, 9999px for status pills and toggles, and 36px for the unbranded desktop viewport frame."
---

# Mobile Home Cleaning Service Mini-App — Design System

## Overview
A mobile-first home deep-cleaning and appliance care booking, live hourly price calculator, and room-by-room service checklist mini-program for [BRAND] serving [SERVICE_ZONE]. On mobile viewports (<=640px) the interface runs edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a bright frosted architectural framed mobile viewport paired with an interactive quick-scenario showcase deck.

- Audience: Apartment residents, busy families, property hosts, and boutique eco-cleaning operators who want transparent room-and-appliance pricing, verified specialist selection, and real-time room checklist accountability.
- Tone: Crisp, sunlit, modular, trustworthy, and calmly organized—like freshly laundered morning linen translated into an effortless pocket home-care planner.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Morning Linen** `#F4F6FA` — Primary sunlit morning mobile app canvas and calm studio backdrop
- **Frosted White** `#FFFFFF` — Translucent frosted modular cards, bottom sheets, and desktop control deck
- **Cloud Well** `#E8EEF5` — Recessed floorplan blueprint tray, room stepper wells, and subtle chip surfaces
- **Daylight Cobalt** `#2563EB` — Primary accent for active floorplan rooms, selected arrival slots, live totals, and primary CTAs
- **Fresh Eucalyptus** `#059669` — Secondary accent for eco-kit verification badges, vetted pro shields, and completed checklist checks
- **Sunlit Amber** `#D97706` — Targeted accent for deep-appliance add-ons (Kitchen Degrease, AC Filter) and priority arrival tags
- **Obsidian Slate** `#111827` — High-contrast modular headings, cleaner names, and primary prices
- **Quiet Pewter** `#4B5563` — Secondary task scopes, team duration captions, and home specifications
- **Frost Hairline** `#D6E0EB` — Crisp 1px frosted card borders, floorplan walls, and architectural frame seams

## Typography
- **Display & Modular Headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body & Checklist Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Hourly Math, Room Counts & Ticket Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp calm modular mobile cadence on <=640px with 16px horizontal gutters, 12px vertical card gaps, >=44px tap targets, and a 68px frosted sticky bottom tab bar. On desktop (>640px), centered two-column sunlit studio showcase (max-w-1160px, 48px gap) balancing the 396px x 812px framed mobile viewport beside a 420px scenario control deck.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics with zero external requests: an interactive architectural SVG apartment floorplan visualizer that highlights Living, Kitchen, Bedrooms, Bathrooms, AC vent, and Window zones dynamically, a geometric house-sparkle SVG brand emblem, crisp illustrated geometric SVG cleaner avatar badges, a serene HTML5 Canvas daylight cleanliness shimmer visual, and Lucide vector iconography.

## Shapes
- Border radius: Clean frosted modular geometry: 20px for primary frosted cards and bottom sheets, 14px for floorplan box, add-on tiles, and pro cards, 9999px for status pills and toggles, and 36px for the unbranded desktop viewport frame. (token: `full`)

## Components
- Dual-Mode Frosted App Shell & Desktop Scenario Showcase (CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell with scrollable main container and fixed bottom tab bar. Desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) keeping both framed mobile viewport and control deck cleanly visible inside 1440x900.)
- Frosted Home-Care Top Bar & Cleaning Intensity Switch (56px translucent frosted header (`bg-white/88 backdrop-blur-md`) with 1px #D6E0EB bottom hairline and compact 3-column intensity bar underneath.)
- Estimate Tab — Interactive SVG Floorplan & Room Count Steppers (Full-width rounded-2xl frosted floorplan card inside 16px side gutters and a balanced 3-column room stepper row fitting cleanly at 390px with zero overflow.)
- Estimate Tab — Add-On Task Checklist, Hourly Calculator & Checkout Sheet (Tappable frosted add-on checklist cards (`min-h-[48px]`), crisp tabular mono breakdown box, 4-column arrival time grid, docked checkout summary bar, and modal bottom sheet bounded inside the mobile shell.)
- Crew Tab — Vetted Specialist Profiles & Eco Equipment Kit (Full-width frosted specialist cards with right-aligned mono ratings and >=44px select pills, followed by a clean 2x2 equipment kit grid.)
- Checklist Tab — Live Service Checklist Tracker & Sparkle Canvas (Full-width frosted Canvas completion hero card, categorized expandable/tappable checklist rows with >=44px tap height, and sticky progress summary.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, stock photos, remote image URLs, or CDN font links; every visual and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, arrival tabs, cleaning log, checklist timestamps, or footer.
- Don't: No real home-cleaning platforms, real cleaning supply brands, real appliance trademarks, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never render a desktop phone bezel or side showcase panel on mobile viewports (<=640px); at 390x844 the interface must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate a 2BR/2BA home floorplan with active appliance add-ons, live hourly quote, vetted cleaner, 8/12 live checklist tasks done, and saved homes immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content renders immediately and respects prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 180ms cubic-bezier(0.22, 1, 0.36, 1) sliding indicator under the cleaning intensity bar and bottom navigation tabs
- 240ms damped slide-up bottom sheet with soft morning backdrop dim for Booking Confirmation and Add Home Profile drawers
- Instant SVG floorplan zone tint transitions and appliance highlight pings whenever room counts or add-ons toggle
- Gentle 60fps HTML5 Canvas translucent daylight sparkle particles inside the live cleanliness completion card, pausing gracefully under prefers-reduced-motion

## Imagery
100% crisp code-drawn graphics with zero external requests: an interactive architectural SVG apartment floorplan visualizer that highlights Living, Kitchen, Bedrooms, Bathrooms, AC vent, and Window zones dynamically, a geometric house-sparkle SVG brand emblem, crisp illustrated geometric SVG cleaner avatar badges, a serene HTML5 Canvas daylight cleanliness shimmer visual, and Lucide vector iconography.

## Tone
Crisp, sunlit, modular, trustworthy, and calmly organized—like freshly laundered morning linen translated into an effortless pocket home-care planner.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-home-cleaning-service-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
