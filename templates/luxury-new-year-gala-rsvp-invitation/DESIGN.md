---
name: "Luxury New Year Gala RSVP Invitation"
rounded: "none"
colors:
  obsidian_velvet: "#0A0908"
  espresso_lacquer: "#151210"
  champagne_foil: "#D8B872"
  burnished_brass: "#8E6E36"
  crimson_wax: "#7A1F2B"
  parchment_ivory: "#F4ECE0"
  warm_linen: "#B5A896"
typography:
  display_headings_monogram_crests_and_formal_invitation_titles: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  editorial_body_prose_navigation_rsvp_inputs_and_lookbook_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  countdown_digits_seat_table_codes_pass_serial_numbers_and_venue_coordinates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Generous architectural editorial rhythm: max-w-6xl (1152px) centered container, 24px mobile / 48px desktop horizontal padding, 96px to 128px vertical section cadence with hairline 1px burnished-brass horizontal rules separating chapters."
radius: "Crisp stationery geometry: 2px to 4px sharp corners on invitation cards, folios, and buttons; 9999px pill radius reserved strictly for the circular crimson wax seal, sound toggle badge, and fabric swatch dots."
---

# Luxury New Year Gala RSVP Invitation — Design System

## Overview
Build a museum-grade, black-tie New Year gala electronic invitation and RSVP flagship website for [BRAND] hosting [EVENT_NAME] at [VENUE_NAME] in [HOST_CITY]. Combine warm obsidian print luxury, an interactive 3D gold-foil wax-seal envelope reveal (pre-opened in a gorgeous ceremonial resting state on arrival so the hero is immediately striking and interactively sealable/unsealable), a five-act evening programme timeline, a curated black-tie dress-code lookbook with original engraved SVG tailoring plates, a dual-mode architectural arrival map and ballroom floor plan, and a real-time RSVP registry that mints a genuine scannable offline QR guest pass with 2x Retina PNG download and print keepsake export. Centralize all editable event copy, schedules, lookbook items, venue zones, and menus in a single src/content.ts file for five-minute B2B brand swaps. Never display hardcoded calendar years or calendar dates anywhere.

- Audience: Invited VIP guests, corporate patrons, hospitality concierge teams, and luxury event agencies commissioning a bespoke New Year gala digital invitation.
- Tone: Ceremonial, hushed Parisian hospitality, poised editorial refinement, warm and unhurried.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Velvet** `#0A0908` — Primary page canvas and deep evening backdrop
- **Espresso Lacquer** `#151210` — Elevated invitation folios, schedule cards, venue panel, and RSVP form surfaces
- **Champagne Foil** `#D8B872` — Primary metallic gold accents, engraved borders, wax-seal highlight, and active states
- **Burnished Brass** `#8E6E36` — Hairline architectural dividers, secondary framing ornaments, and subtle grid rules
- **Crimson Wax** `#7A1F2B` — Deep oxblood ceremonial wax seal, velvet ribbon tags, and secondary luxury hero contrast
- **Parchment Ivory** `#F4ECE0` — Primary editorial headlines, invitation card stock contrast, and high-contrast body text
- **Warm Linen** `#B5A896` — Secondary descriptions, itinerary timestamps, and quiet concierge captions (WCAG AA on obsidian)

## Typography
- **Display headings, monogram crests, and formal invitation titles** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Editorial body prose, navigation, RSVP inputs, and lookbook notes** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Countdown digits, seat table codes, pass serial numbers, and venue coordinates** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous architectural editorial rhythm: max-w-6xl (1152px) centered container, 24px mobile / 48px desktop horizontal padding, 96px to 128px vertical section cadence with hairline 1px burnished-brass horizontal rules separating chapters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external stock photos. All visual anchors are crafted natively in code: a high-detail 3D layered gilded black-cotton envelope and embossed crimson wax seal in the hero, custom engraved copperplate-style SVG botanical/tailoring fashion plates in the dress-code lookbook, bespoke vector icons for each evening act, an engraved architectural arrival district map and clickable ballroom floor plan, and a retina-crisp procedural QR gala pass.

## Shapes
- Border radius: Crisp stationery geometry: 2px to 4px sharp corners on invitation cards, folios, and buttons; 9999px pill radius reserved strictly for the circular crimson wax seal, sound toggle badge, and fabric swatch dots. (token: `none`)

## Components
- Sticky Concierge Header (Fixed top bar (h-16), bg-[#0A0908]/88 backdrop-blur-md, bottom 1px border in #8E6E36/30. Max-w-6xl centered flex row with crisp spacing and zero horizontal overflow on 390px screens.)
- Ceremonial Envelope Hero & Midnight Timepiece (Asymmetric 12-column editorial hero (min-h-[82vh], py-16 md:py-24) over a subtle radial candlelight vignette and delicate ambient gold-dust Canvas backdrop. Left takes 6 columns; right ceremonial 3D envelope stage takes 6 columns with generous breathing room and brass corner brackets. Stacks cleanly on 390px mobile with the invitation title and interactive envelope both richly visible.)
- Evening Programme Timeline (12-column split: left 7-column vertical brass timeline with thin gold vertical rule, circular diamond markers, monospace time stamps, and act titles; right 5-column sticky Espresso Lacquer folio card framed in double-hairline brass borders displaying the active act's rich details and custom vector emblem.)
- Curated Black-Tie Dress-Code Lookbook (Three-column equal-height editorial gallery cards (1 column on mobile) with 3:4 framed SVG copperplate engraving canvas at top, serif title, concise silhouette bullets, and hairline brass corner ticks; followed by a crisp 4-column interactive textile swatch bar.)
- Architectural Venue & Ballroom Floor Plan (12-column architectural card inside an Espresso Lacquer frame with double brass border: 7-column interactive SVG architectural canvas (with interactive clickable pins/rooms and floating dark brass tooltip legend) paired with a 5-column Arrival Ledger.)
- Interactive RSVP Registry & Scannable QR Guest Pass (12-column two-column luxury concierge studio: left 6-column Espresso Lacquer form card with fine brass-bordered inputs and generous touch targets (>= 44px); right 6-column sticky live pass preview pedestal with subtle metallic rim lighting and dual export action bar below. Stacks cleanly on 390px mobile with full-width pass preview and export buttons.)

## Do's and Don'ts
- Don't: Never include any hardcoded four-digit calendar year or specific month/day calendar date anywhere in the UI, countdown, schedule, pass code, QR payload, print keepsake, or footer; always use evergreen phrasing such as New Year Gala, Midnight Edition, and New Year Eve.
- Don't: Never use real luxury hotel chains, Michelin restaurants, fashion houses, champagne brands, or trademarked venue names.
- Don't: Never block the initial viewport with an opaque full-screen splash curtain or locked envelope modal; keep the hero composition immediately readable with the gilded envelope open by default and interactively sealable/unsealable on click.
- Don't: Never call any backend API, external database, analytics script, CDN stylesheet, Google Fonts link, or external image URL.
- Don't: Never ship source maps (build.sourcemap must be false) and always configure Vite with base: './' so all assets resolve under subpath static hosting.
- Don't: Never hide sections using clip-path or opacity: 0 gated solely on IntersectionObserver; all content must remain visible by default and degrade gracefully under prefers-reduced-motion.
- Don't: Never auto-play Web Audio without a user gesture; always include a visible sound mute/unmute toggle in the top bar.
- Don't: Never allow horizontal overflow at 390px mobile width or leave non-functional export buttons (both 2x PNG Canvas download and print keepsake must genuinely work offline).
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer slot.

## Motion
- Hero gold-foil envelope opens in a ceremonial 3D perspective transition (rotateX -165deg on the top flap over 700ms cubic-bezier(0.22, 1, 0.36, 1)) while the embossed ivory invitation sheet glides upward out of the pocket; opens pre-revealed by default with a prominent Seal / Open Envelope control so visitors can experience the unsealing ritual repeatedly without hiding above-the-fold content.
- Subtle CSS foil-shimmer sweep and gentle 3D pointer tilt (max +/-4deg) across the hero envelope and live QR guest pass card.
- Low-density ambient HTML5 Canvas champagne-ember particles drifting upward in the hero backdrop at 60fps, automatically disabled under prefers-reduced-motion.
- Interactive programme act switching and ballroom floor-plan zone selection animate hairline brass underlines and detail card reveals smoothly over 260ms.
- Confirming RSVP triggers a delicate canvas champagne-spark burst around the minted pass plus a soft synthesized Web Audio major-ninth crystal chord when sound is enabled.

## Imagery
Zero external stock photos. All visual anchors are crafted natively in code: a high-detail 3D layered gilded black-cotton envelope and embossed crimson wax seal in the hero, custom engraved copperplate-style SVG botanical/tailoring fashion plates in the dress-code lookbook, bespoke vector icons for each evening act, an engraved architectural arrival district map and clickable ballroom floor plan, and a retina-crisp procedural QR gala pass.

## Tone
Ceremonial, hushed Parisian hospitality, poised editorial refinement, warm and unhurried.

---
— Prompt by VibeFather · https://vibefather.ai/t/luxury-new-year-gala-rsvp-invitation · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
