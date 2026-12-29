---
name: "Golf Tee-Time Caddie Booking Mini-App"
rounded: "full"
colors:
  warm_archival_paper: "#F6F1E7"
  clubhouse_cream: "#FDFBF6"
  deep_fairway_pine: "#153B2E"
  heritage_moss: "#2D5F4A"
  brushed_brass: "#B88A44"
  terracotta_flag: "#C45B3E"
  clubhouse_charcoal: "#1B2420"
  stone_slate: "#5C6660"
  linen_hairline: "#DFD7C8"
typography:
  editorial_club_headings_hole_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body_controls_caddie_profiles: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  tee_times_yardages_scorecard_numerals: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy editorial mobile cadence on <=640px with 16px side margins, 12px vertical card rhythm, >=44px touch targets for all score steppers and tee slots, and a 68px pinned bottom navigation bar. On desktop (>640px), centered two-column studio showcase (max-w-1160px, 48px gap) pairing the 396px x 812px unbranded mobile viewport with a 420px Clubhouse Scenario Deck inside 1440x900."
radius: "Understated tailored curves: 14px for tee-time cards and bottom sheets, 10px for hole selector chips and score buttons, 9999px for day pills and birdie circles, and 34px for the unbranded desktop viewport frame."
---

# Golf Tee-Time Caddie Booking Mini-App — Design System

## Overview
A mobile-first golf club tee-time booking, caddie & cart dispatch, vector hole yardage map, and 18-hole 4-player digital scorecard mini-program for [BRAND] in [REGION]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native club mini-app with zero horizontal overflow; on desktop (>640px) it presents a refined unbranded architectural mobile viewport showcase paired with quick scenario controls.

- Audience: Golf club members, resort guests, foursome organizers, and golf course operators who want an uncluttered editorial mobile booking experience combined with real on-course yardage and scoring utility.
- Tone: Heritage editorial, calm, refined, tactile, and crisp—like a finely printed linen clubhouse yardage book brought to life as a responsive mobile instrument.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Paper** `#F6F1E7` — Primary mobile canvas and warm heritage paper background
- **Clubhouse Cream** `#FDFBF6` — Elevated tee-time cards, scorecard cells, and slide-up bottom sheets
- **Deep Fairway Pine** `#153B2E` — Primary brand accent, active pills, fairway map base, and primary CTAs
- **Heritage Moss** `#2D5F4A` — Secondary fairway contour green, wind telemetry ring, and active states
- **Brushed Brass** `#B88A44` — Birdie score rings, senior caddie badges, and heritage crest trim
- **Terracotta Flag** `#C45B3E` — Pin flag indicator, bogey score squares, and hazard callout tags
- **Clubhouse Charcoal** `#1B2420` — Primary editorial serif titles, body ink, and high-contrast numerals
- **Stone Slate** `#5C6660` — Secondary course metrics, yardage captions, and handicap labels
- **Linen Hairline** `#DFD7C8` — Crisp 1px stationery rules, scorecard table lines, and viewport frame seams

## Typography
- **Editorial Club Headings & Hole Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Body, Controls & Caddie Profiles** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Tee Times, Yardages & Scorecard Numerals** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy editorial mobile cadence on <=640px with 16px side margins, 12px vertical card rhythm, >=44px touch targets for all score steppers and tee slots, and a 68px pinned bottom navigation bar. On desktop (>640px), centered two-column studio showcase (max-w-1160px, 48px gap) pairing the 396px x 812px unbranded mobile viewport with a 420px Clubhouse Scenario Deck inside 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics with zero external image requests: bespoke minimalist crossed-flag & pine crest SVG, animated SVG wind-vector telemetry compass, interactive topographic SVG hole yardage mini-maps with fairways/bunkers/water/green contours and distance arcs, stylized geometric caddie badge medallions, and Lucide vector icons.

## Shapes
- Border radius: Understated tailored curves: 14px for tee-time cards and bottom sheets, 10px for hole selector chips and score buttons, 9999px for day pills and birdie circles, and 34px for the unbranded desktop viewport frame. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Clubhouse Scenario Showcase (Responsive breakpoint switch at 640px (`sm:`). Mobile runs full-bleed flex-col shell; desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column stage (`gap-12`) cleanly framed inside 1440x900.)
- Clubhouse Top Bar & Live Weather-Wind Telemetry Strip (58px warm-paper header with 1px bottom #DFD7C8 hairline rule, followed by a compact 4-column telemetry band on #FDFBF6 with tabular-nums mono readouts.)
- Tee Times Tab — Course Routing Switch, Slot Grid & Booking Sheet (Clean 2-column slot card grid inside 16px horizontal gutters with 10px gaps, clear hairline borders, #153B2E active fill, and bottom-sheet drawer anchored strictly inside the mobile shell.)
- Hole Map Tab — Interactive Vector Yardage Mini-Map & Pin Depth (Horizontal hole pill strip, elevated #153B2E framed topographic map container with overlaid mono legend chips, compact tee/pin pill toggles, and 3-column yardage bar.)
- Scorecard Tab — 18-Hole 4-Player Interactive Digital Scorecard (Editorial ledger rows with crisp 1px #DFD7C8 separators, tabular-nums mono scoring columns, generous 44px touch stepper targets, and zero horizontal overflow on 390px.)
- Caddie & Cart Tab — Looper Dispatch, Cart Fleet & Turn Order (Selectable editorial service cards with left geometric crest badges, toggle switches for cart fleet add-ons, compact turn-order counter rows, and 68px pinned warm-paper bottom navigation bar.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, external image URLs, stock photo hotlinks, or CDN font links; every visual and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, tee sheets, scorecards, or footer.
- Don't: No real golf clubs, real golf tournaments, real tour pros, real club brands, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never show a desktop phone frame or outer showcase sidebar on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate tee times, active hole map, 9 completed holes of the 4-player scorecard, and caddie roster immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content must render immediately and respect prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 180ms cubic-bezier(0.22, 1, 0.36, 1) pill transitions across course loops, day tabs, and bottom navigation items
- 240ms smooth bottom-sheet slide-up with warm charcoal backdrop veil for Tee-Time Booking Confirmation and Round Leaderboard summaries
- Animated SVG compass needle rotation and fairway landing-ring pulse when switching wind presets or tapping points on the vector hole mini-map
- Crisp 140ms scale detent on scorecard stroke/putt +/- buttons with instant birdie-ring or bogey-square highlight transition

## Imagery
100% crisp code-drawn graphics with zero external image requests: bespoke minimalist crossed-flag & pine crest SVG, animated SVG wind-vector telemetry compass, interactive topographic SVG hole yardage mini-maps with fairways/bunkers/water/green contours and distance arcs, stylized geometric caddie badge medallions, and Lucide vector icons.

## Tone
Heritage editorial, calm, refined, tactile, and crisp—like a finely printed linen clubhouse yardage book brought to life as a responsive mobile instrument.

---
— Prompt by VibeFather · https://vibefather.ai/t/golf-tee-time-caddie-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
