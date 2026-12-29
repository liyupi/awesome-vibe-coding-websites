---
name: "Mechanical Film Camera Shot Log App"
rounded: "full"
colors:
  vulcanite_leatherette: "#151311"
  anodized_brass_plate: "#211D19"
  milled_bezel_hairline: "#3A332A"
  brushed_raw_brass: "#D4A853"
  safelight_vermilion: "#E04F2E"
  rangefinder_amber: "#F5B749"
  silver_halide_paper: "#F2ECE1"
  warm_tungsten_muted: "#A69B8D"
  darkroom_proof_cream: "#EDE5D5"
typography:
  display: { family: "Barlow Condensed", weights: [500, 600, 700] }
  body: { family: "DM Sans", weights: [400, 500, 600, 700] }
  mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Zero-bezel full-viewport app shell (100vw, zero horizontal overflow). Mobile (<768px): 16px horizontal padding, 64px fixed bottom tab bar with safe-area bottom inset, >=44px touch targets on every dial step and button. Tablet/Desktop (>=768px): 248px fixed left rail + fluid workbench up to 1320px with 24px grid gutters and 16px–20px internal deck padding."
radius: "Machined optical radii: 14px outer instrument housings, 10px recessed wheel wells and film stock cards, 6px film frame windows, and full pills only for compact status chips and the shutter release collar."
---

# Mechanical Film Camera Shot Log App — Design System

## Overview
Build [BRAND], a tactile zero-bezel mobile-first PWA analog photography shot logbook for [PHOTOGRAPHER] that tracks loaded 35mm and 120 film rolls across mechanical bodies such as [PRIMARY_BODY], logs frame-by-frame aperture, shutter speed, focal length, EV compensation, lighting tags, and [HOME_LAB] push-pull processing instructions, and exports printable high-DPI contact sheets as PNG offline.

- Audience: Analog 35mm and medium-format photographers, darkroom hobbyists, and indie creative toolmakers seeking a tactile hardware-inspired PWA they can customize and run offline.
- Tone: Tactile, precise, darkroom-calm, instrument-grade, and warmly analog without retro kitsch.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Vulcanite Leatherette** `#151311` — Primary full-viewport matte camera-body background with subtle micro-pebble grain texture
- **Anodized Brass Plate** `#211D19` — Elevated control decks, wheel housings, roll cards, and side navigation rail
- **Milled Bezel Hairline** `#3A332A` — 1px precision borders, dial scales, and mechanical housing dividers
- **Brushed Raw Brass** `#D4A853` — Primary tactile accent for active detent needles, frame counter bezel, selected tabs, and engraved highlights
- **Safelight Vermilion** `#E04F2E` — Secondary bold hero accent for the Log Exposure shutter button, push-processing alerts, keeper circles, and exposure center indicator
- **Rangefinder Amber** `#F5B749` — Luminous film edge codes, active EV stops, and meter guidance ticks
- **Silver Halide Paper** `#F2ECE1` — High-contrast primary text and engraved dial numerals (13.4:1 contrast on #151311)
- **Warm Tungsten Muted** `#A69B8D` — Secondary labels, focal scales, and captions (6.4:1 AA contrast on #151311)
- **Darkroom Proof Cream** `#EDE5D5` — Contact-sheet paper frame labels and downloadable high-DPI PNG margin paper tone

## Typography
- **display** — Barlow Condensed (OFL), weights 500/600/700. Self-host the font files.
- **body** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **mono** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Zero-bezel full-viewport app shell (100vw, zero horizontal overflow). Mobile (<768px): 16px horizontal padding, 64px fixed bottom tab bar with safe-area bottom inset, >=44px touch targets on every dial step and button. Tablet/Desktop (>=768px): 248px fixed left rail + fluid workbench up to 1320px with 24px grid gutters and 16px–20px internal deck padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector and canvas craft: CSS micro-pebble leatherette background pattern, SVG rangefinder frame-line overlay icon, synthetic film canister color-band cards, authentic 35mm sprocket-perforated and 120 edge-numbered contact strips, and procedural SVG/Canvas tonal composition sketches per logged frame reflecting the shot's lighting tag and film stock palette. Zero external stock images or device mockups.

## Shapes
- Border radius: Machined optical radii: 14px outer instrument housings, 10px recessed wheel wells and film stock cards, 6px film frame windows, and full pills only for compact status chips and the shutter release collar. (token: `full`)

## Components
- Zero-Bezel Adaptive App Shell (Left Rail + Mobile Bottom Bar) (Mobile (<768px): compact sticky 56px top bar + fixed 64px bottom tab bar with 4 equal icon+label buttons (>=44px tap targets) and brass active indicator bar. Tablet/Desktop (>=768px): 248px fixed left vulcanite rail with 1px milled right border (#3A332A) beside a fluid scrollable main workspace.)
- Loaded Roll Status Header & Mechanical Frame Counter (Full-width machined top plate card (#211D19, 1px #3A332A border, subtle top brass specular hairline). On desktop, arranged as a 3-zone instrument strip (Roll Identity | Meter & Push-Pull Badge | Odometer Counter); stacks cleanly into 2 tight rows on 390px mobile.)
- Tactile Rotary Exposure Control Deck (Desktop (>=1024px): left 7-column workbench deck with 2x2 wheel housing grid above lighting tags and shutter release bar. Mobile (<768px): single-column stack of full-width recessed horizontal wheel drums with generous 48px touch heights and thumb-reachable Safelight Vermilion release button.)
- Active Film Stock Palette Card & Recent Frame Strip (Desktop: right 5-column stacked sidebar panel inside the workbench. Mobile: full-width vertical cards with recessed 35mm sprocket edge detailing along the left margin of each frame row.)
- Multi-Roll Camera Body Shelf & Load New Roll Sheet (Responsive 1-column (mobile) to 2- or 3-column grid of tactile brass-badged film cartridge cards showing remaining frames progress bar, format sprocket strip graphic, push/pull lab stamp, and quick jump to Log Shot or Contact Sheet.)
- Darkroom Proof Sheet Controls & Offline PNG Exporter (Sticky horizontal light-table toolbar with roll selector, keeper filter toggle, proof theme switch, and primary export button; wraps gracefully into two compact rows on 390px mobile.)

## Do's and Don'ts
- Don't: NEVER draw a fake smartphone frame, bezel, notch, or floating phone mockup around the app on desktop or tablet — the entire browser viewport IS the responsive PWA.
- Don't: NEVER use any real camera manufacturer, model name, or recognizable hardware trademark (no Leica, Nikon, Canon, Hasselblad, Contax, Pentax, Olympus, Rollei, Fujica, or red-dot badges).
- Don't: NEVER use any real film stock name or trademarked canister color trade dress (no Kodak, Portra, Gold, Tri-X, Fujifilm, Superia, Ilford, HP5, Cinestill).
- Don't: NEVER display real calendar years or date stamps anywhere in the interface (no 2024, 2025, 2026); identify rolls strictly by sequential Roll IDs ('RL-014'), frame counters ('14/36'), and lighting/time-of-day tags.
- Don't: NEVER mention VibeFather anywhere inside the application UI, sample data, or exported PNG contact sheet (only the optional [CREDIT] footer link if configured).
- Don't: NEVER load external CDN fonts, scripts, stock photos, or external .mp3/.wav audio files; all fonts must be self-hosted via Fontsource and all mechanical sounds synthesized with Web Audio API.
- Don't: NEVER use bare directory hrefs like href='./'; use valid hash routes ('#/', '#/rolls', '#/contact-sheet', '#/stocks') or href='#' for interactive buttons/links.
- Don't: NEVER leave the initial screen empty — pre-populate 3 realistic rolls (including 14 frames on the active roll) and persist all additions, edits, keeper marks, and sound preferences to localStorage.
- Don't: NEVER ship source maps or backend/API dependencies; ensure vite.config.ts sets base: './' and build.sourcemap: false, and respect prefers-reduced-motion everywhere.

## Motion
- Rotary dial detents use crisp spring-snap horizontal scrolling and tactile active-scale feedback (140ms cubic-bezier(0.22, 1, 0.36, 1)) paired with optional Web Audio brass tick impulses.
- Pressing the Safelight Vermilion 'Log Exposure' shutter button depresses 2px with a brief 120ms aperture-iris ring flash, advances the mechanical odometer frame counter by 1, and inserts the new frame at the top of the roll strip.
- Slide-up mobile sheets and the 8x optical loupe modal enter with a 220ms ease-out translateY/opacity transition.
- All motion honors prefers-reduced-motion: reduce by disabling spring bounces, iris flashes, and drum roll animations while preserving crisp instant state updates.

## Imagery
100% code-drawn vector and canvas craft: CSS micro-pebble leatherette background pattern, SVG rangefinder frame-line overlay icon, synthetic film canister color-band cards, authentic 35mm sprocket-perforated and 120 edge-numbered contact strips, and procedural SVG/Canvas tonal composition sketches per logged frame reflecting the shot's lighting tag and film stock palette. Zero external stock images or device mockups.

## Tone
Tactile, precise, darkroom-calm, instrument-grade, and warmly analog without retro kitsch.

---
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-film-camera-shot-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
