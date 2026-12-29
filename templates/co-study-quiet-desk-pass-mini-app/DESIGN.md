---
name: "Co-Study Quiet Desk Pass Mini-App"
rounded: "full"
colors:
  warm_rag_paper: "#F7F3EB"
  studio_alabaster: "#FFFDF9"
  warm_linen_tint: "#EFE9DD"
  deep_walnut_ink: "#231F1B"
  muted_stone: "#6B645B"
  quiet_forest_sage: "#2F6B54"
  warm_terracotta_ochre: "#C46238"
  fine_paper_rule: "#DFD7C8"
typography:
  editorial_display: { family: "Fraunces", weights: [500, 600, 700] }
  ui_body_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  seat_codes_timers_pins: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "On mobile (<=640px), edge-to-edge full viewport width with 16px horizontal padding, 12px card rhythm, sticky 56px top bar, and fixed 68px 4-tab bottom navigation bar with >=44px touch targets. On desktop (>640px), centered max-w-[1120px] showcase grid placing a 390px x 790px framed mobile app canvas beside a 420px synchronized study-space overview rail separated by a 40px gap."
radius: "Clean architectural radii: 28px outer mobile showcase frame on desktop (zero notch/bezel), 18px pass and floorplan cards, 12px amenity chips and bottom sheet controls, 9999px status pills, and 8px floorplan desk blocks."
---

# Co-Study Quiet Desk Pass Mini-App — Design System

## Overview
Build [BRAND], a mobile-first 24-hour quiet self-study cabin and focus desk reservation mini-app for [MEMBER_NAME] at [BRANCH_NAME] ([QUIET_HOURS], pricing in [CURRENCY_SYMBOL]). On viewports <=640px it renders 100% edge-to-edge as a native mobile mini-app with zero outer frame; on desktop (>640px) it presents a clean architectural framed mobile showcase (zero commercial phone bezel, notch, or hardware side buttons) alongside a synchronized live study-space overview rail. Core workflows include an interactive architectural SVG quiet-zone floorplan map with window, 100W USB-C power, and 4K monitor filter badges plus instant desk booking, tactile hourly and night-owl pass cards, a deterministic code-drawn SVG QR door unlock pass with live Pomodoro focus timer, and a masked-to-revealed 4-digit personal locker PIN manager — all persisted locally in localStorage with zero backend calls and zero calendar dates.

- Audience: Graduate students, remote deep-workers, exam candidates, independent researchers, and operators of 24-hour quiet study rooms or calm workspace booking apps.
- Tone: Serene library minimalism and tactile warm-paper craft: architectural clarity, unhurried editorial serif warmth, crisp tabular precision, zero visual noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Rag Paper** `#F7F3EB` — Primary mobile app canvas and calm reading-room background.
- **Studio Alabaster** `#FFFDF9` — Elevated desk detail sheets, pass cards, QR card, and architectural floorplan surface.
- **Warm Linen Tint** `#EFE9DD` — Desktop showcase ambient backdrop, pill tracks, occupied seat fill, and floorplan architectural corridors.
- **Deep Walnut Ink** `#231F1B` — Primary serif titles, seat codes, PIN digits, and high-contrast body text (WCAG AAA on paper).
- **Muted Stone** `#6B645B` — Secondary metadata, quiet-zone labels, amenity captions, and inactive bottom-tab icons.
- **Quiet Forest Sage** `#2F6B54` — Available floorplan desks, primary reservation CTA buttons, active check-in badge, and door-unlocked confirmation.
- **Warm Terracotta Ochre** `#C46238` — Selected desk outline, Night-Owl pass badge, window-light accent indicator, and locker PIN reveal highlight.
- **Fine Paper Rule** `#DFD7C8` — 1px hairline borders, architectural floorplan partition lines, ticket perforation dashes, and card dividers.

## Typography
- **Editorial Display** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI Body & Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Seat Codes, Timers & PINs** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: On mobile (<=640px), edge-to-edge full viewport width with 16px horizontal padding, 12px card rhythm, sticky 56px top bar, and fixed 68px 4-tab bottom navigation bar with >=44px touch targets. On desktop (>640px), centered max-w-[1120px] showcase grid placing a 390px x 790px framed mobile app canvas beside a 420px synchronized study-space overview rail separated by a 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp vector code-drawn visuals on warm paper surfaces: an architectural top-down SVG floorplan showing north sunlight windows, acoustic wood partitions, numbered desks with live availability and amenity dots, ticket-notched study pass cards, and a deterministic high-contrast SVG QR code matrix. Zero external photographs or network assets.

## Shapes
- Border radius: Clean architectural radii: 28px outer mobile showcase frame on desktop (zero notch/bezel), 18px pass and floorplan cards, 12px amenity chips and bottom sheet controls, 9999px status pills, and 8px floorplan desk blocks. (token: `full`)

## Components
- Desktop Architectural Showcase Shell & Live Overview Rail (Hidden on <=640px (app takes full width); two-column flex/grid centered on >640px with 390px interactive viewport left and 420px live overview rail right, zero horizontal overflow at 1440x900 and 390x844.)
- Sticky Studio Header & Branch Switcher (Single-row sticky bar with hairline #DFD7C8 bottom border and >=44px touch target for the branch switcher.)
- Zone & Amenity Filter Strip (Two-tier compact pill bar with horizontal scroll snap and crisp sage active state (#2F6B54 fill with alabaster text).)
- Interactive Architectural SVG Quiet-Zone Floorplan (Full-width responsive SVG canvas (aspect 10:8) with generous hit areas, architectural dimension ticks, and hairline zone dividers.)
- Selected Desk Card & Tactile Reservation Sheet (Elevated alabaster card with 18px radius, crisp #DFD7C8 border, 4-button segmented duration grid, and 48px primary CTA above the fixed 4-tab bottom navigation bar.)
- Fixed 4-Tab Mobile Bottom Navigation Bar (4-column equal grid, 68px height, frosted warm-paper backdrop with 1px top border and sage active indicator.)

## Do's and Don'ts
- Don't: Do not draw any commercial smartphone hardware bezel, notch, Dynamic Island, status-bar fake carrier signal, or physical side buttons around the desktop showcase frame.
- Don't: Do not display any calendar years or dates (such as 2024, 2025, 2026, 2027, or month/day timestamps) anywhere in the interface, sample data, or receipts — use relative durations, clock times (e.g. 22:00–07:00), and session counts only.
- Don't: Do not mention any real co-working spaces, study-room chains, hardware brands, or third-party trademarks.
- Don't: Do not load any external CDN fonts, scripts, icons, QR image APIs, map tiles, or analytics (no fonts.googleapis.com, unpkg, or jsdelivr URLs anywhere in code or comments).
- Don't: Do not include any backend code, external API fetches, or source maps in the production build (`build.sourcemap: false`, `base: './'`).
- Don't: Do not auto-play Web Audio on page load; ambient study sound must stay muted until the user explicitly clicks the sound toggle.
- Don't: Do not clip sections with `clip-path: inset(...)` or hide initial content behind scroll reveals; every screen must render inhabited and immediately visible at 1440x900 desktop and 390x844 mobile with zero horizontal overflow and zero console errors.
- Don't: Do not mention VibeFather inside the app UI except for the optional [CREDIT] footer link.

## Motion
- 180ms cubic-bezier(0.22, 1, 0.36, 1) desk selection scale ring and bottom-sheet content crossfade when switching seats on the floorplan.
- Smooth 220ms ease-out slide-up for the reserve desk confirmation drawer and locker reassignment selector.
- Subtle 2.4s vertical scan shimmer line across the code-drawn SVG QR code when the door pass is active, paused cleanly under prefers-reduced-motion.
- Crisp 150ms tactile spring press detent (scale 0.98) on primary Reserve, Unlock Door, and Reveal PIN buttons.
- All motion respects prefers-reduced-motion: reduce with instant opacity and state transitions.

## Imagery
100% crisp vector code-drawn visuals on warm paper surfaces: an architectural top-down SVG floorplan showing north sunlight windows, acoustic wood partitions, numbered desks with live availability and amenity dots, ticket-notched study pass cards, and a deterministic high-contrast SVG QR code matrix. Zero external photographs or network assets.

## Tone
Serene library minimalism and tactile warm-paper craft: architectural clarity, unhurried editorial serif warmth, crisp tabular precision, zero visual noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/co-study-quiet-desk-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
