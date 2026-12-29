---
name: "Pilates Yoga Studio Booking Mini-App"
rounded: "full"
colors:
  alabaster_cream: "#FAF7F2"
  sage_linen_stage: "#ECE6DC"
  silk_plaster_card: "#FFFFFF"
  deep_eucalyptus_sage: "#4E6857"
  mist_sage_wash: "#E6EEE8"
  sandstone_clay: "#B57458"
  warm_charcoal_ink: "#23201C"
  stone_taupe_muted: "#6E655B"
  travertine_hairline: "#E3DACD"
typography:
  editorial_display_studio_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_times_bed_ids_credits: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy 4px/8px boutique mobile rhythm: 16px horizontal padding, generous 14px vertical breathing room between class cards, >=44px touch targets on every day chip, reformer carriage, waitlist switch, and bottom tab item, with 76px clearance above the sticky 4-tab mobile bar. On desktop (>640px), balanced centered two-column stage (max-w-5xl, gap-10, 24px outer padding) pairing a 402px x min(820px, calc(100vh - 48px)) interactive mobile viewport with a 340px scenario & studio preview rail."
radius: "Class and instructor cards 20px, reformer floorplan carriages 12px, day strip pills & discipline chips 9999px, bottom sheet top-28px, embossed check-in pass 24px, desktop interactive mobile viewport 28px with hairline 1px #D8CFC2 border and soft plaster shadow (0 24px 60px -22px rgba(35,32,28,0.14))."
---

# Pilates Yoga Studio Booking Mini-App — Design System

## Overview
An interactive mobile-first reformer pilates and boutique yoga class booking mini-app for [BRAND] at [STUDIO_LOCATION], featuring [STUDIO_ROOM] for member [MEMBER_NAME]. Guests browse a weekly horizontal day strip, pick exact numbered reformer beds on an architectural SVG studio floorplan, toggle priority waitlists, explore instructor specialties, manage a class-pack credit wallet, and check in with an animated QR studio pass.

- Audience: Boutique wellness studio members booking weekly reformer and yoga sessions on mobile phones, plus studio founders and product designers reviewing the complete booking and check-in experience on desktop.
- Tone: Serene, tactile, refined, and architectural — like an alabaster plaster wellness sanctuary paired with an editorial print lookbook.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Cream** `#FAF7F2` — Primary mini-app scrollable canvas and calm warm-paper surface
- **Sage Linen Stage** `#ECE6DC` — Desktop (>640px) outer editorial studio stage backdrop framing the centered interactive mobile viewport and control column
- **Silk Plaster Card** `#FFFFFF` — Class schedule rows, reformer floorplan drawer, instructor cards, credit wallet packs, and check-in pass
- **Deep Eucalyptus Sage** `#4E6857` — Primary reservation CTA, selected reformer carriage fill, active day pill, checked-in badge, and primary hero accent
- **Mist Sage Wash** `#E6EEE8` — Subtle botanical highlight tint for available spots, active discipline pills, and QR scanning glow
- **Sandstone Clay** `#B57458` — Secondary editorial accent for waitlist priority ribbons, candlelight class markers, warm portrait trims, and secondary hero accent
- **Warm Charcoal Ink** `#23201C` — Delicate serif studio headings, session titles, and WCAG AA primary ink
- **Stone Taupe Muted** `#6E655B` — Session durations, room metadata, credit pack descriptions, and subtle captions
- **Travertine Hairline** `#E3DACD` — 1px architectural card borders, floorplan room walls, and pass perforation lines

## Typography
- **Editorial Display & Studio Headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Times, Bed IDs & Credits** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy 4px/8px boutique mobile rhythm: 16px horizontal padding, generous 14px vertical breathing room between class cards, >=44px touch targets on every day chip, reformer carriage, waitlist switch, and bottom tab item, with 76px clearance above the sticky 4-tab mobile bar. On desktop (>640px), balanced centered two-column stage (max-w-5xl, gap-10, 24px outer padding) pairing a 402px x min(820px, calc(100vh - 48px)) interactive mobile viewport with a 340px scenario & studio preview rail.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external images or CDN links. Every visual element is rendered via bespoke, delicate inline SVG artwork inside src/components/StudioArt.tsx: an architectural top-down 10-carriage Reformer Floorplan (with sunlit north windows, mirror podium, and detailed wood-rail carriage silhouettes), fine-line botanical & sun-arch studio emblems, minimalist editorial gouache-line portrait medallions for all 4 instructors, a circular credit usage ring, and a crisp deterministic check-in QR code.

## Shapes
- Border radius: Class and instructor cards 20px, reformer floorplan carriages 12px, day strip pills & discipline chips 9999px, bottom sheet top-28px, embossed check-in pass 24px, desktop interactive mobile viewport 28px with hairline 1px #D8CFC2 border and soft plaster shadow (0 24px 60px -22px rgba(35,32,28,0.14)). (token: `full`)

## Components
- Responsive Shell & Alabaster Editorial Stage (Mobile <=640px: 100vw x 100dvh flex-col overflow-hidden native shell. Desktop >640px: min-h-screen centered flex row (gap-10) pairing the interactive 402px mobile viewport on the left with the 340px alabaster control column on the right.)
- Mini-App Header, Upcoming Pass Banner & Weekly Day Strip (Sticky header (56px) + sculptural sage/alabaster upcoming booking card (108px height) + horizontally scrollable 7-day capsule strip (64px height) + compact discipline filter pills.)
- Curated Class Timetable & Priority Waitlist Toggle (Single-column scrollable timetable with 12px card rhythm, crisp 1px #E3DACD card hairlines, tabular time column on the left, and 84px bottom clearance above the sticky tab bar.)
- Visual Studio Floorplan Reformer Bed Picker Sheet (Anchored bottom sheet constrained inside the mobile viewport (max-h-[86%], rounded-t-[28px], drag handle, legend strip, architectural SVG floorplan viewport, pinned reservation footer bar).)
- Instructor Specialty Cards & Teaching Rhythm (Scrollable vertical editorial stack inside the mobile viewport with generous plaster card whitespace, serif instructor names, and horizontal specialty pill tags.)
- Credit Balance Membership Card & Pack Top-Up (Hero membership card at top, 2-column or stacked selectable pack cards with tabular per-class pricing, and a clean monochrome activity ledger underneath.)

## Do's and Don'ts
- Don't: Never mention any real boutique fitness aggregators, gym chains, studio software platforms, or real messaging super-apps anywhere in UI, copy, code, or comments.
- Don't: Never draw a recognizable commercial smartphone hardware silhouette, camera notch, dynamic island, or fake real-world OS status bar.
- Don't: Never display calendar years (such as 2025 or 2026), copyright years, or calendar date strings anywhere in the day strip, class cards, wallet ledger, or check-in pass; use weekday names and relative indicators (Today, Tomorrow, Just now) only.
- Don't: Never make external network requests: zero CDN fonts, zero external stock photos, zero analytics, zero backend API calls.
- Don't: Never produce horizontal overflow at 390x844 mobile or 1440x900 desktop; at <=640px the mini-app must render strictly edge-to-edge native full-viewport without outer desktop studio framing.
- Don't: Never show an empty schedule, zero credits, or empty check-in pass on initial load: pre-populate a full weekly schedule, 7 remaining credits, 1 confirmed reformer reservation (Bed R-04), and 1 waitlist-ready full class.
- Don't: Never output source maps in dist/ (build.sourcemap must be false) and always use relative Vite paths (base: './').
- Don't: Never use VibeFather as the studio name or anywhere inside the site except the optional subtle [CREDIT] link.

## Motion
- Selecting a reformer carriage on the architectural floorplan triggers a gentle 200ms sage fill & 1.04 spring settle with live carriage details sliding into the bottom footer bar.
- Reformer floorplan bottom sheet glides up smoothly over 280ms cubic-bezier(0.22, 1, 0.36, 1) with a warm alabaster-charcoal backdrop scrim.
- Check-in pass QR features a calm, continuous 2.6s vertical translucent eucalyptus light-sweep shimmer indicating live pass readiness.
- Toggling waitlist priority or purchasing a credit pack updates balances and status badges with crisp 200ms check transitions and subtle toast confirmation.
- All animations respect prefers-reduced-motion: reduce by disabling shimmer sweeps and transforms while retaining crisp state transitions.

## Imagery
Zero external images or CDN links. Every visual element is rendered via bespoke, delicate inline SVG artwork inside src/components/StudioArt.tsx: an architectural top-down 10-carriage Reformer Floorplan (with sunlit north windows, mirror podium, and detailed wood-rail carriage silhouettes), fine-line botanical & sun-arch studio emblems, minimalist editorial gouache-line portrait medallions for all 4 instructors, a circular credit usage ring, and a crisp deterministic check-in QR code.

## Tone
Serene, tactile, refined, and architectural — like an alabaster plaster wellness sanctuary paired with an editorial print lookbook.

---
— Prompt by VibeFather · https://vibefather.ai/t/pilates-yoga-studio-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
