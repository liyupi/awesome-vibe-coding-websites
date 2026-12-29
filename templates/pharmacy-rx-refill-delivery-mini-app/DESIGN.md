---
name: "Pharmacy Rx Refill Delivery Mini-App"
rounded: "full"
colors:
  frosted_mist_canvas: "#EEF5F7"
  porcelain_glass_surface: "#FFFFFF"
  deep_apothecary_ink: "#0F2429"
  calm_clinical_slate: "#4E666C"
  apothecary_emerald: "#0E8A6E"
  mint_frost_tint: "#D8F4EA"
  courier_cobalt: "#2563EB"
  dosage_amber: "#D97706"
typography:
  display_and_view_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ui_labels_descriptions_and_chat_bubbles: { family: "Inter", weights: [400, 500, 600] }
  dosage_times_rx_batch_ids_prices_and_eta_countdowns: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact 4px mobile rhythm inside the 390px mini-app shell: 16px horizontal screen gutter, 12px card gaps, 14px internal card padding, 44px minimum tap targets on every chip, stepper, and bottom-tab item. On desktop (>640px), generous 48px stage padding around a centered two-column composition (420px editorial rail + 390px architectural mobile viewport shell separated by 56px)."
radius: "18px on primary frosted cards, 14px on inner tiles and medication thumbnails, 9999px on symptom filter chips and status pills, 24px top corners on slide-up drawers, and 36px clean outer frame radius on the desktop showcase viewport container."
---

# Pharmacy Rx Refill Delivery Mini-App — Design System

## Overview
Build [BRAND], a mobile-first neighborhood pharmacy OTC storefront and prescription refill delivery mini-app serving [DISTRICT] with [COURIER_WINDOW] express courier delivery. On viewports <=640px it runs as a full-bleed edge-to-edge native mobile shell; on desktop (>640px) it presents a clean framed interactive mobile showcase beside a synchronized architectural control rail. Core workflows include symptom quick-filter chips, one-tap Rx refills, an interactive pill dosage reminder schedule, a live 30-minute courier ETA bar with an SVG neighborhood route map, pharmacist care chat preview, and slide-up express checkout, all backed by localStorage with zero external network requests.

- Audience: Neighborhood residents managing routine prescriptions, parents ordering urgent cold or allergy relief, and independent pharmacy operators launching a calm mobile-first delivery experience.
- Tone: Calm, clinically trustworthy, reassuring, crisp, and effortlessly scannable without cold hospital sterility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Mist Canvas** `#EEF5F7` — Primary frosted daylight background and desktop ambient stage
- **Porcelain Glass Surface** `#FFFFFF` — Elevated translucent frosted cards (78-92% opacity with subtle hairline borders and blur)
- **Deep Apothecary Ink** `#0F2429` — Primary headings, prices, dosage readouts, and high-contrast body copy
- **Calm Clinical Slate** `#4E666C` — Secondary descriptions, ingredient subtitles, inactive tab labels, and metadata
- **Apothecary Emerald** `#0E8A6E` — Primary CTA buttons, active tab indicators, refill-ready badges, and adherence progress
- **Mint Frost Tint** `#D8F4EA` — Soft emerald badge fills, active symptom chip backing, and verified safety banners
- **Courier Cobalt** `#2563EB` — Live 30-minute courier route line, active dispatch pin, and pharmacist online indicators
- **Dosage Amber** `#D97706` — Upcoming evening pill reminder tags, low-supply refill alerts, and attention highlights

## Typography
- **Display and view headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **UI labels, descriptions, and chat bubbles** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Dosage times, Rx batch IDs, prices, and ETA countdowns** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact 4px mobile rhythm inside the 390px mini-app shell: 16px horizontal screen gutter, 12px card gaps, 14px internal card padding, 44px minimum tap targets on every chip, stepper, and bottom-tab item. On desktop (>640px), generous 48px stage padding around a centered two-column composition (420px editorial rail + 390px architectural mobile viewport shell separated by 56px).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn crisp vector art and Lucide iconography with zero external image requests. Each OTC box, dropper bottle, soothing balm, and standing Rx vial features a bespoke minimalist SVG apothecary illustration with color-coded therapeutic bands and geometric dosage dots. The Delivery tab renders a detailed, layered vector neighborhood street map SVG with parks, avenues, dispensary pin, dashed animated courier trajectory, and destination pulse. The Care Chat pharmacist uses a clean geometric vector portrait medallion.

## Shapes
- Border radius: 18px on primary frosted cards, 14px on inner tiles and medication thumbnails, 9999px on symptom filter chips and status pills, 24px top corners on slide-up drawers, and 36px clean outer frame radius on the desktop showcase viewport container. (token: `full`)

## Components
- Responsive Shell & Desktop Architectural Showcase (Mobile <=640px: fixed full-viewport flex column with sticky top mini-app bar, independently scrollable main body, floating bag bar when cart has items, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[1040px] min-h-screen flex/grid stage aligning the 420px editorial rail and 390px framed mobile shell cleanly inside 1440x900 without clipping.)
- Mini-App Top Bar & Live 30-Min Courier ETA Ribbon (Sticky frosted glass header (backdrop-blur-md, bg-white/80, 1px hairline border) keeping total height compact at 58px; ETA ribbon sits in a 16px-inset frosted card with dual emerald-to-cobalt progress rail.)
- Symptom Quick-Filter Chips & One-Tap Rx Refill Strip (Horizontal overflow-x-auto chip rail with hidden scrollbar and 8px gap (min 36px pill height inside 44px tap band); horizontal snap-scroll refill cards (228px width) so the next card peeks smoothly.)
- OTC Catalog Grid & Slide-Up Express Checkout Drawer (2-column CSS grid with 12px gap and balanced card heights; Checkout Drawer slides up cleanly inside the mobile viewport container (max-h-[82%]) with drag-handle pill and sticky footer CTA.)
- Pill Dosage Reminder Schedule View (#/reminders) (Single-column stacked frosted cards with subtle left timeline rail connecting time-of-day badges; high-contrast tabular JetBrains Mono times.)
- Live 30-Min Courier Tracker View (#/delivery) (Top 220px interactive SVG map card with floating ETA pill overlay, followed by frosted stepper card and doorstep preference chips.)

## Do's and Don'ts
- Don't: Do not include any backend, remote API calls, analytics, CDN scripts, Google Fonts links, or external image URLs — every font, icon, and SVG visual must be bundled locally.
- Don't: Do not reference any real pharmacy chains, trademarked drug brands, commercial telehealth portals, or third-party super-app logos; keep every brand, medication, address, and pharmacist 100% fictional.
- Don't: Do not render a commercial smartphone hardware silhouette, notch, Dynamic Island, or hardware brand mark on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at viewports <=640px.
- Don't: Do not display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like Morning 08:00, 14-day streak, 28 min ETA, 2 refills left).
- Don't: Do not cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not ship source maps or leave any external link or unbundled asset in dist/.
- Don't: Do not mention VibeFather anywhere inside the app content other than the optional [CREDIT] variable.

## Motion
- Active tab indicator slides smoothly across the 4-item bottom navigation bar in 220ms cubic-bezier(0.22, 1, 0.36, 1).
- Slide-up checkout drawer and add-reminder bottom sheet spring into view in 260ms with subtle backdrop frost blur fade.
- Checking off a pill dosage slot animates the SVG circular adherence ring stroke-dashoffset smoothly in 360ms with tactile checkmark scale pop.
- Live 30-min courier ETA bar and SVG map marker pulse gently with a soft cobalt halo ring (disabled cleanly under prefers-reduced-motion).
- Symptom filter chips cross-fade catalog grid cards with a crisp 180ms subtle translateY(4px) settle and zero layout jank.

## Imagery
100% custom code-drawn crisp vector art and Lucide iconography with zero external image requests. Each OTC box, dropper bottle, soothing balm, and standing Rx vial features a bespoke minimalist SVG apothecary illustration with color-coded therapeutic bands and geometric dosage dots. The Delivery tab renders a detailed, layered vector neighborhood street map SVG with parks, avenues, dispensary pin, dashed animated courier trajectory, and destination pulse. The Care Chat pharmacist uses a clean geometric vector portrait medallion.

## Tone
Calm, clinically trustworthy, reassuring, crisp, and effortlessly scannable without cold hospital sterility.

---
— Prompt by VibeFather · https://vibefather.ai/t/pharmacy-rx-refill-delivery-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
