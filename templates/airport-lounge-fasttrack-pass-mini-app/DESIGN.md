---
name: "Airport Lounge FastTrack Pass Mini-App"
rounded: "full"
colors:
  tarmac_obsidian: "#080A0E"
  smoked_lounge_slate: "#11151C"
  concourse_recessed_well: "#181E28"
  brushed_champagne_gold: "#D8B774"
  burnished_brass_foil: "#A68344"
  runway_clearance_emerald: "#22C55E"
  boarding_call_amber: "#F59E0B"
  alabaster_ivory_ink: "#F5F2EB"
  slate_telemetry_ink: "#94A0B2"
  precision_hairline: "#242C3A"
typography:
  editorial_display_lounge_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_body_amenity_pills: { family: "Inter", weights: [400, 500, 600] }
  gate_codes_walk_times_occupancy_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Poised editorial mobile rhythm on <=640px with 16px horizontal gutters, 14px card stacking gaps, >=44px touch targets, and a 68px obsidian bottom tab bar. On desktop (>640px), centered two-column luxury showcase stage (max-w-1160px, 48px gap) framing the 396px x 812px mobile viewport and 420px scenario deck cleanly within 1440x900."
radius: "Crisp tailored geometry: 18px for lounge cards and metallic pass plate, 12px for suite cabins and fast-track lanes, 9999px for amenity pills and walk-time badges, and 36px for the unbranded architectural desktop viewport frame."
---

# Airport Lounge FastTrack Pass Mini-App — Design System

## Overview
A mobile-first airport VIP lounge directory, shower suite queue manager, fast-track security pass, and brushed metallic QR check-in mini-program for [BRAND] inside [TERMINAL]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a native mini-app with zero outer frame and zero horizontal overflow; on desktop (>640px) it presents a dark editorial architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: International frequent flyers, business travelers, and aviation hospitality teams seeking real-time lounge occupancy visibility, effortless shower suite booking, fast-track security time savings, and an elevated digital entry pass.
- Tone: Refined, serene, unhurried, and architectural—like an invitation-only international departures sanctuary engineered with Swiss instrument clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Tarmac Obsidian** `#080A0E` — Primary mobile app canvas and moody aviation studio backdrop
- **Smoked Lounge Slate** `#11151C` — Elevated lounge cards, suite panels, and desktop scenario deck
- **Concourse Recessed Well** `#181E28` — Amenity filter chips, terminal diagram canvas, and occupancy tracks
- **Brushed Champagne Gold** `#D8B774` — Primary editorial luxury accent, metallic card foil, and active states
- **Burnished Brass Foil** `#A68344` — Secondary warm metallic gradient stop, etched card pinstripes, and badges
- **Runway Clearance Emerald** `#22C55E` — Quiet occupancy status, fast-track open lanes, and suite ready dots
- **Boarding Call Amber** `#F59E0B` — Moderate lounge capacity, boarding alert pulse, and queue wait tags
- **Alabaster Ivory Ink** `#F5F2EB` — Editorial serif display headings, lounge names, and high-contrast values
- **Slate Telemetry Ink** `#94A0B2` — Concourse directions, secondary amenity captions, and unit labels
- **Precision Hairline** `#242C3A` — Crisp 1px structural borders, editorial rules, and viewport frame edge

## Typography
- **Editorial Display & Lounge Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Interface Body & Amenity Pills** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Gate Codes, Walk Times & Occupancy Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Poised editorial mobile rhythm on <=640px with 16px horizontal gutters, 14px card stacking gaps, >=44px touch targets, and a 68px obsidian bottom tab bar. On desktop (>640px), centered two-column luxury showcase stage (max-w-1160px, 48px gap) framing the 396px x 812px mobile viewport and 420px scenario deck cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn visuals with zero external requests: an architectural vector SVG terminal concourse map displaying lounge positions and walking path to [BOARDING_GATE], a 6-cabin Shower Suite & Quiet Pod SVG floorplan, live security queue wait-trend SVG sparklines, an etched-foil metallic membership card SVG backdrop, deterministic geometric SVG QR entry code, and Lucide icons.

## Shapes
- Border radius: Crisp tailored geometry: 18px for lounge cards and metallic pass plate, 12px for suite cabins and fast-track lanes, 9999px for amenity pills and walk-time badges, and 36px for the unbranded architectural desktop viewport frame. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Desktop Scenario Showcase (CSS responsive breakpoint switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell (`h-[100dvh] w-full overflow-hidden`). Desktop centers the two-column showcase (`min-h-screen flex items-center justify-center px-8 py-5 gap-12`) cleanly inside 1440x900.)
- Native Departures Header & Boarding Gate Walk-Time Ticker (56px sticky obsidian top bar with 1px #242C3A rule plus a 40px recessed concourse ticker strip (#181E28) with crisp tabular-nums.)
- Lounges Tab — Vector Concourse Diagram, Amenity Filters & Live Occupancy Cards (Vertical stack inside 16px side gutters with 14px card spacing, rounded-[18px] smoked-slate cards (#11151C) with 1px #242C3A borders and champagne active selection border.)
- Suites Tab — Private Shower Suite & Quiet Pod Floorplan Queue (Architectural floorplan SVG card above a 2-column selectable cabin grid, wrap-row amenity preference chips, and a 48px brushed-champagne CTA button.)
- Fast-Track Tab — Security Lane Telemetry & Express Clearance Voucher (Two-column metric comparison header with embedded SVG sparkline, interactive 3-lane radio card list, and expandable active clearance voucher panel.)
- Pass Tab — Brushed Metallic QR Entry Pass, Guest Stepper & Persistent Tab Bar (Etched metallic pass card, centered optical QR frame with 20px quiet zone, inline guest counter controls, minimal mono visit log, and fixed 68px obsidian bottom tab bar.)

## Do's and Don'ts
- Don't: No backend, flight APIs, external network requests, external image URLs, stock photography, or CDN font links; every graphic, diagram, texture, and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere on boarding tickers, entry passes, fast-track vouchers, visit logs, or footers.
- Don't: No real airport lounge brands, real airlines, real IATA airport codes/names, or recognizable commercial phone hardware bezels/notches on the desktop showcase frame.
- Don't: Never render the desktop showcase frame or scenario panel on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production output (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on load; pre-populate all 3 lounges with live occupancy, active flight boarding ticker, 6 private suites, 3 fast-track lanes, metallic QR pass, and recent visits immediately.
- Don't: Never start Web Audio before user interaction, and always expose a visible mute/unmute toggle.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; honor prefers-reduced-motion cleanly.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 240ms cubic-bezier(0.22, 1, 0.36, 1) slide-up sheet for Lounge Detail Drawer, Shower Suite Confirmation, and Fullscreen QR Scanner Mode
- Subtle interactive metallic foil sheen gliding smoothly across the Brushed Champagne Pass Card on hover/tap or tilt toggle
- Smooth animated SVG occupancy meter bar fill and dashed concourse walking-route sweep when switching between terminal lounges
- Horizontal champagne laser scan line across the optical QR frame during simulated lounge host check-in

## Imagery
100% original code-drawn visuals with zero external requests: an architectural vector SVG terminal concourse map displaying lounge positions and walking path to [BOARDING_GATE], a 6-cabin Shower Suite & Quiet Pod SVG floorplan, live security queue wait-trend SVG sparklines, an etched-foil metallic membership card SVG backdrop, deterministic geometric SVG QR entry code, and Lucide icons.

## Tone
Refined, serene, unhurried, and architectural—like an invitation-only international departures sanctuary engineered with Swiss instrument clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/airport-lounge-fasttrack-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
