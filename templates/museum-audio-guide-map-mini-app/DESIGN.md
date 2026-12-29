---
name: "Museum Audio Guide Map Mini-App"
rounded: "none"
colors:
  gallery_limestone_cream: "#F5F1E8"
  warm_rice_paper: "#FAF7F0"
  studio_travertine_stage: "#EAE3D5"
  deep_sumi_ink: "#1C1A17"
  warm_graphite_ink: "#635D53"
  cinnabar_vermilion: "#C43E2B"
  celadon_jade: "#4B7264"
  stone_hairline: "#DDD4C3"
  brushed_bronze: "#9A7B4F"
typography:
  museum_wordmark_artwork_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  transcripts_wayfinding_controls: { family: "Inter", weights: [400, 500, 600] }
  3_digit_stop_codes_audio_timecodes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "4px calm editorial grid inside the mobile mini-app (16px horizontal padding, 14px card rhythm, >=44px touch targets on every map pin, keypad button, audio control, and bottom tab); desktop studio stage uses 48px gutters balancing a 360px curatorial control console and a centered 402x812px architectural mobile stage."
radius: "32px outer architectural frame radius on desktop (0px edge-to-edge on mobile <= 640px), 20px artwork & transcript cards, 14px ceramic keypad buttons, 9999px wayfinding pins and mini-program header capsule."
---

# Museum Audio Guide Map Mini-App — Design System

## Overview
Build [BRAND], an interactive mobile-first art museum audio guide, 3-digit exhibit keypad, and architectural gallery floorplan mini-app for the exhibition '[EXHIBITION_TITLE]' spanning four fictional wings ([WING_SUITE]) and eight fictional stops (101–108). On mobile viewports (<= 640px, verified at 390x844), render edge-to-edge as a serene cultural mini-program with zero horizontal overflow, clean mini-app top capsule bar, persistent mini audio dock, and 4-tab bottom navigation ('Map', 'Keypad', 'Guide', 'Route'). On desktop viewports (> 640px, verified at 1440x900), present a warm editorial limestone studio stage pairing a left-side Scenario & Wing Control Console with a centered-right architectural matte-stone framed interactive mobile viewport container (402x812px, strictly zero commercial phone hardware silhouette).

- Audience: Museum visitors, exhibition curators, cultural institutions, and mobile mini-program designers.
- Tone: Serene, scholarly, architectural neo-Chinese warm-paper restraint — unhurried museum placard clarity, refined serif hierarchy, crisp wayfinding pins, zero commercial clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Limestone Cream** `#F5F1E8` — Primary mobile shell canvas and warm architectural floorplan ground
- **Warm Rice Paper** `#FAF7F0` — Elevated exhibit cards, keypad keys, transcript sheets, and mini-player dock
- **Studio Travertine Stage** `#EAE3D5` — Outer desktop showcase backdrop and recessed courtyard map fill
- **Deep Sumi Ink** `#1C1A17` — Primary editorial serif titles, keypad numerals, active transcript line, and dark pill buttons
- **Warm Graphite Ink** `#635D53` — Secondary curatorial notes, gallery labels, inactive transcript lines, and captions
- **Cinnabar Vermilion** `#C43E2B` — Wayfinding exhibit pins (101–108), active map pin pulse, seal stamps, and primary play/jump accent
- **Celadon Jade** `#4B7264` — Visited stop checkmarks, curated route progress ring, and calm active status badges
- **Stone Hairline** `#DDD4C3` — 1px architectural blueprint lines, card dividers, and desktop frame border
- **Brushed Bronze** `#9A7B4F` — Subtle exhibition framing accents, highlight route dotted connector, and wing numerals

## Typography
- **Museum Wordmark & Artwork Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Transcripts, Wayfinding & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **3-Digit Stop Codes & Audio Timecodes** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: 4px calm editorial grid inside the mobile mini-app (16px horizontal padding, 14px card rhythm, >=44px touch targets on every map pin, keypad button, audio control, and bottom tab); desktop studio stage uses 48px gutters balancing a 360px curatorial control console and a centered 402x812px architectural mobile stage.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke inline SVG architectural and museum art graphics with zero external image requests: an interactive architectural blueprint floorplan of 4 gallery wings around a central courtyard reflecting pond, cinnabar seal stamps, and 8 distinct gallery-grade inline SVG artwork plates (celadon vessel, patinated bronze bell, split basalt monolith, folding vermilion lacquer screen, misty ink limestone scroll, suspended brass mobile, indigo silk lattice, and ash-glazed stoneware tea bowl).

## Shapes
- Border radius: 32px outer architectural frame radius on desktop (0px edge-to-edge on mobile <= 640px), 20px artwork & transcript cards, 14px ceramic keypad buttons, 9999px wayfinding pins and mini-program header capsule. (token: `none`)

## Components
- Adaptive Mini-App Shell & Desktop Curatorial Stage (Full-bleed 100% width flex-col on <= 640px; centered max-w-[1160px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 on desktop.)
- Mini-Program Top Exhibition Header (Sticky 56px header over #F5F1E8/95 with 1px #DDD4C3 bottom hairline, zero text clipping at 390px.)
- Interactive Gallery Wing Floorplan Map (Full-width framed SVG blueprint card (#FAF7F0 with 1px #DDD4C3 border, 320px tall) paired with a docked preview card inside the mobile scroll area; all 8 pins have >=44px invisible hit targets.)
- Tactile 3-Digit Exhibit Number Keypad (Centered mobile dial workspace with 16px padding, 3-column grid with 10px gaps, generous ceramic-textured keys (#FAF7F0 with subtle bottom bevel shadow).)
- Ambient Web Audio Narration Player & Synced Transcript (Single-column scrollable editorial showcase inside the mobile shell with framed artwork plate (220px tall), grouped player card (#FAF7F0), and comfortable 16px-leading transcript stack.)
- Curated 45-Minute Highlight Route Progress (Scrollable vertical itinerary with 1px #DDD4C3 timeline spine, 72px stop cards with >=44px tap areas, zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not mention any real museum, gallery, or cultural institution names (no Louvre, MoMA, The Met, Tate, Guggenheim, Uffizi, Palace Museum, National Gallery, or British Museum).
- Don't: Do not draw a recognizable commercial smartphone hardware silhouette (no iPhone/Android bezels, notches, Dynamic Island, or physical side buttons) — render 100% edge-to-edge with zero frame on mobile (<= 640px) and use a serene architectural limestone viewport shell only on desktop (> 640px).
- Don't: Do not display any calendar years, historical dates, century labels, or copyright years anywhere in the frontend UI; identify exhibits strictly by stop number (101–108), title, fictional artist/atelier, medium, and gallery wing.
- Don't: Do not make any external network requests: zero external MP3/WAV audio files, zero external artwork photos, zero Google Fonts CDNs, and zero backend APIs.
- Don't: Do not auto-play Web Audio on page load before a user gesture; initialize and resume AudioContext cleanly only upon user interaction and always expose an accessible mute/unmute toggle.
- Don't: Do not ship source maps or allow horizontal overflow at 390x844 mobile or 1440x900 desktop; build cleanly with npm run build and Vite base: './'.
- Don't: Do not hide content permanently with clip-path or opacity: 0 waiting for scroll observers; respect prefers-reduced-motion everywhere.

## Motion
- Gentle concentric cinnabar ripple around the active exhibit pin on the SVG gallery floorplan (2.2s ease-out loop, paused under prefers-reduced-motion)
- Tactile ceramic keypad press detent (scale 0.96 over 110ms) with subtle Web Audio woodblock tap and ink-slot digit reveal
- Smooth synced transcript line highlight & gentle auto-scroll tracking active narration timecode (220ms ease-out)
- Live animated SVG acoustic waveform bars responding smoothly while ambient Web Audio narration plays
- Slide-up Exhibit Preview Card & Audio Drawer transition (250ms cubic-bezier(0.22, 1, 0.36, 1)) contained cleanly inside the mobile viewport
- Curated 45-minute route progress SVG ring & dashed map trail stroke animation as stops are marked visited

## Imagery
100% bespoke inline SVG architectural and museum art graphics with zero external image requests: an interactive architectural blueprint floorplan of 4 gallery wings around a central courtyard reflecting pond, cinnabar seal stamps, and 8 distinct gallery-grade inline SVG artwork plates (celadon vessel, patinated bronze bell, split basalt monolith, folding vermilion lacquer screen, misty ink limestone scroll, suspended brass mobile, indigo silk lattice, and ash-glazed stoneware tea bowl).

## Tone
Serene, scholarly, architectural neo-Chinese warm-paper restraint — unhurried museum placard clarity, refined serif hierarchy, crisp wayfinding pins, zero commercial clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/museum-audio-guide-map-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
