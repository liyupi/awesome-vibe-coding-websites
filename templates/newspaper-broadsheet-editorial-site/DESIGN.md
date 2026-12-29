---
name: "Newspaper Broadsheet Editorial Site"
rounded: "none"
colors:
  warm_newsprint_paper: "#F3EFE4"
  dense_charcoal_ink: "#151412"
  heritage_crimson: "#991B1B"
  aged_rag_surface: "#EAE3D2"
  press_graphite: "#4A463F"
  hairline_rule: "#C8C0AE"
  archival_sepia_stock: "#EFE6D1"
  crisp_cotton_stock: "#FAF8F2"
typography:
  broadsheet_blackletter_masthead: { family: "UnifrakturMaguntia", weights: [400] }
  authoritative_broadsheet_headlines_drop_caps: { family: "Playfair Display", weights: [400, 600, 700, 800, 900] }
  multi_column_editorial_body_italics: { family: "Newsreader", weights: [400, 500, 600, 700] }
  edition_folio_ledger_tables_classifieds: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Authentic broadsheet print grid inside a max-w-[1320px] page sheet bounded by double outer rules, crisp 20px–24px column gutters split by 1px vertical hairlines, tight editorial lead spacing, and disciplined 40px–56px desktop section breaks (32px on 390px mobile)."
radius: "Strict printed-paper 0px square corners everywhere (rounded-none)—no SaaS rounded pills or soft drop shadows, relying purely on crisp ink hairlines and tonal paper contrast."
---

# Newspaper Broadsheet Editorial Site — Design System

## Overview
A classic printed broadsheet newspaper and investigative journalism flagship for [BRAND] ([EDITION_LINE]). Grounded in warm newsprint paper (#F3EFE4), dense charcoal ink (#151412), heritage crimson accent rules (#991B1B), and aged rag insets (#EAE3D2), the site pairs an authoritative UnifrakturMaguntia blackletter masthead and Playfair Display headlines with Newsreader multi-column drop-cap lead articles, bespoke engraved crosshatch-style inline SVG editorial illustrations, an interactive Reading-Column (3-col / 2-col / 1-col) and Paper-Stock (Warm Newsprint / Archival Sepia / Crisp Cotton / Evening Ink) switcher persisted in localStorage, expandable full-article reader sheets, a clean @media print stylesheet, a Civic Ledger barometer section, Letters to the Editor, and Vintage Classifieds—with strictly zero calendar dates or years anywhere.

- Audience: Independent journalists, investigative newsletters, cultural essayists, bookish founders, and frontend designers seeking an authentic printed broadsheet editorial system.
- Tone: Measured, authoritative, literate, and deeply reported—concrete maritime and civic figures, named fictional correspondents, crisp folio numbers, and dignified newsprint restraint with strictly zero calendar years or weekday dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Newsprint Paper** `#F3EFE4` — Default matte broadsheet rag-paper canvas delivering warm archival comfort and crisp print authenticity
- **Dense Charcoal Ink** `#151412` — Primary masthead lettering, headlines, double rules, engraved linework, and body copy (WCAG AAA on #F3EFE4)
- **Heritage Crimson** `#991B1B` — Special investigation kickers, ornamental crimson rule accents, active stock badges, and drop-cap highlights
- **Aged Rag Surface** `#EAE3D2` — Tinted sidebar dispatches, Civic Ledger barometer table, ear-boxes, and vintage classifieds frame
- **Press Graphite** `#4A463F` — Readable bylines, engraved illustration captions, edition folios, and footnotes (WCAG AA on #F3EFE4)
- **Hairline Rule** `#C8C0AE` — Crisp 1px vertical column dividers, classified borders, and subtle ledger row hairlines
- **Archival Sepia Stock** `#EFE6D1` — Alternate warm archival paper stock option inside the interactive paper-stock switcher
- **Crisp Cotton Stock** `#FAF8F2` — Alternate bright morning cotton rag stock option inside the interactive paper-stock switcher

## Typography
- **Broadsheet Blackletter Masthead** — UnifrakturMaguntia (OFL), weights 400. Self-host the font files.
- **Authoritative Broadsheet Headlines & Drop Caps** — Playfair Display (OFL), weights 400/600/700/800/900. Self-host the font files.
- **Multi-Column Editorial Body & Italics** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **Edition Folio, Ledger Tables & Classifieds** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Authentic broadsheet print grid inside a max-w-[1320px] page sheet bounded by double outer rules, crisp 20px–24px column gutters split by 1px vertical hairlines, tight editorial lead spacing, and disciplined 40px–56px desktop section breaks (32px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted engraved-style editorial artwork: intricate crosshatch and stipple-line inline SVG illustrations rendered in #151412 charcoal ink with sparing #991B1B crimson highlights (Harbor Tidal-Lock & Clocktower schematic, Observatory Optical Lens etching, Maritime Barometer & Tide Chart diagram, and Press Colophon Printer's Mark)—zero external images or paid raster generation.

## Shapes
- Border radius: Strict printed-paper 0px square corners everywhere (rounded-none)—no SaaS rounded pills or soft drop shadows, relying purely on crisp ink hairlines and tonal paper contrast. (token: `none`)

## Components
- Ornamental Broadsheet Masthead & Folio Rule Bar (Full-width print masthead inside max-w-[1320px] with ornamental 3px+1px double top/bottom rules and a crimson 1px hairline accent; adapts cleanly on 390px mobile by collapsing the decorative ear-boxes and scaling the blackletter nameplate neatly with zero horizontal overflow.)
- Interactive Reading-Column & Paper-Stock Press Toolbar (Compact bordered horizontal press bar inside max-w-[1320px] with clean flex wrapping on 390px mobile and zero overflow.)
- Front-Page Multi-Column Lead Investigation & Engraved SVG Artwork (12-column classic broadsheet front-page grid inside max-w-[1320px] (8 cols lead story with live multi-column prose + 4 cols secondary dispatches & briefs rail separated by 1px vertical rules; dynamically respects 3-Col / 2-Col / 1-Col selector and stacks cleanly on 390px mobile).)
- Civic Ledger Barometer, Secondary Features & Full-Article Reader Sheet (12-column split (5 cols Civic Ledger inset / 7 cols 2-column Arts & Letters essays with 1px vertical divider) inside max-w-[1320px]; collapses to a crisp single column on 390px mobile.)
- Letters to the Editor, Vintage Classifieds & Ink Specimen Strip (12-column grid (7 cols Letters / 5 cols 2×2 Classifieds box) over a 5-chip archival ink bar inside max-w-[1320px]; stacks cleanly on 390px mobile.)
- Printer's Colophon & Broadsheet Footer (3-column balanced print colophon inside max-w-[1320px] on matching paper-stock ground; stacks cleanly on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years, months, or weekday dates (no 1851, 1920, 2024, 2025, 2026, no 'Monday, October 14') anywhere on the front end—use strictly Volume and Edition numbers like VOL. XIV · EDITION 08.
- Don't: No external font CDNs, stock photographs, news APIs, third-party embeds, or paid raster image generation.
- Don't: No rounded SaaS card pills, soft blue-purple gradients, or heavy drop shadows; maintain crisp 0px corners, 1px hairline dividers, and authentic ink-on-paper contrast (WCAG AA/AAA across all four paper stocks).
- Don't: No real newspaper names, wire services, real journalists, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible immediately on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all dispatches, essays, civic ledger rows, letters, classifieds, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Crisp ink-press transitions (200ms cubic-bezier(0.2, 0.8, 0.2, 1)) for paper-stock crossfades, column-layout reflows, and full-article broadsheet reader sheet openings.
- Subtle heritage crimson underline draw on headline hover and crisp engraved-rule focus rings.
- Every section renders immediately visible on first paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted engraved-style editorial artwork: intricate crosshatch and stipple-line inline SVG illustrations rendered in #151412 charcoal ink with sparing #991B1B crimson highlights (Harbor Tidal-Lock & Clocktower schematic, Observatory Optical Lens etching, Maritime Barometer & Tide Chart diagram, and Press Colophon Printer's Mark)—zero external images or paid raster generation.

## Tone
Measured, authoritative, literate, and deeply reported—concrete maritime and civic figures, named fictional correspondents, crisp folio numbers, and dignified newsprint restraint with strictly zero calendar years or weekday dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/newspaper-broadsheet-editorial-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
