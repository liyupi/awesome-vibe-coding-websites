---
name: "Swimming Pool Lane & Pass Mini-App"
rounded: "full"
colors:
  glacial_pool_mist: "#EEF6FA"
  frosted_mineral_glass: "#FFFFFF"
  tonal_lagoon_wash: "#D9F0FA"
  deep_abyss_navy: "#0D2538"
  harbor_slate: "#4D6B7E"
  cerulean_lane_blue: "#0284C7"
  sunlit_reef_teal: "#0D9488"
  buoy_coral: "#E85D4A"
typography:
  screen_titles_lane_pace_headers_weekly_distance_hero_figure_and_pass_header: { family: "Outfit", weights: [500, 600, 700] }
  lane_etiquette_notes_booking_descriptions_locker_details_and_navigation_tabs: { family: "Inter", weights: [400, 500, 600] }
  water_temperature_27_5_c_ph_7_4_100m_swim_pace_lap_counts_slot_times_and_locker_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px athletic grid inside the 390px mobile shell: 16px outer screen gutters, 12px card rhythm, 14px frosted card padding, and >=44px touch targets on all lane rows, pace filter chips, session tiles, punch-card buttons, and bottom tabs. On desktop (>640px), generous 40px studio padding centering a 410px synchronized overview rail and 390px architectural mobile viewport shell separated by 52px."
radius: "22px on the 8-lane pool diagram card, 10-swim punch card, and QR pass card, 16px on session booking tiles and swim log cards, 9999px on water telemetry pills, pace filter chips, and punch tokens, and 36px clean outer radius on the desktop architectural mobile shell."
---

# Swimming Pool Lane & Pass Mini-App — Design System

## Overview
Build [BRAND], a mobile-first aquatic center lap-lane reservation, real-time water temperature and crowding monitor, swim log, and digital pass mini-app for [POOL_WING], featuring a live [WATER_TEMP] water clarity telemetry pill, an interactive 8-lane pool occupancy diagram across Slow, Medium, and Fast lanes, a tactile [PUNCH_PACK] punch card, and a smart [LOCKER_CODE] QR check-in wallet. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it displays a clean minimalist framed interactive mobile showcase beside a synchronized architectural overview rail. All lane bookings, punched swims, locker selections, and logged lap sessions persist to localStorage with zero external network calls.

- Audience: Daily lap swimmers checking lane space and water temperature before heading to the pool, boutique aquatic clubs, and health-fitness mobile product teams.
- Tone: Crisp, sunlit, athletic, calm, and high-clarity — like stepping onto a fresh morning indoor pool deck.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Glacial Pool Mist** `#EEF6FA` — Primary frosted daylight aquatic canvas for the mobile shell and desktop stage
- **Frosted Mineral Glass** `#FFFFFF` — Elevated translucent deck cards, water telemetry strip, punch card, and bottom bar (86-96% opacity)
- **Tonal Lagoon Wash** `#D9F0FA` — Expressive tonal surface fill for pool basin backdrop, selected lane accents, and active metric badges
- **Deep Abyss Navy** `#0D2538` — Primary display titles, lane numerals, water telemetry readouts, and WCAG AA body copy
- **Harbor Slate** `#4D6B7E` — Secondary pace etiquette copy, locker zone labels, session durations, and inactive tab icons
- **Cerulean Lane Blue** `#0284C7` — Primary interactive CTA fill, Fast/Medium pace active pill, punched swim stamps, and progress ring
- **Sunlit Reef Teal** `#0D9488` — Open Slow lane indicator, 99% crystal clarity badge, UV clean check, and confirmed booking pill
- **Buoy Coral** `#E85D4A` — High-occupancy peak lane warning badge and full-lane indicator

## Typography
- **Screen titles, lane pace headers, weekly distance hero figure, and pass header** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **Lane etiquette notes, booking descriptions, locker details, and navigation tabs** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Water temperature 27.5°C, pH 7.4, /100m swim pace, lap counts, slot times, and locker IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px athletic grid inside the 390px mobile shell: 16px outer screen gutters, 12px card rhythm, 14px frosted card padding, and >=44px touch targets on all lane rows, pace filter chips, session tiles, punch-card buttons, and bottom tabs. On desktop (>640px), generous 40px studio padding centering a 410px synchronized overview rail and 390px architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn crisp aquatic SVG artwork and Lucide iconography with zero external image requests. Includes a bespoke wave-lane geometric SVG mark for [BRAND], a detailed interactive 8-lane 50m Olympic pool SVG occupancy diagram (with blue gradient water lanes, floating lane-rope buoy dividers, circle-swim directional arrows, and live swimmer dots), a circular SVG weekly-distance progress ring, a 7-session SVG distance bar chart, 10 circular wave-seal punch stamps, and a crisp geometric SVG turnstile/locker QR code.

## Shapes
- Border radius: 22px on the 8-lane pool diagram card, 10-swim punch card, and QR pass card, 16px on session booking tiles and swim log cards, 9999px on water telemetry pills, pace filter chips, and punch tokens, and 36px clean outer radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Aquatic Showcase (Mobile <=640px: full-viewport flex column with 58px sticky frosted top bar, scrollable main screen, and 68px fixed frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 fitting cleanly inside 1440x900.)
- Sticky Aquatic Header & 27.5°C Water Clarity Telemetry Pill (58px sticky frosted header (bg-white/86 backdrop-blur-md border-b border-[#0D2538]/8) plus compact 16px-inset interactive telemetry pill with JetBrains Mono tabular figures.)
- Interactive 8-Lane Pool Occupancy Diagram (#/pool) (Tonal pace filter row, 250px crisp interactive SVG 8-lane pool diagram inside a 22px frosted frame with >=44px tap accessibility on lane selection, followed by the live Selected Lane Inspector card.)
- Lap-Lane Slot Booking & Locker Zone Picker (#/book) (Relative day segmented pills, compact 45-min session cards with crowd-level dot badges, 3-column locker zone chips, gear toggles, and sticky bottom confirm action.)
- Personal Swim Log & 100m Pace Analytics (#/log) (Split weekly ring + KPI frosted card, 150px SVG bar chart card, collapsible tactile log composer, and compact session history cards.)
- 10-Swim Punch Card & Smart Locker QR Wallet (#/pass) (Frosted 10-Swim Punch Card with 2x5 tactile 44px punch circles, followed by the Turnstile & Locker QR Pass card featuring a 108px crisp geometric SVG QR block.)

## Do's and Don'ts
- Don't: Do NOT use any real swimwear brands, athletic club chains, municipal pool names, or third-party super-app names; keep every club, wing, lane schedule, and member detail 100% fictional.
- Don't: Do NOT make any external network requests, external CDN font links, remote image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT render a fake commercial smartphone bezel, notch, Dynamic Island, or hardware logo on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like 'Today', 'Tomorrow', 'In 2 Days', '12:15', 'S1–S7').
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any of the 8 SVG pool lanes highlights its cerulean water channel and transitions the inline Selected Lane Inspector card smoothly in 220ms ease-out.
- Subtle horizontal water-ripple highlight lines drift gently inside the SVG pool lanes and pause cleanly under prefers-reduced-motion: reduce.
- Punching a swim stamp on the 10-Swim Punch Card plays a crisp 240ms spring scale-settle on the newly stamped cerulean wave seal.
- Logging a new swim session smoothly animates the SVG weekly distance ring and adds the bar to the 7-session chart in 260ms.
- Bottom tab indicator pill slides cleanly in 220ms cubic-bezier(0.22, 1, 0.36, 1) with 160ms view crossfade.

## Imagery
100% custom code-drawn crisp aquatic SVG artwork and Lucide iconography with zero external image requests. Includes a bespoke wave-lane geometric SVG mark for [BRAND], a detailed interactive 8-lane 50m Olympic pool SVG occupancy diagram (with blue gradient water lanes, floating lane-rope buoy dividers, circle-swim directional arrows, and live swimmer dots), a circular SVG weekly-distance progress ring, a 7-session SVG distance bar chart, 10 circular wave-seal punch stamps, and a crisp geometric SVG turnstile/locker QR code.

## Tone
Crisp, sunlit, athletic, calm, and high-clarity — like stepping onto a fresh morning indoor pool deck.

---
— Prompt by VibeFather · https://vibefather.ai/t/swimming-pool-lane-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
