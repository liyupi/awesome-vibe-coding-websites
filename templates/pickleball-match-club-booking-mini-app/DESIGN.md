---
name: "Pickleball Match Club Booking Mini-App"
rounded: "full"
colors:
  sunlit_court_mist: "#F3F7F4"
  frosted_porcelain: "#FFFFFF"
  deep_navy_ink: "#13262F"
  slate_baseline: "#536972"
  championship_court_blue: "#1B6EF3"
  kinetic_rally_lime: "#B8F228"
  coral_match_punch: "#FF6B35"
  ice_baseline_tint: "#E8F1FD"
typography:
  club_wordmark_screen_headings_match_titles_and_big_cta_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  match_cards_court_details_paddle_specs_and_helper_hints: { family: "Inter", weights: [400, 500, 600] }
  live_11_point_scoreboard_digits_3_0_3_5_4_0_ratings_booking_pass_codes_and_prices: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px mobile rhythm inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card gaps, 14px card internal padding, and >=44px tap targets on every skill pill, Join Spot button, court tile, scoreboard button, and bottom nav tab. On desktop (>640px), balanced 40px viewport padding centering a 410px club overview rail and a 390px minimalist mobile viewport shell separated by 52px."
radius: "20px on frosted match cards and scoreboard panels, 14px on court selector tiles and paddle add-on rows, 9999px on skill-tier pills, serve indicators, and booking badges, 24px top radius on host-match and booking drawers, and 36px clean outer corner radius on the desktop architectural mobile shell."
---

# Pickleball Match Club Booking Mini-App — Design System

## Overview
Build [BRAND], a mobile-first social pickleball club open-play lobby, outdoor/indoor court reservation, paddle demo rental, and live doubles 11-point scorekeeper mini-app at [CLUB_ZONE], hosted with club pro [HEAD_PRO], [COURT_RATE] court bookings, and [DEMO_FEE] carbon paddle add-ons. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase alongside a synchronized live overview rail. All match joins, court bookings, paddle demo add-ons, and live doubles scoreboard rallies persist to localStorage with zero backend calls.

- Audience: Social pickleball players looking for balanced 3.0/3.5/4.0+ open-play games, neighborhood racket clubs modernizing court check-ins, and sports community founders.
- Tone: Playful, sunlit, energetic, crisp frosted daylight, minimalist yet warmly social and easy to read court-side.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Court Mist** `#F3F7F4` — Primary bright frosted-daylight background for the mobile canvas and desktop studio backdrop
- **Frosted Porcelain** `#FFFFFF` — Translucent daylight frosted glass cards, court pills, and bottom sheets (88-96% opacity)
- **Deep Navy Ink** `#13262F` — Primary headings, scoreboard numerals, active court labels, and WCAG AAA body copy
- **Slate Baseline** `#536972` — Secondary skill descriptions, player roster captions, court surface specs, and inactive tabs
- **Championship Court Blue** `#1B6EF3` — Primary outdoor/indoor court surface fill, Team A scoreboard accent, and primary CTA buttons
- **Kinetic Rally Lime** `#B8F228` — Signature playful pickleball highlight for live serve beacon, active spot badges, and open court aprons
- **Coral Match Punch** `#FF6B35` — Team B scoreboard identity, last-spot urgency pill, match-point banner, and indoor warmth accent
- **Ice Baseline Tint** `#E8F1FD` — Soft airy blue tint for active skill pills, court kitchen zones, and paddle spec chips

## Typography
- **Club wordmark, screen headings, match titles, and big CTA labels** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Match cards, court details, paddle specs, and helper hints** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live 11-point scoreboard digits, 3.0/3.5/4.0+ ratings, booking pass codes, and prices** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px mobile rhythm inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card gaps, 14px card internal padding, and >=44px tap targets on every skill pill, Join Spot button, court tile, scoreboard button, and bottom nav tab. On desktop (>640px), balanced 40px viewport padding centering a 410px club overview rail and a 390px minimalist mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn crisp vector SVG graphics and Lucide icons with zero external image fetches. Includes a bespoke perforated-pickleball and paddle emblem for [BRAND], playful colorful geometric avatar badges for players, an interactive top-down SVG outdoor/indoor pickleball court complex with kitchen (NVZ) zones and selectable court numbers, a mini doubles service-box court diagram on the scoreboard showing active right/left serve position, clean vector silhouettes for the 4 demo paddles, and a deterministic SVG member check-in matrix pass.

## Shapes
- Border radius: 20px on frosted match cards and scoreboard panels, 14px on court selector tiles and paddle add-on rows, 9999px on skill-tier pills, serve indicators, and booking badges, 24px top radius on host-match and booking drawers, and 36px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px frosted header, scrollable active screen, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.)
- Sticky Club Top Bar & Live Court Pulse Strip (58px sticky frosted header (bg-white/88 backdrop-blur-md border-b border-[#13262F]/8) with crisp tabular mono counts and zero wrap at 390px.)
- Skill-Tier Open-Play Match Lobby (#/lobby) (Sticky-feel frosted filter row followed by breathable 12px-spaced frosted cards (rounded-[20px], p-4) with high-contrast Deep Navy Ink titles and JetBrains Mono spot ratios.)
- Outdoor & Indoor Court Reservation + Paddle Demo Add-On (#/courts) (Segmented environment pill, 195px interactive SVG court complex diagram with legend, horizontal slot chips, compact paddle add-on toggle cards, and sticky-feeling itemized booking confirmation card.)
- Interactive Doubles 11-Point Scorekeeper with Serve Indicator (#/scoreboard) (Official 3-number callout pill, compact 88px live service-box SVG diagram, 2-column oversized numeric team score cards, stacked >=52px primary thumb controls, and compact rally history pills.)
- Paddle Demo Locker & Club Member Pass (#/gear) (Compact top Member Pass card with SVG QR block, 2x2 or stacked demo paddle cards with crisp vector paddle art, and active bookings list cleanly spaced above the bottom tab bar.)

## Do's and Don'ts
- Don't: Do NOT use any real pickleball paddle manufacturers, professional pickleball leagues, rating trademarks, or commercial super-app names; keep every club, paddle, match, and player 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like 'Starts in 20m', 'Today 18:30', 'Tomorrow 08:30').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Filtering open-play matches by skill tier (All / 3.0 / 3.5 / 4.0+) glides the active frosted capsule indicator over 200ms cubic-bezier(0.22, 1, 0.36, 1) and cross-fades cards without scroll jump.
- Tapping +1 Rally Point on the doubles scoreboard gives a crisp tactile 150ms scale bounce on the updated score digit and softly pulses the Rally Lime serve indicator beacon.
- Triggering Side-Out smoothly slides the glowing Rally Lime pickleball serve badge across to the receiving team card and rotates Server 1/2 in 240ms.
- Switching Outdoor vs. Indoor on the Courts tab morphs the SVG top-down court complex layout and weather/climate telemetry chip in 220ms.
- All transitions and pulsing live serve dots respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn crisp vector SVG graphics and Lucide icons with zero external image fetches. Includes a bespoke perforated-pickleball and paddle emblem for [BRAND], playful colorful geometric avatar badges for players, an interactive top-down SVG outdoor/indoor pickleball court complex with kitchen (NVZ) zones and selectable court numbers, a mini doubles service-box court diagram on the scoreboard showing active right/left serve position, clean vector silhouettes for the 4 demo paddles, and a deterministic SVG member check-in matrix pass.

## Tone
Playful, sunlit, energetic, crisp frosted daylight, minimalist yet warmly social and easy to read court-side.

---
— Prompt by VibeFather · https://vibefather.ai/t/pickleball-match-club-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
