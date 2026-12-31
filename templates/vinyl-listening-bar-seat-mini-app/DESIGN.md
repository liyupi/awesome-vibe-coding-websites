---
name: "Vinyl Listening Bar Seat Mini-App"
rounded: "full"
colors:
  sumi_listening_room: "#11100E"
  smoked_hinoki_walnut: "#1C1916"
  warm_washi_paper: "#F3EBDD"
  aged_kraft_linen: "#E5D9C3"
  sumi_ink_dark: "#1B1815"
  tube_filament_amber: "#E09843"
  vermilion_obi_seal: "#C84332"
  acoustic_matcha_sage: "#4E8569"
  rice_paper_ivory: "#F4EDE1"
  ash_cedar_muted: "#A39A8E"
  hairline_cedar: "#302B26"
typography:
  editorial_serif_display_headings_lp_titles_door_pass_masthead: { family: "Newsreader", weights: [500, 600, 700] }
  ui_navigation_seat_controls_etiquette_notes_menu_descriptions: { family: "DM Sans", weights: [400, 500, 600, 700] }
  acoustic_db_imaging_telemetry_rpm_catalog_codes_timers_qr_pass_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True full-bleed responsive web application shell with zero fake phone frames. Mobile (<768px): 16px horizontal padding, 14px card spacing, 82px bottom padding to clear the fixed frosted bottom tab bar, minimum 44px touch targets on every seat marker, LP button, audio toggle, and nav tab. Tablet (768px–1023px): 84px icon+label left rail + fluid listening workspace + compact floating turntable status strip. Desktop (>=1024px): 240px left navigation rail + spacious multi-column center stage + sticky 340px right-hand Live Session & Acoustic Summary column at >=1180px."
radius: "16px rounded corners on the turntable plinth deck, acoustic floorplan chassis, and warm-paper door pass ticket; 10px on LP sleeve cards (authentic crisp record-jacket feel) and highball menu cards; 9999px pill radius on session windows, acoustic zone filters, request tokens, and audio status pills."
---

# Vinyl Listening Bar Seat Mini-App — Design System

## Overview
A Tokyo-inspired Japanese hi-fi audiophile vinyl listening bar seat reservation, interactive acoustic sweet-spot map, and live turntable request queue mini-app for [BRAND] in [DISTRICT]. Delivers a true three-breakpoint responsive shell (mobile bottom tab bar and slide-up sheets under 768px; tablet/desktop left navigation rail and persistent live session rail at 768px and above — never wrapped in a fake smartphone bezel). Features a live animated spinning vinyl 'Now Playing' turntable deck with procedural Web Audio warm lo-fi jazz/ambient preview synthesis, an interactive horn-speaker stereo triangle seating map, a crate-digging LP catalog with procedural geometric sleeve art and request tokens, a Japanese highball & small-plates menu on warm washi-paper cards, and a printable QR door pass persisted in localStorage.

- Audience: Audiophiles and vinyl collectors booking sweet-spot seats at listening bars, couples seeking intimate late-night Tokyo-style kissaten experiences, and hospitality founders or developers building music-venue booking web apps.
- Tone: Quiet, reverent, tactile Japanese kissaten craft — warm analog clarity, unhurried liner-note typography, crisp acoustic specs without pretension or loud club hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sumi Listening Room** `#11100E` — Primary full-viewport acoustic dark background canvas
- **Smoked Hinoki Walnut** `#1C1916` — Turntable plinth deck, floorplan chassis, desktop left rail, and mobile frosted bottom bar
- **Warm Washi Paper** `#F3EBDD` — Signature tactile Japanese paper surface for LP sleeve cards, highball menu cards, and the QR Door Pass ticket
- **Aged Kraft Linen** `#E5D9C3` — Secondary warm paper tone for ticket stubs, obi metadata strips, and perforated ledger panels
- **Sumi Ink Dark** `#1B1815` — High-contrast dark ink headlines and body typography printed on Warm Washi Paper cards (WCAG AAA)
- **Tube Filament Amber** `#E09843` — Primary glowing accent — horn stereo triangle wavefronts, spinning strobe dots, VU needle glow, and active CTA buttons
- **Vermilion Obi Seal** `#C84332` — Signature Japanese hanko & obi red — Now Spinning indicator, vinyl center label, hanko seal stamp, and LP request tokens
- **Acoustic Matcha Sage** `#4E8569` — Open seat availability dot, Prime Sweet-Spot acoustic badge, and confirmed reservation pill
- **Rice Paper Ivory** `#F4EDE1` — High-contrast primary typography on Sumi Ink and Hinoki Walnut dark surfaces
- **Ash Cedar Muted** `#A39A8E` — Secondary acoustic specs, RPM/dB labels, and listening etiquette captions on dark surfaces
- **Hairline Cedar** `#302B26` — 1px architectural floorplan walls, deck panel borders, and subtle walnut seams

## Typography
- **Editorial serif display headings, LP titles & door pass masthead** — Newsreader (OFL), weights 500/600/700. Self-host the font files.
- **UI navigation, seat controls, etiquette notes & menu descriptions** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Acoustic dB/imaging telemetry, RPM, catalog codes, timers & QR pass IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True full-bleed responsive web application shell with zero fake phone frames. Mobile (<768px): 16px horizontal padding, 14px card spacing, 82px bottom padding to clear the fixed frosted bottom tab bar, minimum 44px touch targets on every seat marker, LP button, audio toggle, and nav tab. Tablet (768px–1023px): 84px icon+label left rail + fluid listening workspace + compact floating turntable status strip. Desktop (>=1024px): 240px left navigation rail + spacious multi-column center stage + sticky 340px right-hand Live Session & Acoustic Summary column at >=1180px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural inline SVG & Canvas visuals combining dark Japanese architectural blueprints with Warm Washi Paper modernist graphics — zero stock photography or copyrighted album covers. Includes: (1) detailed spinning 12-inch vinyl turntable SVG with concentric microgrooves, radial sheen, stroboscope platter dots, vermilion center label, pivoting tonearm, and glowing dual VU meters; (2) interactive acoustic floorplan SVG depicting twin Cedar Bi-Radial Horn Speakers, stereo triangle wavefront arcs, DJ booth, and 14 color-coded selectable seats; (3) 10 unique procedural Japanese modernist geometric LP sleeve cover SVGs (washi cream, vermilion sun, sumi ink brush arcs, indigo grids, ochre stripes, moss concentric circles) with vertical obi strips; (4) minimalist inline SVG highball, nel-drip carafe, and small-plate emblems; (5) a vermilion hanko stamp SVG and deterministic 21x21 SVG QR door-pass matrix.

## Shapes
- Border radius: 16px rounded corners on the turntable plinth deck, acoustic floorplan chassis, and warm-paper door pass ticket; 10px on LP sleeve cards (authentic crisp record-jacket feel) and highball menu cards; 9999px pill radius on session windows, acoustic zone filters, request tokens, and audio status pills. (token: `full`)

## Components
- Adaptive Kissaten App Shell (Mobile Bottom Tabs, Desktop Rail & Live Session Panel) (Zero fake phone frames. Under 768px: sticky 56px sumi-ink top bar + fixed 64px frosted bottom tab bar (#1C1916/94 backdrop-blur, 1px #302B26 top border, Tube Filament Amber active tab, safe-area inset). 768px–1023px: 84px compact left rail + fluid workspace + sticky mini-player strip. >=1024px: 240px left rail + fluid workspace + sticky 340px right-hand Live Session Panel (>=1180px).)
- Live Animated Spinning Vinyl Turntable Deck & Web Audio Preview (Full-width rounded-2xl dark walnut deck housing with a balanced 2-column desktop split (left 220px–260px spinning turntable platter + tonearm; right warm washi liner card + live VU meters + Web Audio transport controls). On mobile (<768px), stacks cleanly with a crisp 180px centered platter above tactile full-width audio transport controls.)
- Interactive Acoustic Sweet-Spot Seating Map & Seat Configurator (Rounded-2xl Smoked Hinoki Walnut architectural panel. Desktop (>=960px) places the interactive SVG floorplan (7 cols) beside the Warm Washi Paper Seat Acoustic Inspector card (5 cols); mobile stacks the touch-friendly SVG room blueprint cleanly above the seat telemetry & session picker with 44px+ hit targets on every seat circle.)
- Selector Request Queue & Analog Token Bar (Horizontal warm-bordered queue strip on desktop with horizontal scroll or clean vertical stack on mobile; token badges rendered in JetBrains Mono with vermilion seal accents.)
- Crate-Digging LP Catalog (Warm Washi Paper Sleeves) (Responsive 2-column sleeve grid on desktop (>=1024px), 2-column on tablet, 1-column on mobile. Each card combines a crisp square procedural SVG vinyl jacket peeking slightly from its sleeve edge beside Warm Washi Paper liner copy and dark Sumi Ink action buttons.)
- Warm Washi Paper Highball, Pour-Over & Plates Menu (2-column Warm Washi Paper card grid on tablet/desktop, 1-column stack on mobile, with a compact 'Quiet Table Delivery' note explaining that drinks arrive silently between LP sides.)

## Do's and Don'ts
- Don't: NEVER wrap the application in a fake phone bezel, smartphone mockup frame, notch, or narrow desktop phone shell — build a true three-breakpoint responsive web app across 390px mobile, 768px tablet, and 1440px desktop.
- Don't: NEVER include real musicians, bands, composers, record labels, real hi-fi audio equipment brands, or real whisky/spirit trademarks anywhere in the catalog, turntable specs, menu, or variables.
- Don't: NEVER display hardcoded calendar dates or years anywhere on seats, sessions, sleeves, or door passes — always use relative listening labels like Tonight, Prime 8:30 PM, Tomorrow, or Side A.
- Don't: NEVER load external audio files (.mp3/.wav), external stock photography, Unsplash/Pexels URLs, Google Fonts CDN links, or backend servers — synthesize warm lo-fi jazz/ambient preview audio purely via Web Audio API unlocked on user gesture, bundle Fontsource fonts locally, and draw all vinyl sleeves, turntable hardware, and acoustic maps procedurally in SVG/Canvas.
- Don't: NEVER auto-play audio before a user clicks Play, and always provide an immediately visible Play/Pause & Mute control plus a Vinyl Crackle toggle.
- Don't: NEVER open with an empty reservation, empty crate catalog, or empty request queue — pre-populate realistic evening seating availability, an active default seat pass, 10 original LPs, and 2 queued house requests persisted in localStorage.
- Don't: NEVER hide elements behind scroll-triggered opacity:0 or clip-path gates; respect prefers-reduced-motion across platter rotation and wavefront pulses; set base: './' and build.sourcemap: false in vite.config.ts; never mention VibeFather except in the optional [CREDIT] footer link.

## Motion
- Spinning vinyl platter rotates continuously at true visual 33⅓ RPM (~1.8s/rev) or 45 RPM (~1.33s/rev) via smooth CSS transform when playing, while the mechanical S-shaped tonearm pivots smoothly (420ms cubic-bezier(0.22, 1, 0.36, 1)) onto the groove and lifts back to its cradle when paused.
- Dual analog VU meter needles respond smoothly to live Web Audio analyser energy when preview audio is playing, settling gently to rest when paused.
- Selecting any seat on the acoustic floorplan smoothly highlights its stereo sightlines from both Cedar Horn Speakers and updates the live imaging/SPL telemetry bars over 220ms.
- Tactile press detent (scale 0.97 over 120ms) on seat pins, LP request buttons, highball steppers, and Reserve Seat CTA; route switches use a clean 180ms opacity + 6px settle without opacity-0 scroll gates.
- Respect @media (prefers-reduced-motion: reduce) by pausing platter rotation and wavefront pulses cleanly while keeping every interactive control crisp.

## Imagery
100% procedural inline SVG & Canvas visuals combining dark Japanese architectural blueprints with Warm Washi Paper modernist graphics — zero stock photography or copyrighted album covers. Includes: (1) detailed spinning 12-inch vinyl turntable SVG with concentric microgrooves, radial sheen, stroboscope platter dots, vermilion center label, pivoting tonearm, and glowing dual VU meters; (2) interactive acoustic floorplan SVG depicting twin Cedar Bi-Radial Horn Speakers, stereo triangle wavefront arcs, DJ booth, and 14 color-coded selectable seats; (3) 10 unique procedural Japanese modernist geometric LP sleeve cover SVGs (washi cream, vermilion sun, sumi ink brush arcs, indigo grids, ochre stripes, moss concentric circles) with vertical obi strips; (4) minimalist inline SVG highball, nel-drip carafe, and small-plate emblems; (5) a vermilion hanko stamp SVG and deterministic 21x21 SVG QR door-pass matrix.

## Tone
Quiet, reverent, tactile Japanese kissaten craft — warm analog clarity, unhurried liner-note typography, crisp acoustic specs without pretension or loud club hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/vinyl-listening-bar-seat-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
