---
name: "Car Wash Detailing Booking Mini-App"
rounded: "full"
colors:
  anodized_obsidian: "#0A0C0F"
  machined_slate: "#12161C"
  brushed_graphite: "#1A2029"
  hydro_ceramic_cyan: "#00D2FF"
  signal_bay_amber: "#F59E0B"
  clear_coat_emerald: "#22C55E"
  alabaster_ink: "#F1F5F9"
  steel_telemetry: "#94A3B8"
  cnc_hairline: "#252E3B"
typography:
  display_app_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_interactive_controls: { family: "Inter", weights: [400, 500, 600] }
  prices_bay_telemetry_ticket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact native mobile rhythm on <=640px with 16px horizontal screen gutters, 12px vertical card gaps, 44px+ touch targets, and a 68px sticky bottom navigation bar. On desktop (>640px), centered two-column architectural showcase stage (max-w-1160px, 48px column gap) with generous studio breathing room around the 396px x 812px framed mobile viewport and 420px scenario control panel."
radius: "Precision machined geometry: 16px for primary service cards and bottom sheets, 12px for vehicle selector tiles and bay slots, 9999px for status pills and toggle switches, and 36px for the unbranded desktop viewport frame."
---

# Car Wash Detailing Booking Mini-App — Design System

## Overview
A mobile-first car wash, ceramic coating, and mobile detailing booking mini-program for [BRAND], a precision automotive care studio in [CITY]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a sleek unbranded architectural framed mobile viewport alongside an interactive quick-scenario showcase panel.

- Audience: Car owners, detailing enthusiasts, and local automotive studio operators who want fast bay scheduling, transparent vehicle-class pricing, real-time wash-bay telemetry, and frictionless QR membership check-in.
- Tone: Industrial, precision-engineered, tactile, confident, and uncluttered—like an automotive telemetry instrument cluster built for daily mobile booking.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anodized Obsidian** `#0A0C0F` — Primary mobile app canvas and deep studio background
- **Machined Slate** `#12161C` — Elevated service tier cards, bottom sheets, and desktop control deck
- **Brushed Graphite** `#1A2029` — Interactive chips, time-slot cells, and recessed telemetry wells
- **Hydro-Ceramic Cyan** `#00D2FF` — Primary accent for active selections, ceramic contour lines, and primary CTAs
- **Signal Bay Amber** `#F59E0B` — Secondary accent for bay active badges, express alerts, and highlight tags
- **Clear-Coat Emerald** `#22C55E` — Completed wash-stage checks, open bay status dots, and QC verification
- **Alabaster Ink** `#F1F5F9` — High-contrast headings, prices, and primary readable labels
- **Steel Telemetry** `#94A3B8` — Secondary descriptions, bay coordinates, and unit suffixes
- **CNC Hairline** `#252E3B` — Crisp 1px precision card borders, dividers, and architectural frame seams

## Typography
- **Display & App Headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Interactive Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Prices, Bay Telemetry & Ticket Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact native mobile rhythm on <=640px with 16px horizontal screen gutters, 12px vertical card gaps, 44px+ touch targets, and a 68px sticky bottom navigation bar. On desktop (>640px), centered two-column architectural showcase stage (max-w-1160px, 48px column gap) with generous studio breathing room around the 396px x 812px framed mobile viewport and 420px scenario control panel.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn visuals with zero external image requests: precision technical-blueprint SVG silhouettes for Aero Sedan, Touring SUV, and Sport Coupe with glowing cyan hydro-shield contours, an interactive HTML5 Canvas ceramic water-bead & gloss inspector, deterministic geometric SVG QR wash pass matrix, and Lucide vector iconography.

## Shapes
- Border radius: Precision machined geometry: 16px for primary service cards and bottom sheets, 12px for vehicle selector tiles and bay slots, 9999px for status pills and toggle switches, and 36px for the unbranded desktop viewport frame. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Desktop Scenario Showcase (CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell with scrollable main viewport and fixed bottom tab bar. Desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) keeping the entire mobile frame and scenario deck cleanly visible inside 1440x900.)
- Native Mini-App Top Bar & Studio Bay Ticker (56px compact sticky header with 1px bottom border (#252E3B), backdrop blur, and horizontal mode pill strip underneath so both studio and mobile detailing modes are one tap away.)
- Book Tab — Vehicle Class SVG Selector & Dynamic Service Tiers (Vertical stack with 12px gaps inside 16px side padding. Vehicle card spans full width with segmented class pills underneath; service tier cards display left title/highlights and right mono price + duration badge with crisp #00D2FF active border ring.)
- Book Tab — Bay Time Slot Picker & Slide-Up Booking Sheet (Compact 4-column grid for time pills (`min-h-[46px]`), floating docked summary bar with tabular-nums total, and modal bottom sheet anchored cleanly inside the mobile viewport container on both mobile and desktop.)
- Live Bay Tab — Interactive Telemetry & Canvas Gloss Simulator (Full-width rounded canvas inspection card, 3-column equal telemetry bento row, vertical timeline stepper with glowing vertical rail and checkmark nodes.)
- Pass Tab — Anodized Membership Card & Deterministic SVG QR Pass (Metallic gradient pass card (16:9 proportion) with etched SVG pinstripe texture, centered QR scanner card with 24px quiet zone, and quick-action pills below.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, external image URLs, stock photo hotlinks, or CDN font links; every visual and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, ticket logs, membership cards, or footer.
- Don't: No real automotive brands, real car model names, real car wash chains, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never show a desktop phone frame or outer showcase sidebar on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate vehicles, active bay ticket, time slots, and membership pass data immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content must render immediately and respect prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 180ms cubic-bezier(0.22, 1, 0.36, 1) sliding indicator pill under the vehicle class segmented bar and bottom tab bar
- 240ms tactile bottom-sheet slide-up with backdrop dim when opening Booking Checkout, Add-On Configurator, Fullscreen QR Pass, or Add Vehicle modal
- Continuous 60fps HTML5 Canvas water-bead and ceramic-gloss sheen simulation inside the Live Bay telemetry hero, pausing automatically under prefers-reduced-motion
- Subtle SVG stroke-dashoffset highlight sweep along the selected vehicle silhouette contour whenever the driver switches between Sedan, SUV, and Coupe

## Imagery
100% crisp code-drawn visuals with zero external image requests: precision technical-blueprint SVG silhouettes for Aero Sedan, Touring SUV, and Sport Coupe with glowing cyan hydro-shield contours, an interactive HTML5 Canvas ceramic water-bead & gloss inspector, deterministic geometric SVG QR wash pass matrix, and Lucide vector iconography.

## Tone
Industrial, precision-engineered, tactile, confident, and uncluttered—like an automotive telemetry instrument cluster built for daily mobile booking.

---
— Prompt by VibeFather · https://vibefather.ai/t/car-wash-detailing-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
