---
name: "Indoor Golf Simulator Bay Mini-App"
rounded: "full"
colors:
  clubhouse_obsidian: "#090C0A"
  charcoal_lounge_surface: "#111613"
  smoked_slate_card: "#18201B"
  fairway_emerald: "#1F9D67"
  brushed_champagne_brass: "#CFA86A"
  chalk_ivory_ink: "#F2F0E8"
  muted_limestone_ink: "#97A098"
  crimson_hazard: "#D95B5B"
  architectural_hairline: "#232C26"
typography:
  architectural_clubhouse_headings_club_wordmark_course_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  navigation_labels_booking_controls_filters_hospitality_menu_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  carry_yardage_ball_speed_rpm_spin_time_slots_prices_bay_door_pins: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True 3-breakpoint responsive mobile-first shell: 16px mobile outer padding with 12px card rhythm and 88px clearance above the fixed bottom tab bar; tablet (>=768px) adopts a 212px left navigation rail + 24px content gutters; desktop (>=1200px) renders a 3-column command layout (248px left rail, fluid central architectural/telemetry canvas max 960px, and docked 348px right live booking panel) with 24px vertical spacing."
radius: "Crisp architectural geometry: 14px on primary floorplan and telemetry containers, 10px on bay selector cards and hourly slot buttons, 8px on compact telemetry KPI readouts, and 999px full-pill status badges and filter chips."
---

# Indoor Golf Simulator Bay Mini-App — Design System

## Overview
Build a dark luxury, architectural minimal mobile-first simulator bay booking and swing telemetry mini-app for [BRAND], a private indoor golf lounge in [CITY_DISTRICT] at [CLUB_ADDRESS], welcoming member [MEMBER_NAME] with featured virtual course [DEFAULT_COURSE]. Members click directly on an interactive procedural SVG clubhouse bay floorplan (Standard Radar, Left-Hand Dual, and VIP Lounge bays), reserve real-time hourly time slots, configure virtual championship courses and club-rental or lounge add-ons, inspect personal carry-distance and shot-dispersion telemetry on interactive SVG radar charts, and unlock a persistent localStorage-backed QR bay access pass.

- Audience: Private indoor golf club members, competitive amateur golfers tracking carry-distance gapping, left- and right-handed playing groups booking VIP lounge suites, and urban professionals reserving evening simulator sessions.
- Tone: Architectural dark luxury and quiet precision — blending private-club hospitality with crisp launch-monitor engineering data, zero noisy sports-bar clutter, and zero real-world golf brand names.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Clubhouse Obsidian** `#090C0A` — Primary full-bleed viewport background with deep dark-green architectural undertone
- **Charcoal Lounge Surface** `#111613` — Elevated panels, navigation rail, bottom tab bar, and SVG floorplan drafting frame
- **Smoked Slate Card** `#18201B` — Interactive slot cells, course cards, club-selector pills, and KPI readout tiles
- **Fairway Emerald** `#1F9D67` — Signature optical-radar emerald accent for available bays, 90% dispersion ellipse, shot arcs, and live checked-in status
- **Brushed Champagne Brass** `#CFA86A` — Luxury clubhouse metallic accent for VIP Lounge bays, selected states, mean carry crosshairs, and primary CTA highlights
- **Chalk Ivory Ink** `#F2F0E8` — Primary headings, telemetry metrics, active navigation text, and high-contrast pass copy
- **Muted Limestone Ink** `#97A098` — Secondary bay dimensions, course yardages, and chart axis labels with >= 6.8:1 WCAG AA contrast on dark surfaces
- **Crimson Hazard** `#D95B5B` — Booked/occupied bay warning on the floorplan, peak demand badge, and extreme-offline shot markers
- **Architectural Hairline** `#232C26` — Crisp 1px structural rules, blueprint bay walls, radar yardage rings, and card borders

## Typography
- **Architectural clubhouse headings, club wordmark & course titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Navigation labels, booking controls, filters & hospitality menu copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Carry yardage, ball speed, RPM spin, time slots, prices & bay door PINs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True 3-breakpoint responsive mobile-first shell: 16px mobile outer padding with 12px card rhythm and 88px clearance above the fixed bottom tab bar; tablet (>=768px) adopts a 212px left navigation rail + 24px content gutters; desktop (>=1200px) renders a 3-column command layout (248px left rail, fluid central architectural/telemetry canvas max 960px, and docked 348px right live booking panel) with 24px vertical spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke dark-luxury procedural SVG visual system: an architectural top-down clubhouse bay floorplan (with screen walls, dual LH/RH hitting strips, lounge banquettes, and status illumination), 6 procedural topographic golf-hole contour maps for the virtual courses, dual interactive swing telemetry charts (top-down carry/dispersion radar + side-profile parabolic ball-flight trajectory), minimalist geometric brass club crest, and deterministic vector SVG QR access matrices. Zero stock photos.

## Shapes
- Border radius: Crisp architectural geometry: 14px on primary floorplan and telemetry containers, 10px on bay selector cards and hourly slot buttons, 8px on compact telemetry KPI readouts, and 999px full-pill status badges and filter chips. (token: `full`)

## Components
- Adaptive Clubhouse Shell (Top Bar, Left Rail, Mobile Bottom Tabs & Docked Booking Panel) (Full-bleed dark viewport (`min-h-dvh bg-[#090C0A] text-[#F2F0E8]`) with ZERO fake phone frame. Mobile (<768px): sticky 60px top header + fluid workspace + fixed 68px frosted obsidian bottom tab bar (`4` destinations, >= 48px touch targets). Tablet (768px–1199px): persistent 212px left rail + fluid workspace + slide-over booking summary drawer. Desktop (>=1200px): 3-column architectural layout (`248px` rail | `minmax(0, 1fr)` main stage | `348px` sticky booking summary).)
- Interactive Architectural SVG Club Bay Floorplan (Spacious dark architectural blueprint card (`bg-[#111613] border border-[#232C26] rounded-[14px] p-4 sm:p-5`) with responsive full-width SVG (`aspect-[19/10]` or adaptive min-height so every bay label and clickable hit area stays legible on 390px mobile without horizontal overflow) paired with a 3-column spec strip below.)
- Real-Time Hourly Slot Grid & Session Configuration (2-column slot grid on mobile (<640px) and 4-column crisp matrix on tablet/desktop inside a charcoal surface panel with hairline cell dividers.)
- Virtual Championship Course Switcher with Procedural SVG Contour Maps (1-column on mobile, 2-column balanced gallery on tablet/desktop (`grid-cols-1 md:grid-cols-2 gap-4`), crowned by the compact dark-glass Bay Simulation Presets bar.)
- Club-Set Rental & Clubhouse Lounge Drinks Add-On Cart (2-column compact hospitality list grid on tablet/desktop, 1-column spacious rows on mobile with >= 44px touch stepper targets.)
- Club Selector Strip, Unit Toggle & KPI Telemetry Bar (Horizontally scrollable club pill bar (zero page overflow) paired with a 2×3 (mobile) or 6-column (desktop) dark slate KPI grid.)

## Do's and Don'ts
- Don't: NEVER wrap the application in a fake smartphone bezel, device frame mockup, notch, or simulated phone status bar — the full viewport must act as the responsive mini-app.
- Don't: NEVER include hardcoded calendar years (2024, 2025, 2026, 2027) or fixed calendar dates anywhere in the UI, booking slots, shot logs, passes, or footer — use strictly relative labels ('Today', 'Tomorrow', 'Daily 07:00–23:00', 'Session #01').
- Don't: NEVER mention real golf brands, launch monitor companies, club/ball manufacturers, famous real-world golf courses, tour organizations, or competitor names anywhere in copy, code, or sample data.
- Don't: NEVER load Google Fonts, external CDN scripts, or stock photographs (no Unsplash, Pexels, or Pixabay) — use self-hosted Fontsource fonts and crisp procedural SVG graphics only.
- Don't: NEVER build a backend, make external API calls, or require login/payment credentials — persist all bookings, course presets, add-on carts, custom simulated shots, and QR passes locally in localStorage.
- Don't: NEVER ship source maps in dist/ (set build.sourcemap: false) or include src/ files in dist/, and always keep Vite base: './' with hash routing (#/, #/courses, #/telemetry, #/pass).
- Don't: NEVER hide content behind opacity: 0 or clip-path reveal traps that stall headless rendering — all views and SVG charts must render immediately visible on initial paint.
- Don't: NEVER leave empty initial states on the Bay Floorplan, Courses, Swing Telemetry Radar, or QR Access Pass — pre-populate realistic bays, 8 clubs of shot telemetry, starter lounge add-on, and 1 confirmed QR bay pass in src/content.ts.
- Don't: NEVER mention VibeFather anywhere inside the club UI except the optional subtle [CREDIT] footer link when provided.

## Motion
- Precision detent feedback on bay tiles, time slots, and club pills (scale 0.98 on press with 160ms cubic-bezier(0.22, 1, 0.36, 1) settle).
- Smooth SVG transition (260ms ease-out) when morphing the shot-dispersion ellipse, recalculating mean carry crosshairs, or plotting a newly simulated practice shot along the side-profile ball-flight curve.
- Subtle emerald radar pulse ring around the currently selected bay on the architectural floorplan SVG (static crisp ring under prefers-reduced-motion).
- Clean 180ms view fade-lift (10px translateY) across Bays, Courses, Telemetry, and Access Pass routes; all sections always visible on initial paint with zero opacity-0 scroll-reveal traps.
- Full @media (prefers-reduced-motion: reduce) compliance disabling animated pulses and flight trails in favor of instant crisp plots.

## Imagery
100% bespoke dark-luxury procedural SVG visual system: an architectural top-down clubhouse bay floorplan (with screen walls, dual LH/RH hitting strips, lounge banquettes, and status illumination), 6 procedural topographic golf-hole contour maps for the virtual courses, dual interactive swing telemetry charts (top-down carry/dispersion radar + side-profile parabolic ball-flight trajectory), minimalist geometric brass club crest, and deterministic vector SVG QR access matrices. Zero stock photos.

## Tone
Architectural dark luxury and quiet precision — blending private-club hospitality with crisp launch-monitor engineering data, zero noisy sports-bar clutter, and zero real-world golf brand names.

---
— Prompt by VibeFather · https://vibefather.ai/t/indoor-golf-simulator-bay-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
