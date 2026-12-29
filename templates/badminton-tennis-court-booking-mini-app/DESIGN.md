---
name: "Badminton Tennis Court Booking Mini-App"
rounded: "none"
colors:
  carbon_pitch: "#07090B"
  monolith_surface: "#101419"
  court_well: "#171D24"
  electric_volt: "#C8FF00"
  telemetry_cyan: "#22D3EE"
  signal_coral: "#F43F5E"
  chalk_white: "#F4F7FA"
  slate_metric: "#94A3B8"
  stark_gridline: "#232B35"
typography:
  display_arena_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_interactive_controls: { family: "Inter", weights: [400, 500, 600] }
  court_codes_split_math_gate_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp tight mobile rhythm on <=640px with 16px screen gutters, 12px stacked card spacing, >=44px tap targets, and a 68px fixed stark bottom navigation bar. On desktop (>640px), centered two-column dark monolith showcase (max-w-1160px, 48px column gap) pairing the 396px x 812px framed mobile viewport beside a 420px scenario control deck."
radius: "Sharp architectural minimalism: 14px for primary cards and bottom sheets, 10px for court matrix cells and sport buttons, 9999px for live arena pills, and 36px for the unbranded desktop viewport frame."
---

# Badminton Tennis Court Booking Mini-App — Design System

## Overview
A mobile-first badminton, padel, and tennis court booking, split-cost calculator, and open doubles match-finder mini-program for [BRAND] in [ARENA_DISTRICT]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a stark dark architectural framed mobile viewport alongside an interactive quick-scenario showcase deck.

- Audience: Badminton, padel, and tennis players, doubles leagues, and racquet club operators seeking fast hourly court-grid booking, instant per-player cost splitting, open-match discovery, and automated QR turnstile check-in.
- Tone: Electric, crisp, athletic, data-forward, and razor-sharp—like a high-frequency dark sports telemetry terminal designed for rapid one-handed mobile court reservations.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Pitch** `#07090B` — Primary mobile app canvas and stark dark desktop arena backdrop
- **Monolith Surface** `#101419` — Stark grid cards, lobby panels, bottom sheets, and desktop control deck
- **Court Well** `#171D24` — Recessed availability grid cells, sport segmented bar, and split calculator tray
- **Electric Volt** `#C8FF00` — Signature primary accent for open/selected court cells, join toggles, and primary CTAs
- **Telemetry Cyan** `#22D3EE` — Secondary accent for vector court lines, skill badges, and arena climate telemetry
- **Signal Coral** `#F43F5E` — Peak-hour tags, full-lobby alerts, and booked slot lock accents
- **Chalk White** `#F4F7FA` — High-contrast headings, court numbers, and primary readable labels
- **Slate Metric** `#94A3B8` — Secondary player metadata, skill tags, and hourly unit labels
- **Stark Gridline** `#232B35` — Crisp 1px monolith borders, court-by-hour dividers, and frame seams

## Typography
- **Display & Arena Headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body & Interactive Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Court Codes, Split Math & Gate IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp tight mobile rhythm on <=640px with 16px screen gutters, 12px stacked card spacing, >=44px tap targets, and a 68px fixed stark bottom navigation bar. On desktop (>640px), centered two-column dark monolith showcase (max-w-1160px, 48px column gap) pairing the 396px x 812px framed mobile viewport beside a 420px scenario control deck.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics with zero external requests: top-down technical SVG court diagrams for Badminton, Padel, and Tennis with glowing volt and cyan court markings, geometric shuttle-prism brand emblem SVG, minimal HTML5 Canvas rally trajectory visualizer, deterministic high-contrast SVG QR turnstile code, and Lucide vector iconography.

## Shapes
- Border radius: Sharp architectural minimalism: 14px for primary cards and bottom sheets, 10px for court matrix cells and sport buttons, 9999px for live arena pills, and 36px for the unbranded desktop viewport frame. (token: `none`)

## Components
- Dual-Mode Stark App Shell & Desktop Scenario Showcase (CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell with scrollable main container and fixed bottom tab bar. Desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) keeping the entire framed viewport and scenario panel cleanly inside 1440x900.)
- Stark Arena Top Bar & Sport Mode Switcher (56px compact sticky header (`bg-[#07090B]/92 backdrop-blur-md`) with 1px #232B35 bottom hairline and a full-width 3-column stark segmented sport bar immediately below.)
- Courts Tab — SVG Court Blueprint & Court-by-Hour Availability Matrix (Full-width stark-bordered cards inside 16px horizontal padding; compact 6-column CSS grid (`court label + 5 hour columns`) fitting cleanly inside 390px with zero horizontal overflow (`min-h-[44px]` cells).)
- Courts Tab — Split-Court Cost Calculator & Checkout Drawer (Stark monolith card with 1px #232B35 inner dividers, tabular-nums mono readouts, docked floating summary strip, and modal bottom sheet strictly bounded inside the mobile shell.)
- Lobbies Tab — Open Doubles Finder & One-Tap Join Toggles (Full-width canvas hero strip, wrap-safe filter chip row, stacked stark-grid lobby cards with right-aligned mono per-player split and >=44px join toggle buttons.)
- Gate QR Tab — Turnstile Entry Pass & Floodlight Sync (16:9 stark carbon pass card with geometric court grid watermark, centered optical QR frame with 20px quiet zone, and full-width volt primary trigger below.)

## Do's and Don'ts
- Don't: No backend, API calls, external network requests, stock photos, remote image URLs, or CDN font links; every graphic and font must be 100% local and code-drawn.
- Don't: No calendar dates, month names, or years anywhere in the UI, availability tabs, match history, QR pass, or footer.
- Don't: No real racquet equipment brands, real tournaments, real club franchises, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Don't: Never render a desktop phone frame or side showcase panel on mobile viewports (<=640px); at 390x844 the interface must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on initial load; pre-populate the court-by-hour grid with an active selection, split-court pricing, 4 open doubles lobbies, turnstile QR pass, and match history immediately.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content renders immediately and respects prefers-reduced-motion.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- 160ms cubic-bezier(0.22, 1, 0.36, 1) crisp sliding indicator across the Badminton / Padel / Tennis sport bar and bottom tabs
- 220ms damped slide-up bottom sheet with carbon backdrop dim for Court Checkout, Split Pass, and Host Open Lobby drawers
- Instant SVG court-line stroke morph and highlight sweep when switching between Badminton, Padel, and Tennis court blueprints
- Subtle 60fps HTML5 Canvas geometric shuttle/ball rally arc pulse inside the Open Lobbies arena banner, halting cleanly under prefers-reduced-motion

## Imagery
100% crisp code-drawn graphics with zero external requests: top-down technical SVG court diagrams for Badminton, Padel, and Tennis with glowing volt and cyan court markings, geometric shuttle-prism brand emblem SVG, minimal HTML5 Canvas rally trajectory visualizer, deterministic high-contrast SVG QR turnstile code, and Lucide vector iconography.

## Tone
Electric, crisp, athletic, data-forward, and razor-sharp—like a high-frequency dark sports telemetry terminal designed for rapid one-handed mobile court reservations.

---
— Prompt by VibeFather · https://vibefather.ai/t/badminton-tennis-court-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
