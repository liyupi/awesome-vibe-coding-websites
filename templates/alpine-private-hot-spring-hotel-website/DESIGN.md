---
name: "Alpine Private Hot Spring Hotel Website"
rounded: "full"
colors:
  alabaster_limestone: "#F4F1EA"
  warm_dolomite: "#E8E2D6"
  deep_quartzite: "#1C2224"
  glacial_mineral_teal: "#2A5C60"
  alpine_cedar_terracotta: "#A65D3B"
  brushed_bronze: "#947A58"
  travertine_rule: "#D6CEC0"
typography:
  architectural_display_serif: { family: "Fraunces", weights: [400, 500, 600] }
  body_and_booking_ui: { family: "DM Sans", weights: [400, 500, 600, 700] }
  elevation_temperature_and_tariff_telemetry: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Calm architectural proportion with max-w-[1340px] container, 24px mobile / 56px desktop outer gutters, and 96px–128px vertical chapters anchored by 1px Travertine Rule (#D6CEC0) dividers."
radius: "Crisp stone-cut geometry: 2px corners on full-bleed architectural photography and comparison matrices, 8px softly honed corners on estimator panels and ritual cards, and 9999px pills for season toggles and buttons."
---

# Alpine Private Hot Spring Hotel Website — Design System

## Overview
An architectural alpine private thermal-spring sanctuary and boutique hotel flagship in an Alabaster Sculptural aesthetic. It features bespoke sunlit stone-and-steam photography, an interactive suite comparison matrix, a live seasonal stay estimator with wellness add-ons, a curated six-chapter thermal wellness itinerary, and a local reservation inquiry folio.

- Audience: Discerning wellness travelers, architecture enthusiasts, couples seeking private hot-spring suites, and retreat planners.
- Tone: Contemplative, architectural, crisp, and restorative—evoking warm travertine stone, rising steam, and quiet mountain air.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Limestone** `#F4F1EA` — Primary sunlit architectural canvas
- **Warm Dolomite** `#E8E2D6` — Recessed suite comparison cells, estimator card, and ritual panels
- **Deep Quartzite** `#1C2224` — Primary editorial headlines, body ink, and footer ground
- **Glacial Mineral Teal** `#2A5C60` — Signature thermal-water accent in hero coordinate bar, active suite tags, and primary action buttons
- **Alpine Cedar Terracotta** `#A65D3B` — Secondary warm timber accent in hero temperature stamp, sauna badges, and selected ritual timeline nodes
- **Brushed Bronze** `#947A58` — Subtle architectural metadata, elevation labels, and delicate icons
- **Travertine Rule** `#D6CEC0` — 1px architectural grid lines and table dividers

## Typography
- **Architectural display serif** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **Body and booking UI** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Elevation, temperature, and tariff telemetry** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Calm architectural proportion with max-w-[1340px] container, 24px mobile / 56px desktop outer gutters, and 96px–128px vertical chapters anchored by 1px Travertine Rule (#D6CEC0) dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three unified sunlit alpine architectural photographs downloaded locally to public/images/: hero.webp (16:9 outdoor-indoor alabaster thermal infinity pool with steam and snowy alpine peaks), springs.webp (4:3 sunlit limestone private spring chamber with bronze spout), and suite.webp (4:3 minimalist lime-plaster and cedar suite overlooking misty pine slopes).

## Shapes
- Border radius: Crisp stone-cut geometry: 2px corners on full-bleed architectural photography and comparison matrices, 8px softly honed corners on estimator panels and ritual cards, and 9999px pills for season toggles and buttons. (token: `full`)

## Components
- Architectural Top Bar (Sticky 76px header in Alabaster Limestone (#F4F1EA/92) with backdrop-blur and 1px Travertine Rule (#D6CEC0) bottom border.)
- Sunlit Thermal Sanctuary Hero (Editorial vertical-split showcase: refined 12-column headline header above a full-container cinematic 16:9 hero.webp frame with an integrated 3-column Warm Dolomite architectural specification strip underneath so photography dominates the first screen cleanly.)
- Interactive Private Suite Comparison (Upper 12-column feature pairing suite.webp (6 cols) with selectable suite cards (6 cols), followed by a crisp horizontal-scroll-safe comparison grid framed in 1px Travertine Rules.)
- Live Seasonal Stay Estimator (12-column split (7 cols structured interactive controls / 5 cols sticky tabular IBM Plex Mono stay folio card).)
- The Mineral Spring Architecture & Composition (12-column asymmetric gallery spread (6 cols springs.webp at 4:3 with architectural figure label / 6 cols mineral composition grid and bathing guidance).)
- Curated Full-Day Thermal Wellness Itinerary (Horizontal 6-node timeline bar (scrollable cleanly on mobile) above a 2-column Warm Dolomite chapter detail sheet with IBM Plex Mono time markers and Alpine Cedar Terracotta active accents.)

## Do's and Don'ts
- Don't: Do not connect any live booking engine, external API, or server endpoint; handle all stay calculations and inquiry folios locally in React state and localStorage.
- Don't: Do not load fonts or imagery from external CDNs or stock photo sites (Unsplash, Pexels, Pixabay); download the 3 bespoke .webp files locally into public/images/ and log them in ASSETS.md.
- Don't: Do not output source maps or absolute asset paths; always use relative paths (./images/hero.webp) and Vite base: './'.
- Don't: Do not display calendar dates or years anywhere on the page; use seasonal labels (Alpine Winter, Spring Thaw, High Meadow, Golden Larch) instead.
- Don't: Do not reference real Swiss, Austrian, Italian, or Japanese hot-spring resorts, real architects, or trademarked stone patterns.
- Don't: Do not hide sections permanently with clip-path or opacity: 0 waiting on scroll triggers; keep all sections visible by default.
- Don't: Do not mention VibeFather in site copy except the optional [CREDIT] footer link.

## Motion
- Unhurried 420ms cubic-bezier(0.22, 1, 0.36, 1) fade-and-settle reveals on scroll without ever hiding sections by default.
- Smooth numeric transition when seasonal stay nights, suite tier, or wellness add-ons recalculate the live tariff breakdown.
- Gentle active indicator glide along the 6-chapter wellness itinerary timeline and suite comparison column highlight.
- Complete prefers-reduced-motion support rendering instant crisp states.

## Imagery
Three unified sunlit alpine architectural photographs downloaded locally to public/images/: hero.webp (16:9 outdoor-indoor alabaster thermal infinity pool with steam and snowy alpine peaks), springs.webp (4:3 sunlit limestone private spring chamber with bronze spout), and suite.webp (4:3 minimalist lime-plaster and cedar suite overlooking misty pine slopes).

## Tone
Contemplative, architectural, crisp, and restorative—evoking warm travertine stone, rising steam, and quiet mountain air.

---
— Prompt by VibeFather · https://vibefather.ai/t/alpine-private-hot-spring-hotel-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
