---
name: "Library Seat & Book Borrow Mini-App"
rounded: "full"
colors:
  archival_linen_paper: "#F6F2E9"
  ivory_index_card: "#FDFBF7"
  bookcloth_indigo: "#1C2A39"
  quiet_folio_slate: "#5E676E"
  reading_room_sage: "#2D6A5B"
  brass_lamp_ochre: "#C98A2C"
  sunlit_window_sky: "#4B7F9E"
  archive_terracotta: "#B8533C"
typography:
  literary_display_headings_room_names_and_book_titles: { family: "Newsreader", weights: [500, 600, 700] }
  navigation_tabs_amenity_filters_and_clean_ui_copy: { family: "Inter", weights: [400, 500, 600] }
  desk_codes_focus_countdown_call_numbers_isbns_and_barcode_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tranquil 4px grid inside the 390px mobile shell: 16px horizontal screen gutters, 12px vertical card rhythm, 16px card padding, and >=44px tap targets across floor tabs, amenity filters, interactive floorplan desks, timer buttons, and bottom navigation. On desktop (>640px), spacious 48px stage margin framing a 420px calm study overview rail and 390px architectural mobile viewport shell separated by 56px."
radius: "16px on archival ivory cards and library membership card, 12px on desk floorplan tiles and miniature book covers, 9999px on amenity filter chips and due-countdown pills, and 34px clean architectural outer radius on the desktop mobile viewport shell."
---

# Library Seat & Book Borrow Mini-App — Design System

## Overview
Build [BRAND], a mobile-first city library study-seat reservation, quiet-zone occupancy monitor, self-checkout book scanner, and borrowed-book tracker mini-app for [BRANCH_NAME]. On viewports <=640px it runs as a full-bleed edge-to-edge native mobile shell; on desktop (>640px) it presents a refined framed interactive mobile showcase beside a synchronized study-room overview rail. Core features include an interactive SVG reading-room desk map with power-outlet and window-seat filters, a working focus check-in timer with temporary break hold, a simulated ISBN self-checkout scanner, borrowed book due-countdown cards with one-tap renewal, and a digital library card barcode persisted in localStorage.

- Audience: Students, remote researchers, avid readers, and public or campus library teams designing serene mobile-first visitor services.
- Tone: Serene, scholarly, unhurried, archival warmth with crystal-clear utility and zero visual noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Linen Paper** `#F6F2E9` — Primary warm-paper background inside the mobile shell and quiet workspace canvas
- **Ivory Index Card** `#FDFBF7` — Elevated desk inspector cards, borrowed book tiles, and crisp archival panels
- **Bookcloth Indigo** `#1C2A39` — Primary literary serif headings, digital library card backdrop, and crisp body ink
- **Quiet Folio Slate** `#5E676E` — Call numbers, secondary floor captions, inactive tabs, and quiet acoustic readouts
- **Reading Room Sage** `#2D6A5B` — Primary CTA buttons, available desk fills, healthy loan countdown bars, and active tab highlights
- **Brass Lamp Ochre** `#C98A2C` — Power-outlet badges, active checked-in seat ring, circular focus timer arc, and scanner beam
- **Sunlit Window Sky** `#4B7F9E` — Window-view amenity filter pills and soft north-glass daylight accents on the floorplan
- **Archive Terracotta** `#B8533C` — Occupied desk indicators and urgent 2-day book return countdown badges

## Typography
- **Literary display headings, room names, and book titles** — Newsreader (OFL), weights 500/600/700. Self-host the font files.
- **Navigation tabs, amenity filters, and clean UI copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Desk codes, focus countdown, call numbers, ISBNs, and barcode IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tranquil 4px grid inside the 390px mobile shell: 16px horizontal screen gutters, 12px vertical card rhythm, 16px card padding, and >=44px tap targets across floor tabs, amenity filters, interactive floorplan desks, timer buttons, and bottom navigation. On desktop (>640px), spacious 48px stage margin framing a 420px calm study overview rail and 390px architectural mobile viewport shell separated by 56px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn archival vector visuals with zero external image requests. The Reading Room Desk Map is an architectural SVG floorplan illustrating the north sunlit glass wall, oak communal tables, individual carrels, acoustic quiet-zone perimeter, power-outlet lightning pips, and 14 selectable desks. The Self-Checkout Scanner renders a crisp minimalist vector reticle viewfinder. Each fictional borrowed and scannable book displays a distinct minimalist typographic SVG miniature book cover in bookcloth tones, and the Digital Library Card includes a crisp deterministic SVG Code-128 style barcode.

## Shapes
- Border radius: 16px on archival ivory cards and library membership card, 12px on desk floorplan tiles and miniature book covers, 9999px on amenity filter chips and due-countdown pills, and 34px clean architectural outer radius on the desktop mobile viewport shell. (token: `full`)

## Components
- Responsive Shell & Desktop Reading-Room Showcase (Mobile <=640px: full-viewport flex column with sticky 58px header, scrollable content area, and fixed 68px warm-ivory bottom tab bar. Desktop >640px: centered max-w-[1040px] min-h-screen two-column showcase fitting 1440x900 cleanly.)
- Library Top Bar & Quiet-Zone Occupancy Meter (Sticky warm-ivory bar (bg-[#FDFBF7]/94 backdrop-blur-md border-b border-[#E2D9C8]) at 58px height; occupancy strip fits cleanly inside a 16px-inset ivory card.)
- Interactive Reading Room Desk Map & Amenity Filters (#/seats) (Full-width rounded-2xl framed architectural SVG floorplan with crisp legend ('Open · Occupied · Mine') and responsive viewBox; Selected Desk Card sits directly underneath with 44px touch buttons.)
- Focus Check-In Timer & Active Seat Hold (#/focus) (Centered circular 210px SVG timer card flanked by duration preset pills, full-width primary Start/Pause control, and 3-column calm session metrics bar.)
- Self-Checkout Book Scanner View (#/scan) (Compact 184px scanner viewfinder card at top, primary scan CTA, and clean stacked shelf-book cards with custom 44x60px SVG book cover thumbnails.)
- Borrowed Books Due-Countdown Cards & Digital Library Barcode (#/books) (Prominent digital library card at top followed by ivory index-card book rows with left miniature SVG cover, middle metadata & due bar, and right Renew button.)

## Do's and Don'ts
- Don't: Do not include any backend, remote API calls, camera permission requests, analytics, CDN scripts, Google Fonts links, or external image URLs — every font, icon, and graphic must be bundled locally.
- Don't: Do not reference any real city libraries, universities, real book titles, real authors, real ISBNs, or third-party super-app chrome; keep every library branch, book, author, and reader 100% fictional.
- Don't: Do not render a commercial smartphone hardware bezel, notch, Dynamic Island, or hardware brand mark on the desktop showcase frame; keep the desktop container a calm minimalist architectural viewport shell, and render completely edge-to-edge with zero outer frame at viewports <=640px.
- Don't: Do not display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like Due in 2 days, 2 hrs slot, 25:00 timer, 95 min today).
- Don't: Do not cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not ship source maps or leave any unbundled external asset in dist/.
- Don't: Do not mention VibeFather inside the app content other than the optional [CREDIT] variable.

## Motion
- Selecting an available desk on the SVG floorplan smoothly expands a warm Brass Lamp Ochre focus ring in 220ms and updates the seat card below.
- Running the Focus Check-In Timer smoothly interpolates the SVG circular brass countdown arc every second with zero layout shift.
- The Self-Checkout Book Scanner viewfinder sweeps a soft horizontal brass beam across the reticle (pauses cleanly under prefers-reduced-motion) and flashes a sage check badge on scan.
- Tapping 'Renew +14 Days' on a borrowed book smoothly widens the due-countdown progress bar and transitions its badge from ochre/terracotta to Reading Room Sage in 260ms.
- Bottom tab active pill slides gracefully across the 4 destinations in 200ms cubic-bezier(0.22, 1, 0.36, 1).

## Imagery
100% bespoke code-drawn archival vector visuals with zero external image requests. The Reading Room Desk Map is an architectural SVG floorplan illustrating the north sunlit glass wall, oak communal tables, individual carrels, acoustic quiet-zone perimeter, power-outlet lightning pips, and 14 selectable desks. The Self-Checkout Scanner renders a crisp minimalist vector reticle viewfinder. Each fictional borrowed and scannable book displays a distinct minimalist typographic SVG miniature book cover in bookcloth tones, and the Digital Library Card includes a crisp deterministic SVG Code-128 style barcode.

## Tone
Serene, scholarly, unhurried, archival warmth with crystal-clear utility and zero visual noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/library-seat-book-borrow-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
