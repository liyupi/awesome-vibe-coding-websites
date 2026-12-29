---
name: "Mobile Intermittent Water Hydration App"
rounded: "full"
colors:
  daylight_mist: "#ECF5F7"
  frosted_glass: "#FFFFFF"
  glacier_rim: "#CBE3EC"
  abyssal_teal_ink: "#08242E"
  lagoon_turquoise: "#06B6D4"
  cerulean_crest: "#0EA5E9"
  roast_amber: "#F97316"
  seafoam_caption: "#4E6E7A"
typography:
  tonal_expressive_display_headlines_and_tank_readout: { family: "Outfit", weights: [500, 600, 700] }
  soft_airy_ui_body_and_preference_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  milliliter_metrics_caffeine_mg_cadence_clock: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Airy frosted mobile layout inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px outer padding, 14px glass card separation, >=44px touch targets on quick-pour buttons and bottom tab dock."
radius: "30px outer desktop showcase frame, 26px liquid wave vessel tank, 20px frosted glass cards, 14px quick-pour vessel buttons, 999px beverage chips and tab pills."
---

# Mobile Intermittent Water Hydration App — Design System

## Overview
A mobile-first intermittent water hydration tracker featuring a real-time sloshing SVG/Canvas liquid wave tank, beverage-aware quick-pour logging (+150ml / +250ml / +500ml across Water, Tea, Coffee, and Electrolyte), a live caffeine offset gauge, Web Audio droplet splashes, and a 7-day circular streak for [BRAND]. Renders as an edge-to-edge native mobile shell at 640px and below, and inside an unbranded frosted architectural mobile showcase frame on desktop.

- Audience: Health-conscious daily users, wellness app founders, mobile UI designers, and indie hackers building tactile habit-tracking web apps.
- Tone: Frosted daylight optical clarity — refreshing, buoyant, tactile, and calm with crisp marine accents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist** `#ECF5F7` — Luminous sunlit studio canvas and ambient app base
- **Frosted Glass** `#FFFFFF` — Translucent glass cards (rgba(255,255,255,0.78)) and primary crisp highlights
- **Glacier Rim** `#CBE3EC` — Specular glass borders, inactive track rings, subtle dividers
- **Abyssal Teal Ink** `#08242E` — High-contrast primary typography and milliliter counters
- **Lagoon Turquoise** `#06B6D4` — Front animated liquid wave fill, active pour buttons, goal rings
- **Cerulean Crest** `#0EA5E9` — Secondary wave harmonic layer, active tab highlights, streak halos
- **Roast Amber** `#F97316` — Caffeine offset dial arc, espresso tag, hydration debit alert
- **Seafoam Caption** `#4E6E7A` — Secondary captions, cadence times, beverage coefficient labels

## Typography
- **Tonal expressive display headlines and tank readout** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **Soft airy UI body and preference controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Milliliter metrics, caffeine mg, cadence clock** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Airy frosted mobile layout inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px outer padding, 14px glass card separation, >=44px touch targets on quick-pour buttons and bottom tab dock.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke procedural Canvas and inline SVG visuals with zero external requests: a real-time multi-layer animated turquoise liquid wave tank with specular glass reflections and rising micro-bubbles, custom minimal vector vessel icons (espresso cup, tumbler glass, water carafe, tea leaf cup, electrolyte bolt), a semi-circular SVG caffeine offset dial, and seven circular mini-wave streak orbs.

## Shapes
- Border radius: 30px outer desktop showcase frame, 26px liquid wave vessel tank, 20px frosted glass cards, 14px quick-pour vessel buttons, 999px beverage chips and tab pills. (token: `full`)

## Components
- Responsive Shell & Desktop Frosted Showcase (Mobile: fixed flex-col h-[100dvh] w-full overflow-x-hidden bg-gradient-to-b from-[#ECF5F7] to-[#E1F1F5]. Desktop (>=1024px): 3-column luminous studio showcase grid (1fr minmax(390px,402px) 1fr) centered inside min-h-screen px-10 py-6 with zero clipped elements at 1440x900.)
- Top Frosted Header (Sticky 54px frosted header (backdrop-blur-md bg-white/70) with 1px Glacier Rim (#CBE3EC) bottom hairline.)
- Live Sloshing Liquid Wave Tank & Quick-Pour Dock (Vertical mobile flow inside the scrollable shell: hero glass wave tank, horizontal beverage chip bar, 3-column quick-pour vessel grid, and compact frosted caffeine offset gauge card.)
- Intermittent Sip Cadence & Intake Timeline (Frosted cadence stepper card on top followed by a clean vertical glass intake log list with monospace ml deltas.)
- 7-Day Hydration Streak & Beverage Mix (7-column responsive mini-wave orb grid inside a translucent white card, stacked horizontal composition bar, and 2-up monospace metric tiles.)
- Daily Target & Hydration Calibration (Stacked frosted settings cards with clear tactile switches and monospace ml preview readouts.)

## Do's and Don'ts
- Don't: No real bottled water brands, coffee chains, smartwatch names, fitness platforms, or smartphone manufacturer names anywhere in code, copy, or labels.
- Don't: No calendar dates or years anywhere on the frontend UI — use weekday labels (Mon–Sun), relative labels (Today), and 24h clock times (08:15, 10:40).
- Don't: No recognizable commercial smartphone hardware silhouettes on desktop (no camera notches, no dynamic islands, no hardware side buttons, no OS carrier/battery bars); keep desktop presentation a clean unbranded frosted architectural viewport frame, and make <=640px pure edge-to-edge full-bleed with 0px horizontal overflow.
- Don't: No external network requests, CDN fonts, external images, external audio files, or backend API calls; keep everything self-hosted inside dist/.
- Don't: No source maps in production build (build.sourcemap: false) and use relative Vite paths (base: './').
- Don't: No empty initial states: open directly on the active Wave tank pre-filled to 66% (1,650 ml) with realistic pre-populated drinks and an active caffeine offset reading.
- Don't: No unmuted auto-playing audio: unlock Web Audio API only after a user gesture and keep a clear mute toggle visible in the top header.
- Don't: No mention of VibeFather or any competitors anywhere in the app copy except the optional discreet [CREDIT] link.

## Motion
- Continuous 60fps requestAnimationFrame dual-harmonic sine wave liquid simulation inside the rounded vessel with gentle ambient slosh (freezes smoothly at clean curved wave under prefers-reduced-motion)
- Impulsive slosh amplitude spike + burst of 8–12 rising translucent micro-bubbles whenever a +150ml, +250ml, or +500ml pour button is tapped
- Spring-damped level rise (520ms cubic-bezier(0.22, 1, 0.36, 1)) accompanied by smooth animated milliliter counter increment and Web Audio droplet plink
- 240ms smooth frosted card transitions between Wave, Cadence, Streak, and Target tabs

## Imagery
100% bespoke procedural Canvas and inline SVG visuals with zero external requests: a real-time multi-layer animated turquoise liquid wave tank with specular glass reflections and rising micro-bubbles, custom minimal vector vessel icons (espresso cup, tumbler glass, water carafe, tea leaf cup, electrolyte bolt), a semi-circular SVG caffeine offset dial, and seven circular mini-wave streak orbs.

## Tone
Frosted daylight optical clarity — refreshing, buoyant, tactile, and calm with crisp marine accents.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-intermittent-water-hydration-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
