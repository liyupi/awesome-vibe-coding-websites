---
name: "New Year Bingo Resolution Card Studio"
rounded: "full"
colors:
  cotton_ivory_paper: "#F7F1E3"
  warm_linen_desk: "#EAE0CA"
  lacquered_crimson: "#B8292F"
  burnished_gold_foil: "#C9972E"
  espresso_letterpress_ink: "#1F1715"
  warm_umber_muted: "#6B584E"
  obsidian_champagne_card: "#121016"
  sage_linen_card: "#EAF0E4"
  gilded_foil_claret: "#380F17"
typography:
  display_masthead_b_i_n_g_o_rail_and_celebration_banners: { family: "Fraunces", weights: [500, 700, 800] }
  bingo_square_goals_inspector_labels_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  cell_coordinates_a1_e5_completion_counts_and_export_dimensions: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Sticky 64px top studio header; desktop 1440px split workspace with a generous centered poster stage (flex-1, 28px-36px drafting-desk padding) beside a 400px right studio inspector panel with 16px internal padding and 12px section gaps; mobile 390px single-column flow showing compact 56px top bar, immediate full-width interactive 5x5 card (12px outer padding, tight 4px cell gutters so all 25 squares stay crisp and tappable without overflow), and tabbed controls below."
radius: "4px crisp pressed-paper corners on the Bingo poster sheet, 2px inner double-rule hairline borders, 14px rounded studio inspector panels, 10px tactile preset cards and buttons, and 9999px pills for wax seals, mode switchers, and progress badges."
---

# New Year Bingo Resolution Card Studio — Design System

## Overview
Build [BRAND], a tactile, shareable 5x5 New Year Resolution Bingo Card Studio that opens directly into a high-craft interactive letterpress poster workbench. Visitors can edit any of the 25 squares inline, load one of 4 curated starter decks (Founder, Creative, Wellness, Explorer), switch between 4 luxury editorial stationery skins (Warm Ivory & Crimson, Obsidian Champagne, Sage Linen, Gilded Foil) and 2 stamp finishes (Wax Seal, Letterpress Ink), stamp completed goals with tactile spring-physics wax/ink seals, trigger automatic 12-line BINGO detection with golden sparkler canvas fireworks and procedural Web Audio chimes, copy a self-contained #wish= shareable URL hash, persist edits in localStorage, print cleanly via @media print, and export crisp offline 2x PNG social posters in 3:4 (1800x2400) and 9:16 (1440x2560) aspect ratios. Keep every string evergreen with zero hardcoded calendar years or dates.

- Audience: Creators, founders, designers, friends, and social communities who love crafting shareable New Year intention grids and visual goal posters.
- Tone: Warm, festive, tactile letterpress stationery — joyful and playful without clutter, balancing heirloom print typography with crisp studio utility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cotton Ivory Paper** `#F7F1E3` — Primary tactile paper surface of the Bingo poster in the default Warm Ivory & Crimson skin
- **Warm Linen Desk** `#EAE0CA` — Drafting-table backdrop framing the live poster stage and studio workspace
- **Lacquered Crimson** `#B8292F` — Bold festive hero masthead banner, embossed wax seal stamps, BINGO badges, and primary Export CTA
- **Burnished Gold Foil** `#C9972E` — Double-rule letterpress border, corner starburst filigree, wax seal foil rim, and winning line ribbons
- **Espresso Letterpress Ink** `#1F1715` — High-contrast headlines, square text, and studio controls exceeding WCAG AA contrast on warm paper
- **Warm Umber Muted** `#6B584E` — Grid coordinate indices, character counters, and understated studio metadata labels
- **Obsidian Champagne Card** `#121016` — Obsidian Champagne alternate luxury skin card surface paired with #E6C27A champagne gold foil and #D94848 garnet seals
- **Sage Linen Card** `#EAF0E4` — Sage Linen alternate botanical skin card surface paired with #1B3429 pine ink, #C84B31 terracotta seals, and #B88A38 antique brass
- **Gilded Foil Claret** `#380F17` — Gilded Foil alternate luxury skin card surface paired with #F0CA74 embossed metallic gold, #FCEFDA blush parchment ink, and #D63344 ruby seals

## Typography
- **Display masthead, B-I-N-G-O rail, and celebration banners** — Fraunces (OFL), weights 500/700/800. Self-host the font files.
- **Bingo square goals, inspector labels, and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Cell coordinates (A1–E5), completion counts, and export dimensions** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Sticky 64px top studio header; desktop 1440px split workspace with a generous centered poster stage (flex-1, 28px-36px drafting-desk padding) beside a 400px right studio inspector panel with 16px internal padding and 12px section gaps; mobile 390px single-column flow showing compact 56px top bar, immediate full-width interactive 5x5 card (12px outer padding, tight 4px cell gutters so all 25 squares stay crisp and tappable without overflow), and tabbed controls below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn SVG and HTML5 Canvas stationery art: fine procedural SVG fractal-noise cotton paper texture overlaid at low opacity, bespoke geometric corner starburst and lantern-knot filigree ornaments in metallic gold, multi-layered SVG scalloped wax seal emblem with concentric foil ring and pressed center star, optional textured letterpress ink stamp seal, subtle cutting-mat desk grid marks, and live Canvas sparkler fireworks. Zero photographs or external media files.

## Shapes
- Border radius: 4px crisp pressed-paper corners on the Bingo poster sheet, 2px inner double-rule hairline borders, 14px rounded studio inspector panels, 10px tactile preset cards and buttons, and 9999px pills for wax seals, mode switchers, and progress badges. (token: `full`)

## Components
- Sticky Studio Top Bar (Sticky 64px top bar (56px on mobile) spanning 100% width with subtle warm hairline bottom border and frosted paper backdrop. At 390px mobile, keep brand emblem, progress pill, audio toggle, share icon, and export button neatly fitted on one crisp row with >=44px tap targets and zero overflow.)
- Interactive 5x5 Letterpress Bingo Poster Stage (Left main column on desktop (>=1024px, flex-1, min-h-[calc(100vh-64px)], centered vertically and horizontally with comfortable desk margins); full-width primary focal section at the top on mobile (390px) so visitors interact with the Bingo card immediately above the fold without scrolling past menus. Each square maintains balanced square/tall geometry with clamped responsive font sizing (11px–14px desktop, 9.5px–11px mobile) so all 25 goals remain crisp, unwrapped cleanly across 2–4 lines, and never clip.)
- Tactile Studio Inspector Panel (Fixed 400px right studio panel on desktop (>=1024px) styled as a crisp warm-white/parchment studio drawer with thin 1px border, clean section dividers, and sticky Export footer bar. On mobile (<1024px), converts into a clean 4-tab bar with >=44px touch targets directly under the Bingo poster so the page stays compact and effortless.)
- Inline Cell Editor & BINGO Milestone Strip (Compact centered modal / mobile bottom sheet (max-w-sm) with dark warm-charcoal scrim and keyboard focus trap; BINGO milestone strip sits seamlessly beneath the poster within the left stage column.)
- Minimal Colophon Footer & Print Sheet (Full-width 48px slim bar at the bottom of the studio with hairline top border and responsive wrapping on mobile.)

## Do's and Don'ts
- Don't: Never include any hardcoded calendar year (2025, 2026, 2027, 2028, or any four-digit year) or specific calendar date (Jan 1, Dec 31) anywhere in headlines, Bingo goals, starter decks, footers, HTML titles, share payloads, or exported PNG posters.
- Don't: Never mention real commercial brands, trademarks, or third-party stationery companies anywhere in code, copy, or starter decks.
- Don't: Never use a backend, database, server API, analytics script, or third-party CDN (no fonts.googleapis.com, no unpkg, no external MP3/WAV audio files).
- Don't: Never rely on html2canvas or untrusted external images for PNG export; render 2x 3:4 (1800x2400) and 9:16 (1440x2560) posters deterministically on a local HTML5 Canvas after awaiting document.fonts.ready.
- Don't: Never auto-play Web Audio before the first user gesture, and never omit the instant mute/unmute toggle in the top header.
- Don't: Never emit source maps in production (vite.config.ts build.sourcemap: false) or copy src/ into dist/.
- Don't: Never allow horizontal overflow, clipped squares, or tiny unusable tap targets on 390x844 mobile or 1440x900 desktop.
- Don't: Never hide sections with clip-path or opacity: 0 waiting for scroll observers; the full interactive Bingo studio must render crisply on initial paint.
- Don't: Never scatter copy across components; keep all studio copy, variable defaults, 4 theme definitions, and 4 curated 25-goal starter decks in src/content.ts.
- Don't: Never mention VibeFather anywhere in the UI except the optional [CREDIT] footer link.

## Motion
- Wax seal stamp press physics: spring drop from scale 1.48 with -16deg twist to scale 0.94 then resting 1.0 at each cell's deterministic organic angle (-8deg to +8deg) over 280ms using cubic-bezier(0.22, 1.4, 0.36, 1), accompanied by a subtle gold-crimson ring shockwave.
- Stamp peel unstamp: gentle 180ms lift and fade-out with slight upward scale when removing a stamp.
- Deck swap & Shuffle cascade: 25 squares animate in a quick diagonal wave (16ms per cell stagger, 220ms subtle flip/settle) so switching decks feels tactile and alive.
- Automatic 12-line BINGO celebration: winning row/column/diagonal illuminates with a sweeping metallic gold connector ribbon (420ms ease-out), triggers a 60fps HTML5 Canvas golden sparkler fireworks burst (260+ physics particles with gravity, drag, gold/champagne/vermilion trails, and shimmering star sparks over pointer-events-none canvas), and slides in a celebratory BINGO milestone badge.
- Respect prefers-reduced-motion across all CSS animations and the Canvas fireworks engine by switching to crisp instant stamp states and a clean static golden laurel highlight.

## Imagery
100% original code-drawn SVG and HTML5 Canvas stationery art: fine procedural SVG fractal-noise cotton paper texture overlaid at low opacity, bespoke geometric corner starburst and lantern-knot filigree ornaments in metallic gold, multi-layered SVG scalloped wax seal emblem with concentric foil ring and pressed center star, optional textured letterpress ink stamp seal, subtle cutting-mat desk grid marks, and live Canvas sparkler fireworks. Zero photographs or external media files.

## Tone
Warm, festive, tactile letterpress stationery — joyful and playful without clutter, balancing heirloom print typography with crisp studio utility.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-bingo-resolution-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
