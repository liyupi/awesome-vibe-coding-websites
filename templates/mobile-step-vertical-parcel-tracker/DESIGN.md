---
name: "Mobile Step Vertical Parcel Tracker"
rounded: "full"
colors:
  studio_porcelain_canvas: "#F5F7FA"
  frosted_card_white: "#FFFFFF"
  swiss_recessed_mist: "#EEF2F6"
  hairline_grid_steel: "#DFE5EE"
  obsidian_ink: "#0F172A"
  graphite_muted: "#64748B"
  transit_signal_blue: "#1D5CE5"
  courier_express_orange: "#F9571F"
  verified_arrival_emerald: "#0E9F6E"
typography:
  carrier_brand_header_status_headlines_and_checkpoint_milestone_titles: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  hub_descriptions_delivery_courier_telemetry_and_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  tracking_number_code_live_eta_countdown_digits_relative_scan_durations_and_tsx_css_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
spacing: "Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone frosted Swiss card constrained to w-full max-w-[392px] with crisp 20px outer padding, 16px vertical section rhythm, and >=44px tap targets on the status switcher segments, tracking-code copy button, and timeline expand/collapse header."
radius: "Standalone card 24px (rounded-[24px]), carrier status segmented switcher full pill (9999px), ETA countdown & tracking copy pills full pill (9999px), route progress inset box 16px (rounded-[16px]), floating copy toast full pill (9999px), and corner Controls/Code pill full pill (9999px)."
---

# Mobile Step Vertical Parcel Tracker — Design System

## Overview
A standalone, zero-chrome Mobile Shipment & Courier Transit Progress Card UI component for [BRAND] tracking [TRACKING_ID] ([PARCEL_ITEM]) from [ORIGIN_HUB] to [DEST_AREA], centered cleanly on a bright clean studio canvas (#F5F7FA). Features an animated route progress bar with pulsing active-hub beacon, a 3-state carrier status switcher (In Transit / Out for Delivery / Delivered), an expandable Swiss vertical checkpoint timeline, a live ticking ETA countdown pill, one-tap copy tracking number button with floating toast, and ONE compact bottom-right Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, e-commerce frontend engineers, and design-system teams building clean daylight order-tracking cards and vertical status steppers.
- Tone: Frosted daylight clarity, Swiss editorial typography, minimalist precision, high-trust courier telemetry, and crisp tactile spring motion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain Canvas** `#F5F7FA` — Pure bright zero-chrome studio stage background letting the frosted Swiss parcel card float cleanly
- **Frosted Card White** `#FFFFFF` — Elevated frosted-daylight parcel card surface with subtle 1px architectural border and crisp daylight shadow
- **Swiss Recessed Mist** `#EEF2F6` — Recessed carrier status switcher well, route progress track background, and subtle tracking-code pill fill
- **Hairline Grid Steel** `#DFE5EE` — 1px Swiss divider rules, vertical checkpoint rail connector, and crisp card outer hairline
- **Obsidian Ink** `#0F172A` — Primary checkpoint titles, active ETA digits, carrier brand header, and high-contrast WCAG AAA text
- **Graphite Muted** `#64748B` — Secondary relative scan timestamps, hub sub-locations, parcel weight captions, and inactive tabs
- **Transit Signal Blue** `#1D5CE5` — Primary In Transit route fill, pulsing active-hub beacon in transit state, and Swiss telemetry accent
- **Courier Express Orange** `#F9571F` — Signature Out for Delivery active-hub beacon, animated progress fill, and urgent ETA countdown pill accent
- **Verified Arrival Emerald** `#0E9F6E` — Delivered state beacon, completed checkpoint checkmarks, and one-tap copy confirmation toast badge

## Typography
- **Carrier brand header, status headlines, and checkpoint milestone titles** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Hub descriptions, delivery courier telemetry, and drawer controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Tracking number code, live ETA countdown digits, relative scan durations, and TSX/CSS snippets** — JetBrains Mono Variable (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone frosted Swiss card constrained to w-full max-w-[392px] with crisp 20px outer padding, 16px vertical section rhythm, and >=44px tap targets on the status switcher segments, tracking-code copy button, and timeline expand/collapse header.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted Swiss vector UI: a crisp geometric parcel-arc SVG carrier emblem for [BRAND], a custom precision SVG route corridor bar with hub tick markers, directional progress shimmer, and pulsing active-hub beacon, crisp vertical stepper rails with check/beacon SVG nodes, and Lucide React iconography. Zero raster images or external URLs.

## Shapes
- Border radius: Standalone card 24px (rounded-[24px]), carrier status segmented switcher full pill (9999px), ETA countdown & tracking copy pills full pill (9999px), route progress inset box 16px (rounded-[16px]), floating copy toast full pill (9999px), and corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Bright Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone Mobile Step Vertical Parcel Tracker card (w-full max-w-[392px], strict 0px horizontal overflow at 390x844 and 1440x900).)
- Card Header, ETA Countdown Pill & One-Tap Copy Tracking Code (Balanced flex header with crisp hairline bottom rule (#DFE5EE), tabular JetBrains Mono ETA pill, and full-width or right-aligned tactile copyable code chip.)
- Interactive 3-State Carrier Status Switcher (Recessed full-pill switcher (bg-[#EEF2F6] p-1 rounded-full) with 3 equal >=44px touch segments and crisp high-contrast active white frosted pill.)
- Animated Route Progress Bar with Pulsing Active-Hub Beacon (Compact 96px recessed Swiss route panel with flush-left/right city endpoints, aligned 4-node progress bar, and crisp tabular distance/stop telemetry.)
- Expandable Swiss Vertical Checkpoint Timeline (Vertical 1.5px hairline Swiss connector rail aligned cleanly to 20px status nodes (solid completed checkmarks, pulsing active beacon ring, hollow upcoming circle) with flush-left titles and right-aligned tabular mono relative times.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted Swiss glass drawers (`w-[328px]` for Controls, `w-[460px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page header, hero title, navbar, marketing copy, description paragraph, or page footer outside the centered standalone parcel tracker card on the #F5F7FA canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT use any real courier, postal, freight, or e-commerce brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI — show only relative countdowns and elapsed durations such as 'ETA 38m 14s', 'Just now', '1h 12m ago'.
- Don't: Do NOT make external network requests, CDN font links, or emit source maps in dist/; ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Switching carrier status (In Transit / Out for Delivery / Delivered) slides the frosted active capsule indicator smoothly via Motion shared-layout spring (stiffness 480, damping 34) while interpolating the route progress bar fill width and shifting the active-hub beacon coordinate and accent hue over 380ms cubic-bezier(0.22, 1, 0.36, 1)
- The active-hub beacon emits a crisp double-ring concentric radar pulse (1.8s smooth ease-out cycle) anchored directly at the live progress tip on the route bar and beside the active vertical timeline node
- Expanding or collapsing the vertical checkpoint timeline animates height and staggered checkpoint opacity smoothly over 240ms without abrupt layout jump
- Tapping the tracking number morphs the Copy icon into an Emerald Check icon for 1.8s and floats a crisp pill toast ('Copied [TRACKING_ID]') anchored smoothly above the card top edge
- All beacon pulses, route shimmer sweeps, and spring transitions strictly respect prefers-reduced-motion: reduce by rendering crisp static rings and instant transitions

## Imagery
100% pure code-drawn frosted Swiss vector UI: a crisp geometric parcel-arc SVG carrier emblem for [BRAND], a custom precision SVG route corridor bar with hub tick markers, directional progress shimmer, and pulsing active-hub beacon, crisp vertical stepper rails with check/beacon SVG nodes, and Lucide React iconography. Zero raster images or external URLs.

## Tone
Frosted daylight clarity, Swiss editorial typography, minimalist precision, high-trust courier telemetry, and crisp tactile spring motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-step-vertical-parcel-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
