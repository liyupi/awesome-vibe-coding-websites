---
name: "Self-Service Laundry Dryer Mini App"
rounded: "none"
colors:
  daylight_frost_stage: "#EEF6FA"
  soapy_white_canvas: "#F8FBFD"
  pure_frosted_glass: "#FFFFFF"
  mist_aqua_hairline: "#D2E6F0"
  deep_slate_navy: "#112233"
  cool_harbor_muted: "#567085"
  sky_aqua_primary: "#0EA5E9"
  translucent_aqua_glaze: "#DFF3FD"
  fresh_mint_free: "#10B981"
  mint_bubble_tint: "#DCFCE7"
  warm_dryer_apricot: "#F59E0B"
  apricot_glow_tint: "#FEF3C7"
typography:
  clean_geometric_display_headings_and_station_banner: { family: "Outfit", weights: [500, 600, 700] }
  calm_workspace_ui_controls_cycle_labels_and_alerts: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_countdown_timer_machine_bay_ids_temperatures_and_wallet_figures: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Dual responsive mobile/mini-program layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px horizontal padding, zero outer frame, zero horizontal overflow, 84px bottom safe clearance above fixed frosted tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural frosted-glass showcase frame with a 340px companion Scenario Control Rail separated by a 40px gap."
radius: "32px outer neutral showcase frame on desktop (0px edge-to-edge on mobile <=640px), 22px frosted machine bay cards and timer container, 16px program option tiles, 9999px status pills, toggles, and circular drum portholes."
---

# Self-Service Laundry Dryer Mini App — Design System

## Overview
An interactive mobile-first smart laundromat washer and dryer booking and cycle-monitoring mini-program for [BRAND] ([STATION_NAME]). Delivers an edge-to-edge native mobile shell on <=640px viewports and a sleek neutral framed interactive mobile showcase with scenario controls on desktop (1440x900). Features an 8-bay live animated SVG spinning-drum map (Free / Running with live remaining minutes / Done), wash temperature and detergent cycle configurator, ticking SVG countdown timer ring with phase tracker, finish-alert toggles, and prepaid wallet state persisted in localStorage.

- Audience: Smart laundromat operators, apartment and campus wash hubs, appliance-IoT teams, and indie builders launching local utility mini-programs.
- Tone: Fresh, airy, calm-workspace clarity with playful tactile motion — spotless frosted glass, sunlit water hues, and unmistakable live machine feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Frost Stage** `#EEF6FA` — Desktop studio canvas backdrop with soft sunlit aqua atmospheric glow
- **Soapy White Canvas** `#F8FBFD` — Primary mobile app viewport surface with airy clean daylight brightness
- **Pure Frosted Glass** `#FFFFFF` — Translucent frosted bay cards, cycle configurator sheets, and timer card
- **Mist Aqua Hairline** `#D2E6F0` — 1px frosted glass card borders, inner dividers, and neutral showcase frame edge
- **Deep Slate Navy** `#112233` — High-contrast WCAG AAA headlines, machine codes, and countdown numerals
- **Cool Harbor Muted** `#567085` — Secondary machine capacities, program descriptions, and temperature subtitles
- **Sky Aqua Primary** `#0EA5E9` — Primary hero accent: spinning washer water wave, active tab pill, and Start Cycle CTA
- **Translucent Aqua Glaze** `#DFF3FD` — Frosted sky-aqua status pills, running washer card tint, and selected program fill
- **Fresh Mint Free** `#10B981` — Available Free machine badge, eco-cold wash indicator, and finish-alert active dot
- **Mint Bubble Tint** `#DCFCE7` — Soft mint container for free machine chips and eco water-savings pill
- **Warm Dryer Apricot** `#F59E0B` — Secondary hero accent: active tumble-dryer heat swirl, Done-collect badge, and sanitize accent
- **Apricot Glow Tint** `#FEF3C7` — Warm translucent highlight for dryer cards and ready-to-collect alerts

## Typography
- **Clean geometric display headings and station banner** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **Calm workspace UI controls, cycle labels, and alerts** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live countdown timer, machine bay IDs, temperatures, and wallet figures** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Dual responsive mobile/mini-program layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px horizontal padding, zero outer frame, zero horizontal overflow, 84px bottom safe clearance above fixed frosted tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural frosted-glass showcase frame with a 340px companion Scenario Control Rail separated by a 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn animated SVG artwork in DrumArt.tsx: bubble-swirl brand mark, 8 live animated front-loading washer and dryer drum portholes with rotating baffles, sloshing soap-foam water waves, warm dryer airflow ribbons, and a precision circular SVG countdown timer ring. Zero external images or stock photography.

## Shapes
- Border radius: 32px outer neutral showcase frame on desktop (0px edge-to-edge on mobile <=640px), 22px frosted machine bay cards and timer container, 16px program option tiles, 9999px status pills, toggles, and circular drum portholes. (token: `none`)

## Components
- Dual-Mode Frosted Mobile Shell & Desktop Scenario Stage (Mobile <=640px: full-bleed column (`100vw`, `overflow-x-hidden`). Desktop >=641px: centered horizontal studio flex (`min-h-screen items-center justify-center gap-10 px-8 py-6`) cleanly fitting inside 1440x900.)
- Bay Map View — Live Animated Spinning-Drum Machine Grid (Default Screen) (2-column uniform frosted bay card grid (`grid-cols-2 gap-3`, `16px` outer padding) designed cleanly for `390px` mobile with zero overflow.)
- Wash Temperature & Detergent Cycle Configurator Sheet (Scrollable frosted white bottom sheet (`max-h-[88%]`) with fixed header and fixed pricing/start footer.)
- My Cycle View — Live Countdown Timer Ring & Finish-Alert Control (Centered circular timer ring hero card above horizontal 5-phase stepper, compact demo-control pill row, and stacked finish-alert toggle card.)
- Dryers View — Heat-Pump Dryer Queue & 10-Min Bay Hold (Full-width stacked dryer bay cards with left animated apricot drum porthole and right quick-start/hold controls.)
- Wallet View — Prepaid Wash Credit, Eco Stats & Receipts (Frosted balance card with top-up pill row above a 2-column eco stat strip and compact receipt list.)

## Do's and Don'ts
- Don't: NEVER draw a recognizable commercial smartphone hardware silhouette (no iPhone notch, no Dynamic Island, no hardware side buttons, no trademarked OS home-bar clone) — on desktop use a sleek neutral architectural frosted-glass showcase frame paired with interactive scenario controls; on mobile <=640px render 100% edge-to-edge native shell with zero outer frame.
- Don't: NEVER display calendar years or specific calendar month/day dates anywhere on the frontend UI, active timers, or wash receipts; use only live countdown minutes/seconds and load sequence numbers (Load #14, Load #13).
- Don't: Zero external network requests: no stock images, no CDN fonts, no external audio files, and no backend API calls.
- Don't: Never mention real laundromat chains, commercial washer/dryer appliance brands, detergent brands, or competitor names anywhere.
- Don't: Never start with an empty bay map or empty My Cycle screen; pre-populate all 8 realistic bays (Free, Running, Done), an active ticking wash cycle on W-03, and a loaded wallet balance immediately.
- Don't: Never hide elements behind opacity: 0 scroll triggers; ensure zero horizontal overflow at 390x844 and clean balanced framing at 1440x900.
- Don't: Build minified static output into dist/ with base: './', sourcemap: false, and zero console errors.

## Motion
- Continuous smooth SVG drum rotation (3.2s linear baffle spin for active washers, 4.4s gentle warm swirl for active dryers) paired with rising translucent soap-bubble float; slows/pauses cleanly under prefers-reduced-motion.
- Smooth SVG circular stroke-dashoffset sweep (400ms ease-out) on the countdown timer ring synced to real-time ticking seconds.
- Crisp spring slide-up (240ms cubic-bezier(0.22, 1, 0.36, 1)) for the wash/dry cycle configurator sheet and instant toast confirmations.

## Imagery
100% bespoke code-drawn animated SVG artwork in DrumArt.tsx: bubble-swirl brand mark, 8 live animated front-loading washer and dryer drum portholes with rotating baffles, sloshing soap-foam water waves, warm dryer airflow ribbons, and a precision circular SVG countdown timer ring. Zero external images or stock photography.

## Tone
Fresh, airy, calm-workspace clarity with playful tactile motion — spotless frosted glass, sunlit water hues, and unmistakable live machine feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/self-service-laundry-dryer-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
