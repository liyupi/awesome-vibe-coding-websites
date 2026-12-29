---
name: "Event Speaker Spotlight Card Studio"
rounded: "none"
colors:
  archival_stone_stage: "#F2EFE9"
  drafting_paper_white: "#FFFFFF"
  press_ink_black: "#121316"
  swiss_signal_vermilion: "#E03A1E"
  klein_print_cobalt: "#1647C4"
  brushed_brass_foil: "#D4A13E"
  botanical_press_pine: "#123C2F"
  architectural_hairline: "#D8D2C7"
  graphite_meta: "#525660"
typography:
  display_card_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_body_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  time_slots_coordinates_pixel_dimensions: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Tight drafting-workbench rhythm: 56px top bar, 256px left roster rail, fluid center canvas with 32px stage padding, 344px right inspector with 16px internal padding and 12px control gaps; card internals use strict 24px–48px Swiss baseline modules scaled to viewBox."
radius: "Architectural Swiss crispness: 2px–4px corners on inspector inputs, layout thumbnails, and toolbar pills; 0px sharp print-edge card frame with optional hairline border and subtle 0 20px 50px rgba(18,19,22,0.12) stage elevation."
---

# Event Speaker Spotlight Card Studio — Design System

## Overview
[BRAND] is an offline browser-native conference speaker spotlight and session-schedule card generator styled after Swiss editorial print studios. It pairs a live batch speaker roster, six bespoke card layout archetypes, five tactile ink-and-paper themes, custom illustrated geometric SVG speaker portraits alongside local photo upload and geometric mask framing, four social aspect presets (1:1, 16:9, 4:5, 9:16), a side-by-side contact sheet mode, and real 2x/3x high-DPI PNG plus raw vector SVG export with zero backend.

- Audience: Conference producers, summit marketing leads, developer relations teams, event designers, and meetup organizers who need fast, consistent speaker cards across square, widescreen, portrait, and vertical story channels.
- Tone: Editorial, crisp, Swiss print-shop precision—confident graphic hierarchy, tactile drafting mechanics, zero generic startup fluff or neon clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Stone Stage** `#F2EFE9` — Center drafting canvas backdrop with subtle 24px technical dot grid (#D5CFC4)
- **Drafting Paper White** `#FFFFFF` — Top toolbar, left roster rail, and right inspector panel surfaces
- **Press Ink Black** `#121316` — Primary UI typography, borders on active pills, and Obsidian Ink-Foil card ground
- **Swiss Signal Vermilion** `#E03A1E` — Signature Swiss editorial accent on cards, registration marks, active speaker indicator, and track seals
- **Klein Print Cobalt** `#1647C4` — Secondary bold print accent for Export PNG CTA, Cobalt Blueprint theme, and geometric portrait accents
- **Brushed Brass Foil** `#D4A13E` — Ink-foil rule, badge rim, and keynote star highlight on the Obsidian Ink-Foil dark-press theme
- **Botanical Press Pine** `#123C2F` — Deep archival green card ground for the Forest Linen Press theme
- **Architectural Hairline** `#D8D2C7` — 1px structural dividers across panels and form groups
- **Graphite Meta** `#525660` — Secondary inspector labels, pixel readouts, and helper hints (WCAG AA compliant on white)

## Typography
- **Display & Card Headlines** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Body Copy** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Time Slots, Coordinates & Pixel Dimensions** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight drafting-workbench rhythm: 56px top bar, 256px left roster rail, fluid center canvas with 32px stage padding, 344px right inspector with 16px internal padding and 12px control gaps; card internals use strict 24px–48px Swiss baseline modules scaled to viewBox.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft plus local user upload: six bespoke Bauhaus/Swiss geometric SVG speaker portraits (layered geometric faces, distinct silhouettes, eyeglasses, collars, asymmetric light/shadow color blocks, and architectural backdrops—never generic initials circles), paired with client-side FileReader local photo upload clipped to five crisp geometric SVG masks (Arch, Circle, Cut-Corner Octagon, Swiss Grid Tile, Half-Pill) and optional duotone print tint.

## Shapes
- Border radius: Architectural Swiss crispness: 2px–4px corners on inspector inputs, layout thumbnails, and toolbar pills; 0px sharp print-edge card frame with optional hairline border and subtle 0 20px 50px rgba(18,19,22,0.12) stage elevation. (token: `none`)

## Components
- Top Studio Instrument Bar (Sticky 56px full-width white '#FFFFFF' bar with 1px bottom '#D8D2C7' hairline; flex row with left/center/right alignment on desktop, wrapping cleanly into a compact two-row header on 390px mobile without horizontal overflow.)
- Left Speaker Roster Rail (Batch Management) (Fixed 256px left column on desktop (>= 1024px) with independent vertical scroll and 1px right '#D8D2C7' border; active speaker row displays a 3px Swiss Vermilion '#E03A1E' left bar and soft '#FAF8F4' tint. On mobile (< 1024px), accessible via the bottom workspace tab bar ('Roster' tab).)
- Center Drafting Canvas & Live SVG Artwork Stage (Fluid center viewport (flex-1) centering the proportionally scaled SVG card with generous breathing room so even 9:16 vertical stories and 16:9 widescreen banners fit cleanly inside 1440x900 desktop without clipping; on 390px mobile, renders cleanly at top of screen with automatic fit scaling.)
- Right 3-Tab Studio Inspector (Content · Style & Layout · Portrait) (Fixed 344px right column on desktop (>= 1024px) with sticky tab header and clean scrollable controls; collapses below the live card preview as a clean tabbed editor panel on tablet and 390px mobile.)
- Offline Export Engine & Print Contact Sheet (Bottom 36px slim status bar under the workspace on desktop (clean compact footer on mobile) plus fixed bottom-right toast stack for export confirmations.)

## Do's and Don'ts
- Don't: Do NOT use generic dark purple, violet, neon-magenta, or glowing glassmorphism SaaS gradients anywhere in the workspace or card themes.
- Don't: Do NOT put any calendar years (such as 2024, 2025, 2026) or specific calendar dates on speaker cards, schedules, edition banners, or sample data—use timeless slot labels like 'Day 01 · 09:30 – 10:15 · Hall A' and 'AUTUMN EDITION'.
- Don't: Do NOT use real conference names, real tech companies, real people's names or likenesses, or copyrighted sponsor logos.
- Don't: Do NOT mention VibeFather anywhere inside the app UI, titles, sample cards, or copy (except the optional [CREDIT] footer link when supplied).
- Don't: Do NOT load any external CDN fonts, remote images, external scripts, or placeholder image services; every font and asset must be bundled locally so offline PNG/SVG export works cleanly without canvas tainting.
- Don't: Do NOT use href='./' or bare directory links; use buttons for interactive UI actions and href='#' if an anchor element is used.
- Don't: Do NOT add any backend calls, API endpoints, authentication, or source maps in production (keep vite build.sourcemap: false and base: './').
- Don't: Do NOT render flat initials circles in place of the 6 bespoke illustrated geometric SVG speaker portraits.
- Don't: Do NOT leave PNG or SVG export as a fake toast—both 2x/3x PNG Canvas raster export and vector SVG download must produce real downloadable files offline.
- Don't: Do NOT hide elements permanently with clip-path or opacity:0 waiting for IntersectionObserver; keep all UI visible by default and respect prefers-reduced-motion.

## Motion
- Snappy 160ms cubic-bezier(0.2, 0.8, 0.2, 1) detent transitions on aspect ratio pills, layout thumbnails, and theme swatches
- Smooth stage dimension scaling (240ms) when switching between 1:1, 16:9, 4:5, and 9:16 card ratios
- Subtle slide-up toast confirmation (200ms) displaying exported filename, pixel resolution, and scale multiplier
- Honor prefers-reduced-motion: disable all transition durations and transforms when reduced motion is enabled

## Imagery
100% code-drawn vector craft plus local user upload: six bespoke Bauhaus/Swiss geometric SVG speaker portraits (layered geometric faces, distinct silhouettes, eyeglasses, collars, asymmetric light/shadow color blocks, and architectural backdrops—never generic initials circles), paired with client-side FileReader local photo upload clipped to five crisp geometric SVG masks (Arch, Circle, Cut-Corner Octagon, Swiss Grid Tile, Half-Pill) and optional duotone print tint.

## Tone
Editorial, crisp, Swiss print-shop precision—confident graphic hierarchy, tactile drafting mechanics, zero generic startup fluff or neon clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/event-speaker-spotlight-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
