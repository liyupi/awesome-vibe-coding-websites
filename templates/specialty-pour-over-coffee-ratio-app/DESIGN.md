---
name: "Specialty Pour Over Coffee Ratio App"
rounded: "full"
colors:
  warm_glazed_stoneware: "#F5EFE6"
  kiln_porcelain: "#FFFBF5"
  roasted_walnut: "#3B2316"
  kiln_terracotta: "#C84B24"
  botanical_sage: "#2E6F52"
  caramel_crema: "#B97A28"
  muted_espresso_ink: "#6E5849"
  filter_paper_seam: "#DFD3C3"
typography:
  warm_editorial_serif_app_wordmark_active_brew_title_recipe_headings: { family: "Fraunces", weights: [500, 600, 700] }
  navigation_labels_extraction_compass_prescriptions_tasting_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_countdown_clock_02_45_water_weights_256_g_ratios_1_16_temps_93_c_grind_clicks: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True viewport-native PWA spacing: 16px mobile gutters with 76px bottom tab bar clearance and zero horizontal overflow at 390x844; adapts cleanly to a 232px Roasted Walnut left navigation rail (76px compact icon rail at 768–1023px) and a spacious max-w-[1280px] two-column brew stage at 1440x900 desktop."
radius: "Tactile stoneware curvature: 18px primary workspace cards, 12px inner metric tiles, 999px pill dripper chips and primary action controls, with 1px #DFD3C3 hairline borders."
---

# Specialty Pour Over Coffee Ratio App — Design System

## Overview
A tactile, zero-bezel mobile-first specialty pour-over coffee PWA ([BRAND], default dose [DEFAULT_DOSE] g at 1:[DEFAULT_RATIO], featured coffee '[FEATURED_ORIGIN]' from [ROAST_STUDIO]). Pairs warm glazed ceramic and roasted-walnut materiality with an interactive dose-to-water ratio dial, live bloom and pulse-pour timer with Web Audio ceramic chimes, generic dripper profiles, a 2D extraction taste compass, and a localStorage tasting logbook.

- Audience: Home specialty coffee brewers, café quality trainers, micro-roaster customers, and fans of tactile mobile-first utility apps.
- Tone: Warm Nordic ceramics & roasted walnut craftsmanship — unbleached stoneware surfaces, rich walnut espresso accents, terracotta bloom motion, botanical sage sweet-spot guidance, and crisp tabular telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Glazed Stoneware** `#F5EFE6` — Primary warm ceramic daylight app canvas
- **Kiln Porcelain** `#FFFBF5` — Elevated brew deck cards, dial platter, recipe tiles, and journal cards
- **Roasted Walnut** `#3B2316` — Desktop left navigation rail, primary Fraunces display headings, and high-contrast ink
- **Kiln Terracotta** `#C84B24` — Active circular bloom/pour progress arc, Start Brew CTA, active mobile tab highlight, and compass pin
- **Botanical Sage** `#2E6F52` — Extraction Taste Compass sweet-spot target ring, balanced cup badges, and grind-calibration pills
- **Caramel Crema** `#B97A28` — Bloom phase highlight, roast level chips, and brew temperature badges
- **Muted Espresso Ink** `#6E5849` — Secondary labels, micron estimates, tasting aroma subtitles, and inactive nav icons (WCAG AA contrast)
- **Filter Paper Seam** `#DFD3C3` — Crisp 1px structural borders and hairline step dividers

## Typography
- **Warm editorial serif app wordmark, active brew title & recipe headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Navigation labels, extraction compass prescriptions & tasting notes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live countdown clock (02:45), water weights (256 g), ratios (1:16), temps (93 °C) & grind clicks** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True viewport-native PWA spacing: 16px mobile gutters with 76px bottom tab bar clearance and zero horizontal overflow at 390x844; adapts cleanly to a 232px Roasted Walnut left navigation rail (76px compact icon rail at 768–1023px) and a spacious max-w-[1280px] two-column brew stage at 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn tactile vector craft: 4 architectural SVG dripper cross-sections (60-Degree Ribbed Cone, Flat-Bed Wave, Hourglass Carafe, Valve Immersion), interactive radial ratio/brew dial SVG, real-time cumulative water-weight curve SVG, interactive 2D Extraction Taste Compass grid, and a custom ceramic-dripper [BRAND] emblem.

## Shapes
- Border radius: Tactile stoneware curvature: 18px primary workspace cards, 12px inner metric tiles, 999px pill dripper chips and primary action controls, with 1px #DFD3C3 hairline borders. (token: `full`)

## Components
- Zero-Bezel Responsive App Shell: Walnut Left Rail & Mobile Bottom Tabs (CSS Grid/Flex full-viewport shell (`min-h-dvh`) switching smoothly at `md:` (768px) from bottom-tab mobile layout to fixed walnut left rail + scrollable stoneware workspace.)
- Brew Tab: Interactive Dose-to-Water Ratio Dial & Live Multi-Pour Timer (Two-column split workbench (`lg:grid-cols-12`, 5/7 split) on desktop; zero-overflow vertical card sequence on 390px mobile with oversized thumb-friendly Start Brew CTA.)
- Drippers Tab: Custom Geometry Profiles & Editable Pour Recipe Builder (Responsive 2-column card grid on desktop (`md:grid-cols-2`), single-column stacked cards on mobile; bottom sheet / side drawer editor.)
- Compass Tab: Interactive 2D Extraction Taste Compass & Dial-In Engine (Two-column split (`lg:grid-cols-12`) on desktop; compact square SVG compass above the prescription card on mobile.)
- Journal Tab: Pre-Populated Single-Origin Tasting Logbook & Clean Footer (Filter strip + 2-column tasting card grid on desktop, single-column swipe-clean card feed on mobile.)

## Do's and Don'ts
- Don't: Always set base: './' and build: { sourcemap: false } in vite.config.ts so dist/index.html loads relative ./assets/... bundles with zero source maps.
- Don't: NEVER draw a fake phone bezel, device mockup frame, simulated notch, or faux OS status bar around the app — the browser viewport itself IS the responsive PWA.
- Don't: Never use real commercial coffee equipment, dripper, grinder, scale, or roaster brand names or trademarks — always use generic geometry names: 60-Degree Ribbed Cone, Flat-Bed Wave, Hourglass Carafe, Valve Immersion.
- Don't: Never use external .mp3 or .wav audio files — synthesize all soft ceramic chimes and detent ticks purely with the Web Audio API after the first user gesture, with a visible Mute/Unmute toggle always accessible.
- Don't: Never load external CDN fonts, scripts, or images — bundle all fonts via @fontsource packages and draw all illustrations and gauges in inline SVG.
- Don't: Never output bare href="./" links — use <button> elements or href="#" with preventDefault for navigation tabs, sheets, and actions.
- Don't: Never display calendar years or calendar dates on roast dates or brew logs — use relative stamps like 'This Morning', '2 days ago', 'Rested 9 days', or 'Lot 12'.
- Don't: Never mention VibeFather inside the demo UI (except the optional [CREDIT] footer slot), and never open on an empty state — always pre-populate realistic fictional recipes and tasting logs.

## Motion
- Smooth SVG radial stroke-dashoffset timer ring and animated live cumulative water-weight curve gliding through Bloom, Pulse 1, Pulse 2, and Final Drawdown
- Tactile spring press detent (scale 0.97 on active press, 160ms cubic-bezier(0.22, 1, 0.36, 1)) on steppers, dripper chips, and Start Brew button
- Subtle terracotta pulse halo around the active pour step while timer is running, cleanly disabled when prefers-reduced-motion is enabled

## Imagery
100% code-drawn tactile vector craft: 4 architectural SVG dripper cross-sections (60-Degree Ribbed Cone, Flat-Bed Wave, Hourglass Carafe, Valve Immersion), interactive radial ratio/brew dial SVG, real-time cumulative water-weight curve SVG, interactive 2D Extraction Taste Compass grid, and a custom ceramic-dripper [BRAND] emblem.

## Tone
Warm Nordic ceramics & roasted walnut craftsmanship — unbleached stoneware surfaces, rich walnut espresso accents, terracotta bloom motion, botanical sage sweet-spot guidance, and crisp tabular telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/specialty-pour-over-coffee-ratio-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
