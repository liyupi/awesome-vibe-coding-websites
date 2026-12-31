---
name: "Surf Wave Forecast & Lesson App"
rounded: "full"
colors:
  deep_pelagic_navy: "#0B1C2C"
  abyssal_slate: "#13293D"
  sea_mist_alabaster: "#F5F2EB"
  dune_linen: "#EBE5D8"
  pure_salt_white: "#FFFFFF"
  atlantic_ink: "#0E1B26"
  driftwood_slate: "#526473"
  pacific_teal: "#0D9488"
  tidefoam_cyan: "#5EEAD4"
  coral_buoy: "#E85D3F"
  kelp_gold: "#D99B26"
  coastal_hairline: "#D7CFC0"
typography:
  editorial_serif_headings_break_titles_and_coach_board_feature_names: { family: "Newsreader", weights: [400, 500, 600, 700] }
  clean_ui_controls_descriptions_booking_slots_and_cart_items: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_wave_heights_swell_periods_tide_levels_compass_degrees_board_liter_volumes_and_prices: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Measured editorial grid on an 8px rhythm: 16px outer padding on mobile with clean 1px horizontal rules and >= 44px touch targets; 28px–36px generous breathing room on desktop inside a max-w-[1400px] adaptive rail + split-canvas layout."
radius: "Minimal architectural corners: 18px on the dark cinematic telemetry deck and feature cards, 12px on booking/quiver cards and inputs, 9999px on pill selectors and unit switches, framed by crisp 1px hairlines rather than heavy drop shadows."
---

# Surf Wave Forecast & Lesson App — Design System

## Overview
A coastal surf forecast, swell telemetry, surfboard volume calculator, private coaching booking, and board quiver rental mini-app for [BRAND] on the [COAST_REGION] anchored by [HOME_BREAK], built with true mobile bottom-tab and tablet/desktop left-rail responsiveness and localStorage persistence.

- Audience: Coastal surfers checking dawn-patrol swell and tide windows, traveling surfers booking board rentals or private coaching, and independent surf club founders launching a modern web app.
- Tone: Editorial, salt-aired, cinematic, and precise — like a maritime tide almanac paired with a modern oceanographer's instrument deck.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Pelagic Navy** `#0B1C2C` — Hero telemetry instrument deck canvas, desktop left navigation rail, and cinematic chart backdrop
- **Abyssal Slate** `#13293D` — Elevated dark telemetry sub-cards, compass dial ring interior, and dark hover surfaces
- **Sea-Mist Alabaster** `#F5F2EB` — Primary editorial page canvas across calculator, coaching, and quiver workspaces
- **Dune Linen** `#EBE5D8` — Subtle warm sand secondary cards, filter trays, and specification strips
- **Pure Salt White** `#FFFFFF` — Active light booking cards, quiver cards, and slide-over Session Bag surface
- **Atlantic Ink** `#0E1B26` — Primary editorial headlines and body typography on light surfaces (>= 14:1 contrast)
- **Driftwood Slate** `#526473` — Secondary editorial descriptions, chart footnotes, and board spec captions (>= 5.8:1 on #F5F2EB)
- **Pacific Teal** `#0D9488` — Primary swell envelope gradient fill, clean offshore badges, and active tab highlights
- **Tidefoam Cyan** `#5EEAD4` — Luminous sinusoidal tide curve stroke, compass offshore arc, and dark-deck readouts (>= 9:1 on #0B1C2C)
- **Coral Buoy** `#E85D3F` — High-visibility maritime signal accent for active scrubber crosshair, primary booking CTAs, and bag badge
- **Kelp Gold** `#D99B26` — Dawn-patrol and glass-off golden-hour window bands plus water-temp accents
- **Coastal Hairline** `#D7CFC0` — Precision 1px editorial rule lines on light surfaces (paired with #1E354A gridlines inside dark telemetry deck)

## Typography
- **Editorial serif headings, break titles, and coach/board feature names** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **Clean UI controls, descriptions, booking slots, and cart items** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular wave heights, swell periods, tide levels, compass degrees, board liter volumes, and prices** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Measured editorial grid on an 8px rhythm: 16px outer padding on mobile with clean 1px horizontal rules and >= 44px touch targets; 28px–36px generous breathing room on desktop inside a max-w-[1400px] adaptive rail + split-canvas layout.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn procedural SVG ocean telemetry and coastal geometry — zero external photos or stock images. Features a cinematic dual-axis hourly swell-and-tide SVG wave chart, a 360-degree offshore/onshore wind compass dial with coastline orientation arc, scaled procedural surfboard plan-shape silhouettes with wood stringers and fin configurations, and minimalist geometric coach wave-crest badges.

## Shapes
- Border radius: Minimal architectural corners: 18px on the dark cinematic telemetry deck and feature cards, 12px on booking/quiver cards and inputs, 9999px on pill selectors and unit switches, framed by crisp 1px hairlines rather than heavy drop shadows. (token: `full`)

## Components
- True Responsive Coastal App Shell (Mobile Bottom Tabs + Desktop Deep-Navy Left Rail) (Full-viewport CSS Grid workspace blending the dark Deep Pelagic Navy left rail with the calm Sea-Mist Alabaster (#F5F2EB) content canvas on desktop, and sticky light/dark-accent top bar + bottom tab bar on mobile. Slide-over Session Bag drawer opens from the single Bag entry point.)
- Break Switcher, Relative Day Selector & Live Ocean Summary Strip (Clean single-row editorial header with Newsreader H1 spot title and inline condition quality badge ('4.6 / 5 · Clean Offshore') on the left, paired with break/day segmented pills on the right (wrapping cleanly without overflow on mobile).)
- Dual-Axis Hourly Tide & Swell-Height Procedural SVG Wave Curve (Dark Pelagic Navy instrument panel with crisp 1px #1E354A dashed gridlines, clear legible axis ticks, and quick-jump time pills integrated cleanly inside the panel footer.)
- Procedural Offshore/Onshore Wind & Swell Compass Dial (Balanced Abyssal Slate (#13293D) instrument card matching the wave chart's exact height on desktop, centering the SVG compass cleanly with zero label overlap.)
- Editorial Six-Window Forecast Strip & Persistent Session Bag Drawer (Editorial 1px-bordered horizontal window cards beneath the telemetry deck; crisp Pure Salt White (#FFFFFF) slide-over Session Bag drawer backed by a translucent Pelagic Navy scrim.)
- Interactive Surfer Profile & Wave Energy Controls (Clean Dune Linen (#EBE5D8) and Pure Salt White (#FFFFFF) hairline-bordered control cards in the left 52% column on desktop, full width on mobile.)

## Do's and Don'ts
- Don't: NEVER draw a fake smartphone frame, phone bezel, notch, or narrow centered device mockup on desktop — the browser viewport itself IS the responsive application with mobile bottom tabs (< 768px) and tablet/desktop Deep Pelagic Navy left rail + multi-column layout (>= 768px).
- Don't: NEVER render duplicate Cart/Bag buttons on mobile or cover interactive card buttons with floating pills — provide ONE clean Session Bag button in the mobile top bar and ONE pinned Bag summary button in the desktop left rail.
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or calendar dates (such as 'Dec 30' or 'May 12') anywhere in forecasts, booking slots, check-in passes, or footers; use only relative windows like 'Today', 'Tomorrow', 'Day 3', and '06:30 Dawn Patrol'.
- Don't: NEVER use real-world surf brands, surfboard shapers, wetsuit companies, forecasting platforms, or real beach addresses/coordinates.
- Don't: NEVER load Google Fonts from fonts.googleapis.com or any external CDN scripts, stylesheets, audio files, or third-party stock photography (no Unsplash, Pexels, or Pixabay).
- Don't: NEVER ship backend code, live weather API calls, or production source maps (build.sourcemap must be false, base must be './').
- Don't: NEVER hide content behind zero-opacity or clip-path scroll triggers — all views must render visibly on load and support prefers-reduced-motion.
- Don't: NEVER mention VibeFather anywhere inside the app UI other than the optional [CREDIT] footer slot.
- Don't: NEVER leave the forecast chart, calculator, quiver, bookings, or session bag empty on first load — seed realistic fictional data in src/content.ts and persist user interactions in localStorage via src/storage.ts.

## Motion
- Smooth horizontal scrubber glide along the dual-axis tide and swell SVG curves with real-time interpolated readouts as the user clicks or drags across hours.
- Spring-damped rotation on the 360-degree SVG wind compass needle and swell direction wedge whenever the scrubbed hour or surf break changes.
- Fluid SVG morph interpolation on the procedural surfboard plan-shape outline (nose width, tail contour, fin layout) as volume calculator sliders move.
- Subtle editorial fade-translate view transitions across the 4 hash routes, honoring prefers-reduced-motion cleanly.

## Imagery
100% code-drawn procedural SVG ocean telemetry and coastal geometry — zero external photos or stock images. Features a cinematic dual-axis hourly swell-and-tide SVG wave chart, a 360-degree offshore/onshore wind compass dial with coastline orientation arc, scaled procedural surfboard plan-shape silhouettes with wood stringers and fin configurations, and minimalist geometric coach wave-crest badges.

## Tone
Editorial, salt-aired, cinematic, and precise — like a maritime tide almanac paired with a modern oceanographer's instrument deck.

---
— Prompt by VibeFather · https://vibefather.ai/t/surf-wave-forecast-lesson-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
