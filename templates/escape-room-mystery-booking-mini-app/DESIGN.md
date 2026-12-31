---
name: "Escape Room Mystery Booking Mini-App"
rounded: "none"
colors:
  obsidian_vault: "#09090D"
  velvet_slate: "#13141C"
  smoked_pewter: "#1C1E2A"
  antique_brass: "#D4A857"
  crimson_wax: "#B83B48"
  ivory_dossier: "#F3ECE0"
  misted_silver: "#9E9990"
  hairline_bronze: "#2D2926"
typography:
  theatrical_display_chamber_titles: { family: "Cinzel", weights: [500, 600, 700] }
  dossier_body_interface_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_stopwatch_times_pass_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport responsive dark theater shell with zero fake device borders: 16px horizontal padding on mobile (<768px) with 86px bottom clearance above the fixed 68px bottom tab bar; 256px–280px sticky left navigation rail on tablet/desktop (>=768px) beside a spacious fluid workspace (28px–44px padding, max-w-[1280px] inner rhythm). Every touch button, seat node, and tab item strictly >= 44px height."
radius: "Sharp architectural brass geometry: 2px–4px on engraved ticket corners and radar frames, 12px–16px on chamber cards and bottom-sheet drawers, 9999px pills on genre filters, relative day selectors, and seat status indicators."
---

# Escape Room Mystery Booking Mini-App — Design System

## Overview
Build an atmospheric dark cinematic luxury booking and squad-matchmaking mobile-first web app for [BRAND], a theatrical real-life mystery escape room venue in [DISTRICT], [CITY] directed by game master [DIRECTOR]. Customers inspect five curated immersive story rooms with an interactive procedural 4-axis telemetry radar (Logic, Tension, Immersion, Physicality), reserve relative session slots or join open-squad seats in real time, customize and download a digital mystery invite pass with a procedural SVG QR code, browse and log escape time leaderboard records, and manage bookings via localStorage—rendered natively across mobile, tablet, and desktop with zero fake phone frames.

- Audience: Mystery enthusiasts, date-night duos, solo puzzle solvers seeking open squads, and small groups booking immersive escape theater sessions in [CITY].
- Tone: Nocturnal, suspenseful, gilded-dossier luxury—resembling a private Victorian-meets-Art-Deco mystery society playbook with crisp tabular telemetry and responsive theatrical mechanics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Vault** `#09090D` — Primary full-bleed nocturnal canvas with subtle radial spotlight vignette.
- **Velvet Slate** `#13141C` — Elevated surface for left navigation rail, chamber dossier cards, bottom sheets, and reservation panels.
- **Smoked Pewter** `#1C1E2A` — Interactive slot cells, radar telemetry enclosure, seat badges, and digital pass metallic face.
- **Antique Brass** `#D4A857` — Primary theatrical luxury accent for active navigation indicators, 4-axis radar data polygon, keyline emblems, and primary booking buttons.
- **Crimson Wax** `#B83B48` — Secondary suspense hero accent for live tension meters, final-seat urgency tags, comparison radar ghost line, and wax seal pass stamps.
- **Ivory Dossier** `#F3ECE0` — High-contrast theatrical serif headings and primary readable copy (>15:1 contrast on Obsidian Vault).
- **Misted Silver** `#9E9990` — Secondary dossier captions, runtime metadata, and squad role subtitles (WCAG AA compliant on #13141C).
- **Hairline Bronze** `#2D2926` — 1px architectural keylines, card frames, and ticket perforation dividers.

## Typography
- **Theatrical Display & Chamber Titles** — Cinzel (OFL), weights 500/600/700. Self-host the font files.
- **Dossier Body & Interface Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry, Stopwatch Times & Pass Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport responsive dark theater shell with zero fake device borders: 16px horizontal padding on mobile (<768px) with 86px bottom clearance above the fixed 68px bottom tab bar; 256px–280px sticky left navigation rail on tablet/desktop (>=768px) beside a spacious fluid workspace (28px–44px padding, max-w-[1280px] inner rhythm). Every touch button, seat node, and tab item strictly >= 44px height.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke procedural code-drawn artwork—zero stock photos or external URLs. Each of the 5 mystery story chambers features a distinct custom fine-line architectural & horological SVG poster illustration rendered in Antique Brass (#D4A857), Crimson Wax (#B83B48), and deep obsidian gradients (clockwork escapement & keyhole vault, velvet opera box & cipher dial, riveted brass bathysphere porthole, celestial astrolabe dome, and Art-Deco midnight funicular gauge). Paired with the interactive 4-axis SVG telemetry radar and deterministic 21x21 SVG QR mystery pass card.

## Shapes
- Border radius: Sharp architectural brass geometry: 2px–4px on engraved ticket corners and radar frames, 12px–16px on chamber cards and bottom-sheet drawers, 9999px pills on genre filters, relative day selectors, and seat status indicators. (token: `none`)

## Components
- Adaptive Nocturnal Shell & Theater Masthead (Full-viewport responsive flex/grid shell (min-h-screen w-full bg-[#09090D]). Sticky left rail (w-64 lg:w-72 border-r border-[#2D2926] bg-[#13141C]) visible md:flex; fixed bottom bar (h-[68px] border-t border-[#2D2926] bg-[#13141C]/95 backdrop-blur-md) visible md:hidden. NEVER place the app inside a fake phone frame.)
- Spotlight Chamber Hero & Interactive 4-Axis Radar Stage (Asymmetric 12-column desktop split inside the workspace; clean vertical stack on mobile keeping both the architectural chamber visual and the interactive 4-axis radar crisp and immediately legible above/near the fold with zero cramped labels.)
- Curated Immersive Story Chambers Grid (Scroll-safe filter pill row above a 1-col mobile / 2-col tablet / 3-col desktop dossier grid with 20px gaps, Velvet Slate cards (#13141C), and Hairline Bronze borders.)
- Real-Time Session Slot Matrix & Booking Sheet (Clean Velvet Slate scheduling deck with segmented relative-day pills and 2x2 / 4-column interactive time-slot cards (>=44px height) displaying crisp JetBrains Mono showtimes.)
- Open-Squad Matchmaking Filters & Host Trigger (Responsive split header (title + live stats on left, 'Open a Squad Lobby' button on right) above horizontal wrap-safe filter pills.)
- Live Open-Squad Seat Joiner Board (1-col mobile / 2-col desktop Velvet Slate cards with clear seat visualization chips (>=44px tap targets), monospace showtime badges, and clear per-seat pricing.)

## Do's and Don'ts
- Don't: NEVER draw a fake phone frame, smartphone bezel, notch, status bar, or narrow mobile wrapper around the app on desktop—the full browser viewport is the responsive mini-app.
- Don't: NEVER hardcode any calendar years (2024, 2025, 2026, 2027) or specific calendar dates ('May 14', 'Oct 31') anywhere in showtimes, passes, leaderboard records, or footers; always use relative phrasing ('Tonight', 'Tomorrow', 'This Weekend', 'Earlier tonight', 'This week').
- Don't: NEVER reference real escape room chains, real films/books/games, competing template libraries, or VibeFather inside app copy (except the optional [CREDIT] footer link).
- Don't: NEVER load external stock images, remote URLs, CDN fonts, CDN scripts, or external audio files; keep 100% of graphics procedural SVG/Canvas, fonts self-hosted via @fontsource, and optional sound effects synthesized purely via Web Audio API.
- Don't: NEVER start Web Audio before a user click/gesture, and always provide a clearly visible mute/unmute toggle.
- Don't: NEVER include backend servers, payment APIs, or network form submissions; persist all bookings, open-squad joins, hosted lobbies, and logged escape records locally in localStorage via src/storage.ts.
- Don't: NEVER leave any route (#/, #/squads, #/pass, #/records) empty on first load; pre-populate rich realistic fictional chambers, open squads, one active QR mystery pass, and ten leaderboard runs.
- Don't: NEVER ship source maps in dist/ or break relative asset paths; keep vite.config.ts set to base: './' and build.sourcemap: false.
- Don't: NEVER hide elements behind opacity: 0 or clip-path scroll reveals; keep all content immediately visible and honor prefers-reduced-motion.
- Don't: NEVER cause horizontal overflow at 390x844 mobile or 1440x900 desktop, and ensure all bottom tab buttons, seat nodes, and slot pills meet >=44px touch targets.

## Motion
- Smooth tab view transitions (220ms cubic-bezier(0.22, 1, 0.36, 1) subtle fade and 8px vertical settle) with all primary content immediately visible by default and zero hidden clip-path sections.
- 4-axis SVG radar polygon vertices morph cleanly over 340ms cubic-bezier(0.22, 1, 0.36, 1) whenever switching chambers or toggling a comparison room.
- Tactile brass press detents (160ms scale 0.97 -> 1.00) on session slot pills, open-squad seat rings, and Reserve CTA buttons, optionally accompanied by soft Web Audio tumbler clicks when sound is enabled.
- Chamber booking drawer and open-squad lobby sheet glide cleanly from the bottom on mobile or fade-scale as centered modals on desktop, with Escape and backdrop dismissal.
- Respect prefers-reduced-motion: collapse all polygon morphs, pulses, and transitions into crisp instant states.

## Imagery
100% bespoke procedural code-drawn artwork—zero stock photos or external URLs. Each of the 5 mystery story chambers features a distinct custom fine-line architectural & horological SVG poster illustration rendered in Antique Brass (#D4A857), Crimson Wax (#B83B48), and deep obsidian gradients (clockwork escapement & keyhole vault, velvet opera box & cipher dial, riveted brass bathysphere porthole, celestial astrolabe dome, and Art-Deco midnight funicular gauge). Paired with the interactive 4-axis SVG telemetry radar and deterministic 21x21 SVG QR mystery pass card.

## Tone
Nocturnal, suspenseful, gilded-dossier luxury—resembling a private Victorian-meets-Art-Deco mystery society playbook with crisp tabular telemetry and responsive theatrical mechanics.

---
— Prompt by VibeFather · https://vibefather.ai/t/escape-room-mystery-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
