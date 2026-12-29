---
name: "New Year Conference Kickoff Event Site"
rounded: "none"
colors:
  inkwell_obsidian: "#090A0D"
  carbon_gallery: "#12141A"
  graphite_rule: "#232732"
  editorial_bone: "#F5F2EB"
  ash_pewter: "#98A0AE"
  signal_vermilion: "#E84C3D"
  champagne_brass: "#DFC085"
  electric_cobalt: "#4D8DFF"
  mint_telemetry: "#34D399"
  amethyst_violet: "#A78BFA"
typography:
  editorial_display_headlines_monumental_summit_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_navigation_agenda_titles_speaker_bios_pass_calculator: { family: "Instrument Sans", weights: [400, 500, 600, 700] }
  live_countdown_clock_time_slots_room_coordinates_pricing_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Strict 12-column Swiss editorial grid inside a 1320px max-width container with 96px–120px desktop section rhythm (56px–72px on mobile), hairline 1px section separators, asymmetric 5/7 and 7/5 content splits, and generous breathing room around visual plates, floorplan blueprints, and pricing tables. Zero horizontal overflow at 1440x900 desktop or 390x844 mobile."
radius: "Sharp editorial Swiss precision: 2px–4px micro-radius on architectural cards, drawers, floorplan frames, and buttons; 9999px pills reserved strictly for track chips, live countdown status dots, and custom range slider thumbs."
---

# New Year Conference Kickoff Event Site — Design System

## Overview
Build a flagship annual industry New Year Kickoff Summit and executive conference website for [BRAND], hosted at [VENUE_NAME] in [CITY]. Styled in high-contrast editorial dark Swiss architecture with inkwell-obsidian surfaces, bone-white serif typography, signal-vermilion highlights, and champagne-brass executive accents, the site includes a kinetic architectural elevation hero with a live dynamic opening-keynote countdown calculated from new Date(), a filterable Day 1 & Day 2 multi-track agenda builder (AI Engineering, Product Design, Growth, Leadership) with persistent My Schedule bookmarking in localStorage, a speaker spotlight grid featuring bespoke Swiss-editorial geometric duotone portrait plates and slide-over session drawers, an interactive Early-Bird / Executive / Team Group Pass price calculator with automatic volume tiers and cost-breakdown visual, and an interactive architectural SVG venue hall floorplan. All data is centralized in a single src/content.ts file, with zero hardcoded calendar years or fixed calendar dates.

- Audience: Conference organizers, developer-relations teams, executive communities, and industry associations launching an annual kickoff summit or multi-track leadership conference.
- Tone: Authoritative, architectural, editorial, crisp, and curated — feels like a flagship Zurich or Tokyo design-and-engineering symposium rather than a generic corporate event landing page.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Inkwell Obsidian** `#090A0D` — Primary full-bleed dark editorial page background and header backdrop.
- **Carbon Gallery** `#12141A` — Swiss bento modules, agenda session rows, speaker cards, floorplan console, and pass calculator panels.
- **Graphite Rule** `#232732` — Crisp 1px editorial structural rules, Swiss column dividers, and architectural blueprint gridlines.
- **Editorial Bone** `#F5F2EB` — Monumental serif headings, display figures, and high-contrast primary body text.
- **Ash Pewter** `#98A0AE` — Secondary speaker credentials, session metadata, axis notes, and muted architectural captions.
- **Signal Vermilion** `#E84C3D` — Iconic Swiss editorial primary accent for live keynote countdown beacons, primary registration CTAs, active nav highlights, and selected floorplan halls.
- **Champagne Brass** `#DFC085` — Executive prestige accent for Keynote badges, Leadership track tags, VIP Executive Pass framing, and architectural light cues.
- **Electric Cobalt** `#4D8DFF` — AI Engineering track badge, technical floorplan routing arrows, and interactive filter focus.
- **Mint Telemetry** `#34D399` — Growth track badge, saved-schedule confirmation states, and automatic team volume savings highlights.
- **Amethyst Violet** `#A78BFA` — Product Design track badge and Design Atelier floorplan room marker.

## Typography
- **Editorial display headlines & monumental summit titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI navigation, agenda titles, speaker bios & pass calculator** — Instrument Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live countdown clock, time slots, room coordinates & pricing telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 12-column Swiss editorial grid inside a 1320px max-width container with 96px–120px desktop section rhythm (56px–72px on mobile), hairline 1px section separators, asymmetric 5/7 and 7/5 content splits, and generous breathing room around visual plates, floorplan blueprints, and pricing tables. Zero horizontal overflow at 1440x900 desktop or 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn museum-grade Swiss-editorial architectural SVG & Canvas art: dramatic isometric dark pavilion elevation with champagne and vermilion acoustic light beams in the hero, 5 distinct modernist Zurich-poster duotone halftone & contour geometric speaker portrait plates (never plain initials circles), a full interactive architectural CAD floorplan blueprint of [VENUE_NAME], and live pricing breakdown graphics. Zero external raster photos or remote URLs.

## Shapes
- Border radius: Sharp editorial Swiss precision: 2px–4px micro-radius on architectural cards, drawers, floorplan frames, and buttons; 9999px pills reserved strictly for track chips, live countdown status dots, and custom range slider thumbs. (token: `none`)

## Components
- Sticky Editorial Header & My Schedule Trigger (Full-width sticky header aligned to 1320px max-width inner grid with 24px horizontal padding.)
- Architectural Hero & Live Opening Keynote Countdown (Full-bleed visual hero (min-height 680px on desktop, naturally stacked on 390px mobile) with 12-column asymmetric split above the 4-column hairline stat ribbon. Immediately visible on first paint with zero hidden clip-path.)
- Multi-Track Filterable Agenda Builder & My Schedule Drawer (Full-width Swiss editorial schedule list inside 1320px container: sticky filter toolbar above crisp 1px hairline-divided horizontal session rows that adapt cleanly to vertical stacked cards on 390px mobile.)
- Speaker Spotlight Grid & Slide-Over Session Drawer (Asymmetric 12-column editorial feature card on top (5 columns SVG portrait plate / 7 columns editorial metadata & keynote preview) followed by a crisp 4-column grid with 3:4 portrait plate frames and hairline borders.)
- Interactive Architectural Venue Hall Floorplan (7/5 Swiss architectural split on desktop (>=1024px) stacking cleanly to full-width interactive SVG blueprint over room inspector on mobile.)
- Interactive Pass Pricing Calculator (Early-Bird / Executive / Team Group) (7/5 Swiss configurator-to-summary split with 1px structural borders and tabular right-aligned currency columns.)

## Do's and Don'ts
- Don't: Never hardcode any four-digit calendar year or fixed calendar month-and-day date anywhere in headlines, countdown targets, agenda headers, ticket deadlines, FAQs, or footer copy; compute the live opening-keynote countdown purely from new Date() and label summit days strictly as Day 1 and Day 2.
- Don't: Never reference any real conferences, real public figures, third-party sponsor logos, or stock photo URLs.
- Don't: Never hotlink remote images or load fonts, icons, or scripts from external CDNs (no fonts.googleapis.com, unpkg, or jsdelivr); draw all architectural and speaker plate artwork in code and self-host Fontsource fonts.
- Don't: Never use plain flat initials circles for speaker cards; craft distinctive high-detail Swiss-editorial geometric duotone halftone & contour SVG portrait plates (PLATE 01–05).
- Don't: Never add a backend, payment gateway, API calls, or remote form submissions; persist My Schedule bookmarks and Pass Calculator selections strictly in localStorage with local reservation summary modals.
- Don't: Never ship source maps or copy src/ into dist/; configure Vite with base: './' and build.sourcemap: false.
- Don't: Never hide page sections with clip-path or opacity: 0 waiting for an IntersectionObserver trigger; all sections must be visible by default and respect prefers-reduced-motion.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile, and never mention VibeFather inside site copy except in the optional [CREDIT] footer link.

## Motion
- Hero architectural elevation & countdown pulse: subtle low-amplitude volumetric light-beam sweep across the SVG pavilion wireframe paired with a 1.6s vermilion live beacon pulse and crisp 1000ms tabular countdown ticks (static under prefers-reduced-motion).
- Slide-over drawers (Speaker Session Drawer & My Schedule Drawer): smooth 260ms cubic-bezier(0.22, 1, 0.36, 1) right-edge translate with subtle obsidian backdrop blur.
- Interactive floorplan illumination: 200ms SVG fill/stroke highlight in #E84C3D and #DFC085 plus animated dashed walking route from the Main Rotunda when selecting any of the 6 architectural halls.
- Pass calculator reactivity: live animated SVG cost breakdown bar and tabular price/savings updates whenever tier, seat count, or add-on switches change.

## Imagery
100% code-drawn museum-grade Swiss-editorial architectural SVG & Canvas art: dramatic isometric dark pavilion elevation with champagne and vermilion acoustic light beams in the hero, 5 distinct modernist Zurich-poster duotone halftone & contour geometric speaker portrait plates (never plain initials circles), a full interactive architectural CAD floorplan blueprint of [VENUE_NAME], and live pricing breakdown graphics. Zero external raster photos or remote URLs.

## Tone
Authoritative, architectural, editorial, crisp, and curated — feels like a flagship Zurich or Tokyo design-and-engineering symposium rather than a generic corporate event landing page.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-conference-kickoff-event-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
