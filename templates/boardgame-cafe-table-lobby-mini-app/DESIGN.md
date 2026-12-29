---
name: "Boardgame Cafe Table Lobby Mini-App"
rounded: "full"
colors:
  warm_linen_parchment: "#F6EFE4"
  tactile_ivory_cardstock: "#FFFDF9"
  oakwood_border_hairline: "#DFD1BE"
  espresso_walnut_ink: "#241B15"
  toasted_umber_slate: "#6B5A4C"
  baize_forest_green: "#1D5C47"
  terracotta_die_vermilion: "#C85032"
  brass_ochre_accent: "#C58928"
typography:
  editorial_display_headings_game_titles_and_booth_names: { family: "Fraunces", weights: [500, 600, 700] }
  ui_copy_filter_chips_descriptions_and_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  booth_timer_countdown_shelf_coordinates_seat_ratios_and_menu_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Warm, tactile 4px spacing system inside the 390px mobile shell: 16px screen horizontal gutters, 12px card stacking rhythm, 14px card internal padding, tactile 2px bottom shadow depth on pressable cards, and >=44px tap targets on every seat toggle, filter chip, stepper, and tab item. On desktop (>640px), generous 40px viewport padding aligning a 410px editorial rail and 390px framed mobile shell separated by 52px."
radius: "18px on tactile cardstock cards and booth panels, 12px on geometric game box badges and filter chips, 9999px on seat status pills and the floating snack-to-table pill, 24px top corners on slide-up drawers, and 36px clean outer radius on the desktop showcase shell."
---

# Boardgame Cafe Table Lobby Mini-App — Design System

## Overview
Build [BRAND], a mobile-first tabletop boardgame lounge room booking, open-player group finder, and digital shelf library mini-app located in [NEIGHBORHOOD] ([OPEN_HOURS], [TABLE_RATE]) with an active session console for [ACTIVE_BOOTH]. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean framed interactive mobile showcase beside a synchronized architectural control rail. Key workflows include a filterable fictional boardgame catalog (by player count, play time, and weight), interactive open-table join cards and a host-a-table sheet, a live private booth timer with tactile dice roller and room booking switcher, and a persistent floating snack-to-table order pill — all backed by localStorage with zero external network calls.

- Audience: Boardgame cafe owners, tabletop hobbyists looking for open seats, friend groups booking private game booths, and hospitality designers prototyping warm tactile mobile apps.
- Tone: Warm, tactile, editorial, welcoming, and craft-focused like a lovingly curated wooden tabletop parlor.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Parchment** `#F6EFE4` — Primary warm humanist background for the mobile canvas and ambient desktop stage
- **Tactile Ivory Cardstock** `#FFFDF9` — Elevated game cards, open table tickets, and drawers with tactile 1px/2px oak bottom-edge depth
- **Oakwood Border Hairline** `#DFD1BE` — Crisp tactile card edges, pressed-paper dividers, and architectural frame outline
- **Espresso Walnut Ink** `#241B15` — Primary serif headlines, game titles, booth timer numerals, and high-contrast body copy
- **Toasted Umber Slate** `#6B5A4C` — Secondary metadata, shelf codes, host bios, and inactive tab labels
- **Baize Forest Green** `#1D5C47` — Primary gaming-table accent for active tabs, 'Claim Seat' CTAs, active booth card, and confirmed states
- **Terracotta Die Vermilion** `#C85032` — Secondary editorial accent for open seat badges, floating snack-to-table pill, and host-a-table actions
- **Brass Ochre Accent** `#C58928` — Warm amber highlight for weight pips, booth countdown progress arc, and Game Guru call badge

## Typography
- **Editorial display headings, game titles, and booth names** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI copy, filter chips, descriptions, and buttons** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Booth timer countdown, shelf coordinates, seat ratios, and menu prices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Warm, tactile 4px spacing system inside the 390px mobile shell: 16px screen horizontal gutters, 12px card stacking rhythm, 14px card internal padding, tactile 2px bottom shadow depth on pressable cards, and >=44px tap targets on every seat toggle, filter chip, stepper, and tab item. On desktop (>640px), generous 40px viewport padding aligning a 410px editorial rail and 390px framed mobile shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn editorial vector artwork and Lucide iconography with zero external image requests. Includes a bespoke carved-oak die SVG emblem for [BRAND], 8 distinct geometric tabletop box-cover badges (each with its own mid-century editorial motif, color block, and title seal), wooden meeple seat pip icons, a circular brass-and-baize booth session gauge, an interactive 6-face SVG tabletop die, and minimalist cafe cup/pretzel vector medallions.

## Shapes
- Border radius: 18px on tactile cardstock cards and booth panels, 12px on geometric game box badges and filter chips, 9999px on seat status pills and the floating snack-to-table pill, 24px top corners on slide-up drawers, and 36px clean outer radius on the desktop showcase shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Editorial Showcase (Mobile <=640px: full-viewport flex column with sticky 58px warm linen top bar, independently scrollable main body, floating snack-to-table pill when applicable, and fixed 68px tactile bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Lounge Header Capsule & Live Booth Status Strip (Sticky warm frosted parchment bar (bg-[#F6EFE4]/90 backdrop-blur-md border-b border-[#DFD1BE]) with right-aligned booth timer pill in Baize Forest Green.)
- Open-Player Table Lobby & Host-a-Table Sheet (#/lobby) (Compact filter chip rail + '+ Host Table' terracotta pill at top, followed by single-column tactile cardstock lobby cards with 2px warm bottom edge shadow and ample whitespace.)
- Filterable Digital Game Library (#/library) (Sticky filter header above a crisp 1-column horizontal-media editorial list (68x68 SVG box art on left, metadata and tactile action on right) for fast scannability on 390px screens.)
- Private Booth Timer, Dice Roller & Room Switcher (#/booth) (Top deep baize timer hero card with brass stroke arc, followed by compact 2-column action strip (Dice Roller + Borrowed Games count) and warm cardstock room booking cards.)
- Card-Safe Snack Menu & Floating Snack-to-Table Pill (#/snacks) (Clean 2-column or full-width menu rows with crisp tabular prices; floating pill sits 12px above the 68px bottom tab bar with compact capsule padding and zero overflow.)

## Do's and Don'ts
- Don't: Do NOT include any real published boardgame titles, commercial game publishers, cafe chains, or third-party super-app brand names; keep every game title, host, lounge, and street 100% fictional.
- Don't: Do NOT make any external network requests, CDN font loads, remote image fetches, or live backend API calls; bundle all fonts and SVG artwork locally and persist state in localStorage.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or hardware brand mark on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the interface (use relative labels like 'Tonight', 'Evening 18:00', '01:42:18 left', '45 min play').
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Pressing tactile cards or seat-claim buttons delivers a crisp physical 1px translateY detent with border-shadow compression in 140ms.
- Claiming an open seat fills the wooden meeple SVG pip in Baize Forest Green with a subtle 220ms scale bounce and soft synthesized wooden click.
- Rolling the first-player die inside the Booth tab tumbles the SVG pip face smoothly over 480ms with subtle Web Audio wooden rattle clicks.
- The floating Snack-to-Table order pill expands upward into the Tray Sheet in 240ms cubic-bezier(0.22, 1, 0.36, 1) with warm backdrop tint.
- All motion respects prefers-reduced-motion: reduce with crisp instant state transitions.

## Imagery
100% custom code-drawn editorial vector artwork and Lucide iconography with zero external image requests. Includes a bespoke carved-oak die SVG emblem for [BRAND], 8 distinct geometric tabletop box-cover badges (each with its own mid-century editorial motif, color block, and title seal), wooden meeple seat pip icons, a circular brass-and-baize booth session gauge, an interactive 6-face SVG tabletop die, and minimalist cafe cup/pretzel vector medallions.

## Tone
Warm, tactile, editorial, welcoming, and craft-focused like a lovingly curated wooden tabletop parlor.

---
— Prompt by VibeFather · https://vibefather.ai/t/boardgame-cafe-table-lobby-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
