---
name: "Restaurant Live Queue Waitlist Mini-App"
rounded: "none"
colors:
  linen_studio: "#F3ECE1"
  warm_cream: "#FBF7F0"
  crisp_napkin: "#FFFFFF"
  ceramic_hairline: "#E5D9C8"
  persimmon_ticket: "#EA580C"
  sunlit_tangerine: "#F97316"
  apricot_tint: "#FFEDD5"
  sage_ready: "#15803D"
  espresso_ink: "#1C1917"
  roasted_stone: "#78716C"
typography:
  display: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body: { family: "DM Sans", weights: [400, 500, 600, 700] }
  mono: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Airy warm-humanist mobile layout (16px horizontal padding, 14px card gaps, >=44px touch targets on every stepper, filter pill, and bottom tab); comfortable 32px desktop studio spacing between the framed mobile viewport and companion scenario rail."
radius: "36px minimalist warm ceramic desktop frame corners (0px edge-to-edge full-bleed on mobile <=640px), 24px for the hero persimmon queue stub and bottom sheets, 16px for queue tier and starter cards, 9999px for tonal expressive filter pills."
---

# Restaurant Live Queue Waitlist Mini-App — Design System

## Overview
An interactive mobile-first restaurant live queue ticketing, table waitlist countdown, starter pre-order, and dining room floor preference mini-app powered by [BRAND] for [RESTAURANT_NAME] ([CUISINE_LINE] in [NEIGHBORHOOD]). Runs edge-to-edge on mobile phones and inside a warm framed studio showcase stage with scenario controls on desktop.

- Audience: Walk-in diners checking wait times and grabbing digital queue tickets on their phones, plus hospitality teams and developers building lightweight restaurant mini-programs.
- Tone: Warm humanist hospitality, sunlit editorial clarity, energetic persimmon accents; crisp tabular numbers, friendly concise microcopy, zero filler.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Linen Studio** `#F3ECE1` — Warm sunlit desktop showcase backdrop
- **Warm Cream** `#FBF7F0` — Primary mobile mini-app canvas surface
- **Crisp Napkin** `#FFFFFF` — Elevated queue cards, starter tiles, and slide-up sheets
- **Ceramic Hairline** `#E5D9C8` — 1px dividers, perforated ticket creases, and desktop frame border
- **Persimmon Ticket** `#EA580C` — Signature perforated queue stub, primary CTAs, and active tab pill
- **Sunlit Tangerine** `#F97316` — Warm gradient accent on queue stub and pre-order badges
- **Apricot Tint** `#FFEDD5` — Tonal pill fills, active party-size chip, and warm callout surfaces
- **Sage Ready** `#15803D` — Table-ready alert banner, open service indicator, and chime active badge
- **Espresso Ink** `#1C1917` — Bold tabular queue numbers, display headings, and primary text
- **Roasted Stone** `#78716C` — Secondary metadata, wait estimates, and dietary labels

## Typography
- **display** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **body** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **mono** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Airy warm-humanist mobile layout (16px horizontal padding, 14px card gaps, >=44px touch targets on every stepper, filter pill, and bottom tab); comfortable 32px desktop studio spacing between the framed mobile viewport and companion scenario rail.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn minimalist vector SVG graphics: custom ceramic hearth emblem, perforated scalloped digital ticket stub geometry, bespoke geometric botanical/culinary starter badges for menu items, and an interactive warm-toned SVG dining room floor plan. Zero external photographs or network requests.

## Shapes
- Border radius: 36px minimalist warm ceramic desktop frame corners (0px edge-to-edge full-bleed on mobile <=640px), 24px for the hero persimmon queue stub and bottom sheets, 16px for queue tier and starter cards, 9999px for tonal expressive filter pills. (token: `none`)

## Components
- Responsive Dual-Stage Hospitality Shell (Mobile <=640px: flex column h-[100dvh] w-full overflow-x-hidden bg-[#FBF7F0] with sticky 62px header, scrollable content viewport, and fixed 68px bottom tab bar. Desktop >640px: centered flex showcase min-h-screen items-center justify-center gap-10 px-8 py-6.)
- Live Table Queue Board & Ticket Issuer (Queue Tab — Default) (Vertical warm card flow inside the mobile shell: compact active ticket ribbon, 3 stacked live table-tier queue cards with color-coded wait pills, and the rounded-2xl Join Waitlist form card with full-width persimmon CTA.)
- Perforated Digital Queue Ticket & Countdown (My Ticket Tab) (Hero perforated persimmon ticket card (~320px tall) at top with side punch-out notches, chime switch row, 2-column Extend/Cancel action buttons (>=48px tall), linked starter summary strip, and spring slide-up Extend/Cancel sheets anchored inside the mobile viewport.)
- Pre-Order Starters & Drinks While Waiting (Starters Tab) (Sticky category pill strip, scrollable single-column menu cards with 52px square SVG culinary medallions and right-aligned +/- steppers, docked bottom pre-order review bar, and slide-up Kitchen Queue Drawer.)
- Interactive Dining Room Floor & Service Guide (Floor Tab) (230px tall interactive SVG floor plan card at top, selected zone inspector card with 'Request Zone' button, compact hospitality info tiles, and subtle footer credit.)

## Do's and Don'ts
- Don't: No real restaurant chains, dining review platforms, reservation apps, or messaging super-app names anywhere in code, copy, or comments.
- Don't: No trademarked commercial smartphone hardware silhouettes, dynamic-island cutouts, physical side buttons, or fake OS status bar clones on desktop — keep the desktop viewport frame a clean minimalist warm ceramic studio enclosure.
- Don't: No outer frame, bezel, or padding on mobile viewports (<=640px): mobile must render edge-to-edge native full-bleed with zero horizontal overflow at 390x844.
- Don't: No calendar dates or years anywhere in visible UI copy (use timeless service labels such as 'Dinner Service · 17:30–22:00' and relative waits such as '~12 min').
- Don't: No backend, no external API calls, no external food photography URLs, and no CDN fonts.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty initial states: pre-populate live Small/Medium/Large wait counts, an active M-042 digital ticket with 3 parties ahead, and 2 queued starters on first load.
- Don't: Never hide visible sections with clip-path or opacity:0 waiting on IntersectionObserver; all content renders immediately visible and respects prefers-reduced-motion.
- Don't: No mention of VibeFather or any competitor product inside the site copy except the optional [CREDIT] footer link.

## Motion
- Tactile paper ticket tear-in entrance (360ms spring translateY + subtle micro-tilt settle) whenever a guest issues a fresh digital queue number.
- Smooth tabular counter pulse and progress dot illumination as parties-ahead decreases toward Table Ready.
- Warm celebratory state transition from Persimmon Ticket (#EA580C) to Sage Ready (#15803D) with soft breathing halo when the guest's table is called.
- 260ms spring-eased slide-up bottom sheets for Extend Hold, Cancel Queue confirmation, and Pre-Order Kitchen Queue summary.
- All motion settles cleanly into instant crisp states under prefers-reduced-motion: reduce.

## Imagery
100% original code-drawn minimalist vector SVG graphics: custom ceramic hearth emblem, perforated scalloped digital ticket stub geometry, bespoke geometric botanical/culinary starter badges for menu items, and an interactive warm-toned SVG dining room floor plan. Zero external photographs or network requests.

## Tone
Warm humanist hospitality, sunlit editorial clarity, energetic persimmon accents; crisp tabular numbers, friendly concise microcopy, zero filler.

---
— Prompt by VibeFather · https://vibefather.ai/t/restaurant-live-queue-waitlist-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
