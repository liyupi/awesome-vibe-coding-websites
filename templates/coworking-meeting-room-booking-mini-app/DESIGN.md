---
name: "Coworking Meeting Room Booking Mini-App"
rounded: "full"
colors:
  architectural_stone_white: "#F7F6F2"
  gallery_paper_white: "#FFFFFF"
  warm_limestone: "#ECEAE2"
  slate_ink: "#182026"
  graphite_slate: "#53606B"
  swiss_grid_hairline: "#D8D6CC"
  sage_availability_green: "#2F7D57"
  deep_forest_pine: "#1F5A3E"
  warm_amber_ochre: "#C9821E"
  blueprint_cobalt: "#2457A7"
typography:
  swiss_display_architectural_room_headings: { family: "Archivo", weights: [600, 700] }
  body_amenity_chips_mini_app_controls: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  time_slots_room_codes_credits_wi_fi_keys: { family: "IBM Plex Mono", weights: [500, 600] }
spacing: "Mobile inner horizontal padding 16px, strict 8px/12px Swiss rhythm, 1px hairline grid rules, persistent bottom bar height 64px, minimum interactive touch target 44px x 44px. On desktop (>=1024px), a 1220px centered architectural showcase pairs a 380px workspace scenario rail beside a 402px x 820px crisp bordered mobile viewport separated by 40px gap."
radius: "Measured Swiss architectural precision: 22px desktop viewport frame, 16px floorplan canvas and ticket cards, 10px slot blocks and filter tabs, 6px monospace room code tags, and 999px status dots and NFC pulse rings."
---

# Coworking Meeting Room Booking Mini-App — Design System

## Overview
An interactive mobile-first coworking hot-desk, meeting room booking, and digital door key mini-app for [BRAND] ([BUILDING_WING]). Runs edge-to-edge as a native mini-program on mobile (<=640px) with zero horizontal overflow and inside a sleek architectural framed mobile stage with live workspace scenario controls on desktop (1440x900). Features a multi-floor interactive architectural SVG floorplan toggling desks, acoustic booths, and glass boardrooms with live sage-green and amber availability dots, a half-hour contiguous timeline slot picker, a one-tap NFC/QR door unlock pulse pad, and an interactive guest Wi-Fi and visitor pass generator.

- Audience: Resident coworking members, visiting teams, and independent creatives booking quiet desks, phone booths, and AV-equipped boardrooms from their phones.
- Tone: Calm, architectural, disciplined Swiss grid clarity with crisp hairline precision and tactile workspace utility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Architectural Stone White** `#F7F6F2` — Primary mobile app canvas and calm stone editorial desktop stage background
- **Gallery Paper White** `#FFFFFF` — Elevated surface for the SVG floorplan sheet, booking timeline card, door key panel, and guest tickets
- **Warm Limestone** `#ECEAE2` — Architectural floorplan corridor tint, inactive slot cells, and secondary segmented tracks
- **Slate Ink** `#182026` — Primary Swiss headings, architectural wall strokes, active buttons, and tabular monospace labels (>13:1 contrast)
- **Graphite Slate** `#53606B` — Secondary metadata, room equipment lists, floor coordinates, and helper notes
- **Swiss Grid Hairline** `#D8D6CC` — Crisp 1px structural rules, floorplan grid coordinates, card dividers, and bottom bar borders
- **Sage Availability Green** `#2F7D57` — Live available space status dots, active NFC door unlocked ripple pulse, and confirmed booking badges
- **Deep Forest Pine** `#1F5A3E` — High-contrast sage hover state and dark availability pill fill
- **Warm Amber Ochre** `#C9821E` — Ending-soon / limited availability status dots and high-demand room indicators
- **Blueprint Cobalt** `#2457A7` — Active selected floorplan room polygon stroke/wash, selected timeline slot block, and visitor pass seal

## Typography
- **Swiss Display & Architectural Room Headings** — Archivo (OFL), weights 600/700. Self-host the font files.
- **Body, Amenity Chips & Mini-App Controls** — IBM Plex Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Time Slots, Room Codes, Credits & Wi-Fi Keys** — IBM Plex Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Mobile inner horizontal padding 16px, strict 8px/12px Swiss rhythm, 1px hairline grid rules, persistent bottom bar height 64px, minimum interactive touch target 44px x 44px. On desktop (>=1024px), a 1220px centered architectural showcase pairs a 380px workspace scenario rail beside a 402px x 820px crisp bordered mobile viewport separated by 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn Swiss architectural SVG artwork with zero external image requests: two switchable interactive architectural floorplans (Floor 03 Atelier Studio & Floor 04 Terrace Suite) featuring structural wall lines, daylight glazing ticks, desk rows, acoustic booth cubicles, glass boardroom tables, and clickable availability polygons; custom concentric NFC wave illustration; and deterministic geometric vector QR matrices for member door access, studio Wi-Fi, and minted visitor passes.

## Shapes
- Border radius: Measured Swiss architectural precision: 22px desktop viewport frame, 16px floorplan canvas and ticket cards, 10px slot blocks and filter tabs, 6px monospace room code tags, and 999px status dots and NFC pulse rings. (token: `full`)

## Components
- Dual-Stage Architectural Shell & Desktop Control Rail (On <=640px: block w-full min-h-dvh bg-[#F7F6F2] overflow-x-hidden. On >=1024px: min-h-screen w-full bg-[#EFECE4] with subtle 32px drafting dot grid, centered flex container (max-w-[1160px] mx-auto px-8 py-6 items-center justify-center gap-10) pairing the 380px control panel and 402px x 820px scrollable mobile viewport.)
- Swiss Top Header & Live Availability Ribbon (Sticky top bar (h-14 px-4 bg-[#F7F6F2]/94 backdrop-blur border-b border-[#D8D6CC]) above a bordered white 3-cell Swiss grid availability bar and floor segmented toggle.)
- Interactive Multi-Floor Architectural SVG Floorplan (Bordered Gallery Paper White (#FFFFFF) rounded-[16px] blueprint card (mx-4 mt-3 p-3, 1px #D8D6CC border) housing a responsive crisp inline SVG (viewBox 340x240) with architectural scale ticks, compass north arrow, and generously hit-tested clickable polygons.)
- Selected Space Inspector & Quick Book Card (Rounded-[16px] white architectural card (mx-4 mt-3 p-4, 1px #D8D6CC border) with crisp tabular specs, inline availability chips, and 48px high-contrast CTA button.)
- Space Picker & Relative Day Toggle (Bordered white card (mx-4 mt-3 p-3.5) with Swiss segmented toggles and IBM Plex Mono rate badge.)
- Half-Hour Contiguous Timeline Slot Selector (3-column CSS grid (grid-cols-3 gap-2) inside a bordered white timeline panel, with a clear legend row at top and real-time selected interval readout ('14:00 – 15:00 · 60 min · 4.0 cr').)

## Do's and Don'ts
- Don't: Never mention or display any real coworking operators, commercial office chains, hardware wallet brands, or video-conferencing brand names.
- Don't: Never draw a recognizable commercial smartphone hardware bezel, camera notch, dynamic island, side buttons, or branded OS signal/battery bar around the desktop showcase frame — use a clean architectural rounded viewport frame only.
- Don't: Never allow horizontal overflow at 390x844 mobile or leave desktop framing visible on <=640px screens; <=640px must be 100% edge-to-edge native mobile mini-program layout.
- Don't: Never display calendar dates, months, or years anywhere on the frontend UI — use relative labels only (Today, Tomorrow, Free in 15m, Just now, Earlier Today).
- Don't: Never load external floorplan assets, external images, CDN fonts/scripts, or backend APIs; bundle every font via Fontsource and draw all floorplans, NFC visuals, and QR badges purely in inline SVG.
- Don't: Never emit source maps in production build (build.sourcemap: false) or use absolute root asset URLs (always set base: './').
- Don't: Never hide visible page content with opacity: 0 or clip-path waiting for IntersectionObserver triggers; every visible element must render immediately by default.
- Don't: Never use VibeFather inside app copy or variable defaults (only the subtle optional [CREDIT] link in the footer).

## Motion
- Concentric expanding Sage Green NFC pulse rings (3 staggered rings, 1.4s cubic-bezier(0.16, 1, 0.3, 1)) plus smooth lock-latch unlock indicator on one-tap door unlock (gracefully replaced with crisp instant active state under prefers-reduced-motion).
- Smooth Blueprint Cobalt polygon highlight and subtle 180ms detail card slide-in when tapping any desk, acoustic booth, or boardroom on the SVG floorplan.
- Tactile 150ms scale detent (0.98) on half-hour slot blocks, filter pills, and door selector tabs.
- Perforated Visitor Pass ticket slide-down reveal (240ms ease-out) immediately upon minting a new guest pass.

## Imagery
100% pure code-drawn Swiss architectural SVG artwork with zero external image requests: two switchable interactive architectural floorplans (Floor 03 Atelier Studio & Floor 04 Terrace Suite) featuring structural wall lines, daylight glazing ticks, desk rows, acoustic booth cubicles, glass boardroom tables, and clickable availability polygons; custom concentric NFC wave illustration; and deterministic geometric vector QR matrices for member door access, studio Wi-Fi, and minted visitor passes.

## Tone
Calm, architectural, disciplined Swiss grid clarity with crisp hairline precision and tactile workspace utility.

---
— Prompt by VibeFather · https://vibefather.ai/t/coworking-meeting-room-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
