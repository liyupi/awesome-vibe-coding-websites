---
name: "Boutique Cinema Snack & Seat Mini-App"
rounded: "full"
colors:
  obsidian_hall: "#08090D"
  velvet_slate: "#11131A"
  auditorium_charcoal: "#1A1D27"
  projection_amber: "#F5A623"
  sightline_cyan: "#38E8C6"
  velvet_crimson: "#FF4D6D"
  silver_screen_ivory: "#F3F1EA"
  projection_muted: "#8E95A8"
typography:
  editorial_display_and_film_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_body_and_concession_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  seat_coordinates_showtimes_telemetry_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact mobile rhythm inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px horizontal padding, 12px card gutters, >=44px touch targets on all bottom tab items and steppers, 6px auditorium seat grid gaps."
radius: "28px outer desktop showcase frame, 18px editorial film and ticket cards, 12px snack items and CTA buttons, 8px seat icons with curved backrest silhouette, 999px status and format pills."
---

# Boutique Cinema Snack & Seat Mini-App — Design System

## Overview
A mobile-first boutique cinema showtime picker, curved auditorium seat map, in-seat craft concession ordering flow, and interactive tearable digital ticket stub for [BRAND] in [DISTRICT]. Renders as an edge-to-edge native mobile shell at 640px and below, and inside a sleek unbranded architectural mobile showcase frame with synced live telemetry on desktop.

- Audience: Independent cinema operators, film festival programmers, product designers prototyping high-craft mobile booking flows, and cultural screening venues.
- Tone: Nocturnal editorial cinema meets crisp tactical instrumentation — intimate, unhurried, precise, and tactile.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Hall** `#08090D` — Primary dark canvas and desktop studio backdrop
- **Velvet Slate** `#11131A` — Mobile app shell surface and primary elevated cards
- **Auditorium Charcoal** `#1A1D27` — Recessed seat wells, filter pills, bottom sheet trays
- **Projection Amber** `#F5A623` — Primary brand accent, selected seats, active CTA buttons, stub highlight
- **Sightline Cyan** `#38E8C6` — Tactical seat telemetry, acoustic sweet-spot zone bracket, verified status
- **Velvet Crimson** `#FF4D6D` — VIP loveseat accent, combo savings badge, occupied indicator
- **Silver Screen Ivory** `#F3F1EA` — Primary typography and high-contrast labels
- **Projection Muted** `#8E95A8` — Secondary metadata, row coordinates, runtime specs

## Typography
- **Editorial display and film titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Interface body and concession copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Seat coordinates, showtimes, telemetry, prices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact mobile rhythm inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px horizontal padding, 12px card gutters, >=44px touch targets on all bottom tab items and steppers, 6px auditorium seat grid gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn SVG and Canvas visuals with zero external image requests: four distinct geometric Bauhaus-noir SVG film posters, an illuminated curved auditorium projection screen diagram with acoustic cone gradients, six custom minimal vector craft-snack illustrations (kettle corn bucket, ribbed citrus soda bottle, warm cardamom pretzel, espresso chocolate bark, smoked olives, blood-orange spritz), and a deterministic SVG barcode plus geometric QR pass matrix.

## Shapes
- Border radius: 28px outer desktop showcase frame, 18px editorial film and ticket cards, 12px snack items and CTA buttons, 8px seat icons with curved backrest silhouette, 999px status and format pills. (token: `full`)

## Components
- Responsive Shell & Desktop Showcase Frame (Mobile: fixed flex-col h-[100dvh] w-full overflow-x-hidden bg-[#11131A]. Desktop (>=1024px): 3-column architectural showcase grid (1fr minmax(390px,402px) 1fr) centered within min-h-screen px-10 py-6 with balanced breathing room and zero clipped content at 1440x900.)
- Top Screening Strip & Film Switcher Drawer (Sticky 56px mobile app top bar with 1px bottom hairline border; expandable bottom-sheet or dedicated Showtimes view using horizontal film cards with 72x104px geometric SVG posters.)
- Curved Auditorium Screen & Interactive Seat Map (Centered SVG screen header above a responsive CSS grid with subtle row curvature transform, compact 4-item seat legend row, live telemetry strip, and pinned action bar above the bottom tab dock.)
- In-Seat Craft Snack & Combo Bar (Single-column mobile card stack inside the scrollable shell with 56x56px custom SVG snack thumbnails, monospace prices, and sticky checkout bar.)
- Perforated Tearable Digital Ticket Stub & Wallet (Centered high-contrast ticket card (#161923 surface with #F5A623 border highlight) featuring realistic notched cutouts, monospace ticket number (e.g. LM-0148-D5), and interactive drag track at the perforation seam.)
- Mobile Bottom Tab Dock (Fixed 64px bottom bar inside the mobile shell with translucent dark glass backdrop (rgba(17,19,26,0.92)) and top hairline border.)

## Do's and Don'ts
- Don't: No real cinema chains, commercial audio or projection trademarks, smartphone manufacturer names, social super-app names, or payment network brands anywhere in code, copy, or labels; use only invented format and member-credit labels.
- Don't: No calendar dates or years anywhere on the frontend UI — use relative slots like Tonight, Tomorrow, Fri, Sat, Sun and 24h showtimes like 20:15.
- Don't: No recognizable commercial smartphone hardware silhouettes on desktop (no camera notches, no dynamic islands, no hardware side buttons, no OS carrier/battery bars); keep the desktop frame a clean unbranded architectural viewport container, and make <=640px pure edge-to-edge full-bleed with 0px horizontal overflow.
- Don't: No external network requests, CDN fonts, external images, external audio files, or backend API calls; keep everything self-hosted and bundled inside dist/.
- Don't: No source maps in the production build (build.sourcemap: false) and no absolute root links (use Vite base: './').
- Don't: No empty initial states: pre-select a screening and 2 Prime seats on load so the curved seat map, sightline telemetry, and booking dock are immediately active.
- Don't: No unmuted auto-playing audio: unlock Web Audio API only after a user gesture and always provide an immediately visible mute toggle.
- Don't: No mention of VibeFather or competitors anywhere in the app copy except the optional discreet [CREDIT] link.

## Motion
- 180ms cubic-bezier(0.22, 1, 0.36, 1) tactile scale detent (0.94 -> 1.06 -> 1) when selecting or deselecting auditorium seats
- 280ms spring slide transition when switching between Seats, Showtimes, Snacks, and Ticket Pass tabs
- Subtle ambient radial shimmer pulsing softly along the curved SVG cinema screen arc (paused under prefers-reduced-motion)
- Interactive drag-or-tap perforated ticket stub separation with smooth vertical offset (18px drop + 2deg tilt) and emerald confirmation glow
- Smooth bottom-sheet slide-up (240ms ease-out) for film switcher and quick checkout confirmation

## Imagery
100% bespoke code-drawn SVG and Canvas visuals with zero external image requests: four distinct geometric Bauhaus-noir SVG film posters, an illuminated curved auditorium projection screen diagram with acoustic cone gradients, six custom minimal vector craft-snack illustrations (kettle corn bucket, ribbed citrus soda bottle, warm cardamom pretzel, espresso chocolate bark, smoked olives, blood-orange spritz), and a deterministic SVG barcode plus geometric QR pass matrix.

## Tone
Nocturnal editorial cinema meets crisp tactical instrumentation — intimate, unhurried, precise, and tactile.

---
— Prompt by VibeFather · https://vibefather.ai/t/boutique-cinema-snack-seat-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
