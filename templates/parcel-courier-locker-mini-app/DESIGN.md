---
name: "Parcel Courier Locker Mini-App"
rounded: "full"
colors:
  daylight_cloud_canvas: "#F7FAFD"
  frosted_studio_backdrop: "#E6EEF7"
  pure_daylight_card: "#FFFFFF"
  cobalt_courier_primary: "#1D5BFF"
  sky_frost_tint: "#EAF1FF"
  emerald_delivered: "#0F9D6E"
  amber_transit_signal: "#D97706"
  deep_slate_ink: "#0F172A"
  cool_slate_muted: "#52627A"
  frost_hairline: "#DCE5F1"
typography:
  display_headings_station_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_body_text: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  pickup_codes_waybills_pricing: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Crisp 4px/8px mobile layout grid: 16px screen padding, 12px card rhythm, >=44px touch targets on all unlock triggers, filters, sliders, and bottom navigation items, with 76px bottom clearance above the sticky 3-tab mobile navigation bar. On desktop (>640px), centered balanced two-column daylight stage (max-w-5xl, gap-10, 24px outer padding) placing a clean 402px x min(820px, calc(100vh - 48px)) interactive mobile viewport beside a 340px scenario & courier studio panel."
radius: "Parcel & locker cards 20px, compact badges & status pills 9999px, inputs & parcel tier tiles 14px, modal sheets 24px, desktop interactive mobile viewport 28px with 1px #CFDCEB border and crisp daylight shadow (0 24px 60px -22px rgba(15,23,42,0.14))."
---

# Parcel Courier Locker Mini-App — Design System

## Overview
An interactive mobile-first parcel delivery, smart pickup locker, and express shipping calculator mini-app for [BRAND] ([HUB_CITY]), serving recipient [RECIPIENT_NAME] at [LOCKER_STATION]. Users unlock smart locker compartments with bold tabular pickup codes, watch live multi-stop courier progress on a custom vector SVG map, inspect doorstep drop-off proof modals, and calculate shipping rates to generate instant barcode waybills.

- Audience: Apartment residents, office commuters, and online shoppers picking up or sending parcels from mobile devices, plus logistics product teams previewing the end-to-end courier flow on desktop.
- Tone: Calm, crisp, punctual, and precision-engineered — like modern Nordic transit signage paired with an airy frosted utility workspace.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Cloud Canvas** `#F7FAFD` — Primary mini-app scrollable surface and daylight interior background
- **Frosted Studio Backdrop** `#E6EEF7` — Desktop (>640px) outer frosted daylight stage backdrop behind the centered interactive mobile viewport and control rail
- **Pure Daylight Card** `#FFFFFF` — Smart locker code cards, parcel list rows, rate calculator panels, and doorstep proof modal
- **Cobalt Courier Primary** `#1D5BFF` — Primary CTA buttons, locker unlock trigger, active map transit route, active bottom tab highlight, and primary hero accent
- **Sky Frost Tint** `#EAF1FF` — Subtle frosted cobalt washes for selected size cards, QR pass badges, and station chips
- **Emerald Delivered** `#0F9D6E` — Unlocked bay door glow, delivered status tags, doorstep verified stamp, and secondary hero accent
- **Amber Transit Signal** `#D97706` — Out-for-delivery live pulse indicator, express rush tag, and storage time countdown
- **Deep Slate Ink** `#0F172A` — Primary headings, giant 6-digit tabular pickup codes, and WCAG AA primary text
- **Cool Slate Muted** `#52627A` — Sender details, parcel dimensions, relative time labels, and secondary metadata
- **Frost Hairline** `#DCE5F1` — 1px architectural card borders, locker grid dividers, and input strokes

## Typography
- **Display Headings & Station Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Body Text** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Pickup Codes, Waybills & Pricing** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px/8px mobile layout grid: 16px screen padding, 12px card rhythm, >=44px touch targets on all unlock triggers, filters, sliders, and bottom navigation items, with 76px bottom clearance above the sticky 3-tab mobile navigation bar. On desktop (>640px), centered balanced two-column daylight stage (max-w-5xl, gap-10, 24px outer padding) placing a clean 402px x min(820px, calc(100vh - 48px)) interactive mobile viewport beside a 340px scenario & courier studio panel.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external images, map tiles, or CDN requests. All visuals are precision code-drawn inline SVG artwork inside src/components/CourierArt.tsx: a clean architectural smart locker bank diagram highlighting the active compartment door, crisp deterministic SVG QR passes and barcode waybills, an editorial metropolitan vector transit map with river/roads/hub nodes/animated courier van, isometric parcel box tier diagrams, and a sunlit architectural doorstep-and-parcel delivery proof illustration.

## Shapes
- Border radius: Parcel & locker cards 20px, compact badges & status pills 9999px, inputs & parcel tier tiles 14px, modal sheets 24px, desktop interactive mobile viewport 28px with 1px #CFDCEB border and crisp daylight shadow (0 24px 60px -22px rgba(15,23,42,0.14)). (token: `full`)

## Components
- Responsive Mini-App Shell & Frosted Daylight Stage (Mobile <=640px: 100vw x 100dvh flex-col overflow-hidden shell with sticky top header, scrollable content well, and sticky 64px frosted bottom tab bar. Desktop >640px: min-h-screen centered flex row (gap-10) uniting the live 402px mobile viewport and the 340px frosted daylight control panel.)
- High-Contrast Smart Locker Pickup Card & One-Tap Unlock (Full-width elevated daylight card (#FFFFFF, 1px #DCE5F1 border, top 3px cobalt-to-emerald accent bar) containing split pickup-code & SVG QR block, compact SVG locker bank visualization, and >=48px full-width unlock CTA.)
- Parcel Activity Feed & Status Filters (Scrollable vertical card stack (10px gap) with status color dots, monospace parcel IDs, relative time metadata (zero calendar years/dates), and crisp inline action chips.)
- Doorstep Delivery Proof Modal (Centered frosted modal sheet constrained cleanly inside the mobile viewport (rounded-[24px], 20px padding, 16:10 SVG proof frame, structured 2-column detail grid, pinned action row).)
- Interactive Vector Transit Map & Multi-Stop Timeline (Split vertical view inside the mobile viewport: sticky top 230px vector SVG map frame with overlaid frosted status pill + bottom scrollable checkpoint card with vertical cobalt progress rail.)
- Weight, Dimension & Express Shipping Estimator (Scrollable daylight form with 2x2 package tier grid, tactile custom range slider, 3-column dimension row, stacked speed tier radio cards, and pinned bottom live fare summary + booking CTA.)

## Do's and Don'ts
- Don't: Never mention any real-world courier, postal, e-commerce, or logistics company brands, or real messaging super-apps anywhere in UI, copy, code, or comments.
- Don't: Never draw a recognizable commercial smartphone hardware silhouette, camera notch, dynamic island, or fake real-world OS status bar.
- Don't: Never display calendar years (such as 2025 or 2026), copyright years, or calendar dates anywhere in the UI, waybills, checkpoint feeds, or proof modals; use relative minutes or clock times only.
- Don't: Never make external network requests: zero external map tiles, zero CDN fonts, zero external image URLs, zero backend APIs.
- Don't: Never produce horizontal overflow at 390x844 mobile or 1440x900 desktop; at <=640px the mini-app must render edge-to-edge native full-viewport without outer desktop studio framing.
- Don't: Never show an empty parcel list on load: pre-populate 4 realistic fictional shipments spanning locker-ready, in-transit, and delivered-with-proof states.
- Don't: Never output source maps in dist/ (build.sourcemap must be false) and always use relative Vite paths (base: './').
- Don't: Never use VibeFather as the courier brand or anywhere inside the site except the optional subtle [CREDIT] link.

## Motion
- Tapping 'Unlock Bay' triggers a 320ms tactile spring progress sweep on the button followed by a 420ms locker bay door swing-open animation in the inline SVG locker matrix and an emerald glow confirmation.
- Live transit map animates the courier marker smoothly along the SVG route path (450ms ease-out) whenever the user advances a delivery stop or switches tracked parcels.
- Shipping rate calculator updates total price and volumetric breakdown smoothly on every weight slider drag or dimension tweak with zero layout jitter.
- Doorstep photo proof modal enters with a 240ms cubic-bezier(0.22, 1, 0.36, 1) scale-fade transition over a frosted slate scrim.
- All motion respects prefers-reduced-motion: reduce by switching to crisp instant transitions and static indicators.

## Imagery
Zero external images, map tiles, or CDN requests. All visuals are precision code-drawn inline SVG artwork inside src/components/CourierArt.tsx: a clean architectural smart locker bank diagram highlighting the active compartment door, crisp deterministic SVG QR passes and barcode waybills, an editorial metropolitan vector transit map with river/roads/hub nodes/animated courier van, isometric parcel box tier diagrams, and a sunlit architectural doorstep-and-parcel delivery proof illustration.

## Tone
Calm, crisp, punctual, and precision-engineered — like modern Nordic transit signage paired with an airy frosted utility workspace.

---
— Prompt by VibeFather · https://vibefather.ai/t/parcel-courier-locker-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
