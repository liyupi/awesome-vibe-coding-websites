---
name: "Indie Film Festival Seat Booking Site"
rounded: "none"
colors:
  screening_room_obsidian: "#0B0B0D"
  celluloid_slate: "#16161A"
  newsprint_chalk: "#F3F1EC"
  festival_vermilion: "#E03A2F"
  projector_amber: "#D99B43"
  ash_silver: "#8E8D94"
  reel_hairline: "#2A2A32"
typography:
  avant_garde_display_masthead: { family: "Syne", weights: [600, 700, 800] }
  editorial_notes_and_controls: { family: "Inter", weights: [400, 500, 600] }
  showtimes_print_gauges_and_seat_codes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Razor-edged European film journal layout with max-w-[1360px] container, 24px mobile / 48px desktop horizontal padding, 88px–120px chapter rhythm, and disciplined 1px Reel Hairline (#2A2A32) borders."
radius: "Stark editorial cinema geometry: 0px sharp corners on photographic stills, timetable cells, and film lookbook blocks; 4px tactical micro-corners on individual theater seat buttons and perforated ticket stubs."
---

# Indie Film Festival Seat Booking Site — Design System

## Overview
An avant-garde international independent film festival website designed in a dark Runway Lookbook aesthetic. Combines moody 35mm cinema photography, a filterable 4-venue screening timetable, a real interactive orchestra-and-balcony theater seat-map selector, and an instant collectible perforated ticket pass preview.

- Audience: Cinephiles, festival passholders, independent filmmakers, film critics, and cultural audiences booking screenings.
- Tone: Cinematic, intellectual, sharp, and atmospheric—like a European 35mm repertory catalog printed on dark ink stock.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Screening Room Obsidian** `#0B0B0D` — Primary deep cinema black ground across sections
- **Celluloid Slate** `#16161A` — Elevated screening rows, seat-map enclosure, and film program cards
- **Newsprint Chalk** `#F3F1EC` — High-contrast primary typography, ticket pass paper face, and crisp borders
- **Festival Vermilion** `#E03A2F` — Signature cinema-velvet red accent in hero edition stripe, active venue tab, and selected seats
- **Projector Amber** `#D99B43` — Warm tungsten-beam gold accent in hero celluloid badge, 35mm print tags, and Balcony Premiere seats
- **Ash Silver** `#8E8D94` — Director credits, runtimes, seat coordinates, and subtle metadata
- **Reel Hairline** `#2A2A32` — Crisp 1px structural rules framing the timetable and lookbook grid

## Typography
- **Avant-garde display masthead** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Editorial notes and controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Showtimes, print gauges, and seat codes** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Razor-edged European film journal layout with max-w-[1360px] container, 24px mobile / 48px desktop horizontal padding, 88px–120px chapter rhythm, and disciplined 1px Reel Hairline (#2A2A32) borders.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three unified moody 35mm cinema photographs downloaded locally into public/images/: hero.webp (16:9 dark modernist auditorium illuminated by a warm tungsten projector beam over vermilion velvet seats), projector.webp (4:3 close-up 35mm brushed-steel cinema projector reels and glass lens in amber glow), and auditorium.webp (4:3 minimalist modernist festival foyer at twilight with dark concrete colonnades and crimson velvet curtain).

## Shapes
- Border radius: Stark editorial cinema geometry: 0px sharp corners on photographic stills, timetable cells, and film lookbook blocks; 4px tactical micro-corners on individual theater seat buttons and perforated ticket stubs. (token: `none`)

## Components
- Runway Festival Masthead (Sticky 72px full-width bar in Screening Room Obsidian (#0B0B0D/94) with backdrop-blur and 1px Reel Hairline (#2A2A32) bottom border.)
- 35mm Cinema Editorial Hero (Bold 12-column editorial composition: asymmetric masthead block above or beside a commanding 16:9 hero.webp frame framed by 1px Reel Hairlines so photography and stark graphic typography share first-screen authority.)
- Curated Official Selection Lookbook (Top 12-column feature (6 cols projector.webp at 4:3 with 35mm projection manifesto / 6 cols strand summary) over a razor-bordered 2×2 film selection grid.)
- Filterable 4-Venue Screening Timetable (Full-width Celluloid Slate (#16161A) interactive filter bar above sharp 1px-ruled ledger rows (clean stacked cards on 390px mobile).)
- Real Interactive Theater Seat-Map Selector & Collectible Ticket Pass (12-column interactive theater workbench (7 cols Celluloid Slate auditorium grid with horizontal scroll safeguard on narrow screens / 5 cols sticky high-contrast Newsprint Chalk collectible ticket pass).)
- Four Architectural Venues Guide & Obsidian Footer (12-column venue spread (6 cols auditorium.webp at 4:3 / 6 cols 2×2 venue technical specs) above FAQ and sharp 1px-ruled obsidian footer.)

## Do's and Don'ts
- Don't: Do not integrate any backend, real payment gateway, or external ticketing iframe; handle all seat selection, occupied-seat updates, and collectible pass locking in React state and localStorage.
- Don't: Do not load Google Fonts or hotlink stock photography from Unsplash, Pexels, or Pixabay; download the 3 bespoke .webp photographs locally into public/images/ and document them in ASSETS.md.
- Don't: Do not emit source maps or absolute root paths (/images/...); always use relative paths (./images/hero.webp) and Vite base: './'.
- Don't: Do not print calendar dates or years anywhere on festival editions, schedules, or ticket stubs; use Day 01–Day 04 and Roman numeral editions.
- Don't: Do not use real film festival names, real living directors, copyrighted movie stills, recognizable actors, or trademarked award emblems.
- Don't: Do not hide full sections with clip-path or opacity: 0 waiting on IntersectionObserver; keep all content visible by default.
- Don't: Do not mention VibeFather in site copy other than the optional [CREDIT] footer link.

## Motion
- Crisp 160ms seat-toggle scale detent and color transition (Celluloid Slate -> Festival Vermilion / Projector Amber) on auditorium seat click.
- Smooth 260ms cross-fade when filtering timetable rows by Venue, Festival Day, or Program Strand.
- Live perforated Collectible Ticket Pass update with subtle ink-stamp pulse whenever seats or screenings change.
- Complete prefers-reduced-motion compliance keeping all sections immediately visible.

## Imagery
Three unified moody 35mm cinema photographs downloaded locally into public/images/: hero.webp (16:9 dark modernist auditorium illuminated by a warm tungsten projector beam over vermilion velvet seats), projector.webp (4:3 close-up 35mm brushed-steel cinema projector reels and glass lens in amber glow), and auditorium.webp (4:3 minimalist modernist festival foyer at twilight with dark concrete colonnades and crimson velvet curtain).

## Tone
Cinematic, intellectual, sharp, and atmospheric—like a European 35mm repertory catalog printed on dark ink stock.

---
— Prompt by VibeFather · https://vibefather.ai/t/indie-film-festival-seat-booking-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
