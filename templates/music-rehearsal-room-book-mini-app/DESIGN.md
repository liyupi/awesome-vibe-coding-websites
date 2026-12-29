---
name: "Music Rehearsal Room Book Mini-App"
rounded: "full"
colors:
  soundproof_tolex_black: "#0E0F12"
  rack_faceplate_charcoal: "#181A20"
  recessed_switch_well: "#23262F"
  knurled_steel_rim: "#343946"
  studio_silkscreen_white: "#F3F1EC"
  console_graphite: "#9A9EA8"
  vacuum_tube_orange: "#FF7A1A"
  vu_phosphor_green: "#38D39F"
  patch_bay_red: "#E63946"
  brushed_brass: "#D4A359"
typography:
  studio_wordmark_room_tier_headings_rack_unit_labels_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  backline_equipment_specs_acoustic_details_load_in_guidance_and_helper_notes: { family: "Inter", weights: [400, 500, 600] }
  hourly_slot_matrix_cells_wattages_stc_decibels_rental_prices_and_6_digit_door_pin: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px industrial rack spacing inside the 390px viewport: 16px horizontal screen gutters, 12px vertical module spacing, 14px rack faceplate padding, and >=44px touch targets on every room selector, matrix time cell, gear rocker switch, door keypad button, and bottom nav tab. On desktop (>640px), generous 40px studio margins centering a 410px synchronized console overview rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px."
radius: "18px on primary rack faceplate room cards and smart-door access modules, 12px on 1U gear rental units and keypad keys, 9999px on room filter chips, STC isolation pills, and LED badges, 22px top radius on backline spec sheets, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Music Rehearsal Room Book Mini-App — Design System

## Overview
Build [BRAND], a mobile-first soundproof band and solo music rehearsal studio booking mini-program located at [STUDIO_LOCATION], supported by house engineer [STUDIO_TECH], starting at [SOLO_RATE] for solo practice booths with signature [SIGNATURE_RENTAL] rack add-ons. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark architectural mobile viewport showcase beside a synchronized studio console overview rail. Core workflows include soundproof room tier cards listing fictional drum kits, tube amps, and PA specs with an interactive SVG acoustic diagram, an hourly time-slot matrix, tactile pedalboard and microphone rental add-ons with optional Web Audio switch feedback, and an instant smart-door keypad PIN reveal with a working keypad tester — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Bands and solo musicians booking late-night or weekend rehearsal suites, independent soundproof studio operators automating smart-lock access, and tactile industrial mobile UI designers.
- Tone: Tactile dark industrial audio rack, warm glowing vacuum-tube amber accents, brushed studio hardware precision, effortless late-night legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Soundproof Tolex Black** `#0E0F12` — Primary dark acoustic studio canvas for the mobile shell and desktop rack stage
- **Rack Faceplate Charcoal** `#181A20` — Tactile beveled room tier cards, 1U gear add-on modules, and smart-door keypad housing
- **Recessed Switch Well** `#23262F` — Depressed rocker-switch wells, booked time-slot cells, and keypad button recesses
- **Knurled Steel Rim** `#343946` — Crisp 1px hardware panel borders, rack screw indicators, and slot matrix hairlines
- **Studio Silkscreen White** `#F3F1EC` — Primary warm off-white silkscreen headings, room titles, PIN numerals, and WCAG AAA copy
- **Console Graphite** `#9A9EA8` — Secondary drum/amp wattage specs, acoustic isolation ratings, and inactive nav labels
- **Vacuum Tube Orange** `#FF7A1A` — Primary booking CTAs, selected room LED glow, active slot cells, and warm amp indicator
- **VU Phosphor Green** `#38D39F` — Available slot LEDs, STC-64 isolation badge, rack-ON status lights, and door-unlocked state
- **Patch-Bay Red** `#E63946` — Occupied slot indicator, audio-muted LED, and high-output PA alert accents
- **Brushed Brass** `#D4A359` — Tube amp valve highlights, premium showcase room trim, and rotary dial markers

## Typography
- **Studio wordmark, room tier headings, rack unit labels, and primary CTA buttons** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Backline equipment specs, acoustic details, load-in guidance, and helper notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Hourly slot matrix cells, wattages, STC decibels, rental prices, and 6-digit door PIN** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px industrial rack spacing inside the 390px viewport: 16px horizontal screen gutters, 12px vertical module spacing, 14px rack faceplate padding, and >=44px touch targets on every room selector, matrix time cell, gear rocker switch, door keypad button, and bottom nav tab. On desktop (>640px), generous 40px studio margins centering a 410px synchronized console overview rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn tactile dark industrial SVG graphics and Lucide icons with zero external image fetches. Includes a bespoke glowing vacuum-tube waveform emblem for [BRAND], an interactive top-down SVG Soundproof Rehearsal Room Floorplan showing corner bass traps, drum riser, dual tube amp stacks, floor wedges, and mixer bay tailored to each room tier, crisp mini SVG icons for pedalboards, studio microphones, bronze cymbals, and 8-track recorders, and a backlit hardware smart-door keypad module.

## Shapes
- Border radius: 18px on primary rack faceplate room cards and smart-door access modules, 12px on 1U gear rental units and keypad keys, 9999px on room filter chips, STC isolation pills, and LED badges, 22px top radius on backline spec sheets, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Studio Console Showcase (Mobile <=640px: full-viewport flex column with sticky 58px hardware faceplate header, independently scrollable screen, and fixed 68px tactile bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Hardware Header & Tactile Audio Toggle (58px sticky hardware header (bg-[#181A20]/94 backdrop-blur-md border-b border-[#343946]) with crisp single-line alignment and zero overflow at 390px.)
- Soundproof Room Tier Cards & Backline Spec Diagram (#/rooms) (168px interactive SVG acoustic floorplan card, horizontal filter pills, 12px-spaced beveled room tier cards (rounded-[18px], p-4, border-[#343946]) with mono price/spec badges, and bold orange CTA.)
- Interactive Hourly Time-Slot Matrix (#/slots) (Relative day segmented pills, crisp horizontal-safe 4-room hourly matrix card with glowing status LEDs and >=44px tap targets, plus sticky-feeling session summary card.)
- Pedalboard, Mic & Backline Rental Add-On Rack (#/gear) (Filter capsule strip, stacked 1U beveled dark-charcoal rack cards with subtle corner screw dots, bespoke 48px SVG gear graphics, right-aligned rocker switches, and bottom summary bar.)
- Smart-Door Keypad PIN Reveal & Interactive Latch Tester (#/pin) (Itemized dark rack receipt card, backlit PIN display window with shutter toggle, interactive 3x4 tactile door keypad with >=46px keys and live status LED bar, plus compact load-in notes.)

## Do's and Don'ts
- Don't: Do NOT use any real musical instrument brands, guitar amplifier trademarks, microphone or pedal manufacturers, or real rehearsal studio chains; keep every studio, amp, drum kit, PA, and pedalboard 100% fictional.
- Don't: Do NOT autoplay Web Audio on page load; initialize and resume AudioContext strictly inside explicit user click handlers and always honor the visible top-bar Mute toggle with zero external audio files.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist dark architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use strictly relative labels like 'Today', 'Tomorrow', 'Next Evening', '18:00–20:00').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Selecting a room tier snaps its Vacuum Tube Orange power LED on in 160ms and cross-fades the top-down SVG studio acoustic floorplan and backline placements in 240ms.
- Tapping hourly slot matrix cells presses with a tactile 100ms mechanical detent and highlights the contiguous booking range in glowing Vacuum Tube Orange.
- Flipping any 1U rental gear rocker switch slides its physical toggle nub across in 160ms, lights its VU Phosphor Green status LED, and updates the live rack total.
- Revealing the 6-digit smart-door PIN sweeps open a crisp hardware shutter veil over 220ms; entering the PIN on the interactive keypad flashes the VU Phosphor Green LATCH OPEN bar.
- All LED pulses, shutter sweeps, and mechanical detents strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn tactile dark industrial SVG graphics and Lucide icons with zero external image fetches. Includes a bespoke glowing vacuum-tube waveform emblem for [BRAND], an interactive top-down SVG Soundproof Rehearsal Room Floorplan showing corner bass traps, drum riser, dual tube amp stacks, floor wedges, and mixer bay tailored to each room tier, crisp mini SVG icons for pedalboards, studio microphones, bronze cymbals, and 8-track recorders, and a backlit hardware smart-door keypad module.

## Tone
Tactile dark industrial audio rack, warm glowing vacuum-tube amber accents, brushed studio hardware precision, effortless late-night legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/music-rehearsal-room-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
