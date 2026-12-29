---
name: "Bouldering Climbing Gym Pass Mini-App"
rounded: "full"
colors:
  warm_chalk_paper: "#F4EFE6"
  plywood_sand_card: "#FBF8F2"
  iron_charcoal_ink: "#1D1B18"
  gravel_slate: "#625C53"
  blaze_hold_orange: "#E8541E"
  pine_slab_green: "#1F7A4D"
  cobalt_cave_blue: "#2457C5"
  ochre_tape_amber: "#C88A16"
typography:
  industrial_warehouse_wordmark_wall_sector_headers_climb_names_and_primary_ctas: { family: "Space Grotesk", weights: [500, 600, 700] }
  route_beta_notes_gear_rental_specs_reset_notices_and_helper_text: { family: "Inter", weights: [400, 500, 600] }
  v0_v10_grade_stamps_wall_overhang_degrees_problem_ids_eu_shoe_sizes_session_points_and_qr_pass_codes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Precision 4px tactical grid inside the 390px mobile viewport: 16px side gutters, 10px–12px card stacking, 14px card inner padding, crisp 1.5px structural borders (`#1D1B18/14`), and >=44px touch targets on every V-grade pill, wall sector polygon, Flash/Send tick button, EU shoe size tile, and bottom nav item. On desktop (>640px), balanced 36px viewport padding centering a 410px synchronized climbing telemetry rail and a 390px minimalist architectural mobile viewport shell separated by 52px."
radius: "14px on industrial route cards, SVG floorplan panel, and check-in QR pass, 10px on EU shoe size grid tiles and V-grade stamps, 9999px on hold-color filter pills and Flash/Send status badges, 20px top radius on the custom climb log drawer, and 34px crisp outer corner radius on the desktop architectural mobile shell."
---

# Bouldering Climbing Gym Pass Mini-App — Design System

## Overview
Build [BRAND], a mobile-first indoor bouldering gym day-pass, interactive wall-sector route-reset map, personal V0–V10 Flash/Send logbook, and climbing gear rental mini-app for [GYM_HALL], set by head route-setter [HEAD_SETTER], with [DAY_PASS] entry passes and [SHOE_RENTAL] climbing shoe rentals. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it pairs a clean minimalist architectural mobile viewport shell with a synchronized tactical gym telemetry rail. Sector filters, V-grade Flash/Send ticks, attempt counts, custom beta notes, shoe/chalk rental bookings, and check-in pass vouchers all persist in localStorage with zero external network calls.

- Audience: Indoor boulderers tracking V-grade sends and fresh route resets, independent climbing gyms digitizing passes and gear rentals, and fans of industrial warm-paper tactical UI.
- Tone: Industrial warehouse utility, tactical field-logbook clarity, chalky warm-paper tactility, crisp stenciled coordinates, punchy climbing-hold color coding.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Chalk Paper** `#F4EFE6` — Primary warm-paper mobile canvas and tactile warehouse field-notebook studio backdrop
- **Plywood Sand Card** `#FBF8F2` — Elevated route tickets, floorplan frame, gear rental tiles, and check-in card with crisp industrial borders
- **Iron Charcoal Ink** `#1D1B18` — Primary technical headings, V-grade badges, sector grid codes, and WCAG AAA body text
- **Gravel Slate** `#625C53` — Secondary wall angle degrees, hold texture tags, setter credits, and inactive navigation labels
- **Blaze Hold Orange** `#E8541E` — Signature vivid climbing-hold primary accent for Fresh Set badges, Flash bolts, active wall highlights, and main CTAs
- **Pine Slab Green** `#1F7A4D` — V0–V3 beginner hold band, confirmed Send stamps, quiet gym floor indicator, and active waiver badge
- **Cobalt Cave Blue** `#2457C5` — V4–V6 intermediate hold band, selected climbing shoe size chips, and active pass accents
- **Ochre Tape Amber** `#C88A16` — V7–V10 high-grade hold tags, active Project bookmarks, and upcoming wall reset indicators

## Typography
- **Industrial warehouse wordmark, wall sector headers, climb names, and primary CTAs** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Route beta notes, gear rental specs, reset notices, and helper text** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **V0–V10 grade stamps, wall overhang degrees, problem IDs, EU shoe sizes, session points, and QR pass codes** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Precision 4px tactical grid inside the 390px mobile viewport: 16px side gutters, 10px–12px card stacking, 14px card inner padding, crisp 1.5px structural borders (`#1D1B18/14`), and >=44px touch targets on every V-grade pill, wall sector polygon, Flash/Send tick button, EU shoe size tile, and bottom nav item. On desktop (>640px), balanced 36px viewport padding centering a 410px synchronized climbing telemetry rail and a 390px minimalist architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn industrial vector SVG graphics and Lucide icons with zero external image fetches. Includes a geometric climbing-hold grid emblem for [BRAND], an interactive top-down 5-sector SVG bouldering warehouse floorplan with crash-pad hatching, wall overhang angle labels, and Fresh Set markers, polygonal climbing-hold swatches per boulder problem, a live horizontal SVG V0–V10 Send-Log Pyramid chart, and a deterministic tactical SVG check-in QR pass with corner registration marks.

## Shapes
- Border radius: 14px on industrial route cards, SVG floorplan panel, and check-in QR pass, 10px on EU shoe size grid tiles and V-grade stamps, 9999px on hold-color filter pills and Flash/Send status badges, 20px top radius on the custom climb log drawer, and 34px crisp outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with 58px sticky warm-paper top bar, independently scrollable view area, and 68px fixed bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 fitting cleanly inside 1440x900.)
- Sticky Warehouse Top Bar & Floor Capacity Strip (58px sticky header (bg-[#F4EFE6]/92 backdrop-blur-md border-b border-[#1D1B18]/12) with zero text wrap at 390px.)
- Interactive Wall Sector Map & V0–V10 Route Explorer (#/walls) (Horizontal V-grade filter strip, 215px interactive clickable SVG sector floorplan with legend, and 10px-spaced tactical route cards with bold JetBrains Mono V-grade badges.)
- Personal V-Grade Send-Log & Pyramid Chart (#/log) (4-column mono KPI strip, 175px SVG horizontal V-grade pyramid card, '+ Log Climb' drawer trigger, and crisp bordered ticked-climb notebook rows.)
- Day-Pass Builder & Climbing Shoe / Chalk Rental Add-Ons (#/gear) (Pass tier selector cards, interactive shoe toggle with 5-column EU size grid, stacked rental add-on cards, and crisp dashed-rule receipt checkout panel.)
- Check-In QR Pass, Floor Capacity & Reset Rotation (#/pass) (Tactical QR pass card with registration corner marks, horizontal segmented capacity meter card, 4-row weekday reset table, and subtle credit footer.)

## Do's and Don'ts
- Don't: Do NOT use any real climbing gym chains, climbing shoe brands, commercial chalk brands, or real hold-shaping manufacturers; keep every gym, route-setter, climb name, and piece of gear 100% fictional.
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, side buttons, or hardware brand logo on the desktop showcase shell; use a clean minimalist architectural viewport container on desktop and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like 'Set Yesterday', 'Mon / Wed / Fri', 'Peak in 2h').
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any plywood wall polygon on the top-down SVG floorplan snaps its Blaze Hold Orange outline and corner coordinate reticle over 180ms cubic-bezier(0.22, 1, 0.36, 1) while filtering the route cards cleanly.
- Ticking a climb as Flash or Send triggers a crisp 160ms mechanical stamp bounce on the badge and smoothly increments the session points counter.
- Opening #/log smoothly grows each V0–V10 horizontal bar on the SVG grade pyramid chart over 240ms to match current ticked climbs.
- Toggling EU shoe size and chalk rental add-ons glides the itemized receipt total cleanly over 180ms.
- All transitions, map highlights, and live floor-capacity pulses honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn industrial vector SVG graphics and Lucide icons with zero external image fetches. Includes a geometric climbing-hold grid emblem for [BRAND], an interactive top-down 5-sector SVG bouldering warehouse floorplan with crash-pad hatching, wall overhang angle labels, and Fresh Set markers, polygonal climbing-hold swatches per boulder problem, a live horizontal SVG V0–V10 Send-Log Pyramid chart, and a deterministic tactical SVG check-in QR pass with corner registration marks.

## Tone
Industrial warehouse utility, tactical field-logbook clarity, chalky warm-paper tactility, crisp stenciled coordinates, punchy climbing-hold color coding.

---
— Prompt by VibeFather · https://vibefather.ai/t/bouldering-climbing-gym-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
