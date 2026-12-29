---
name: "New Year Charity Impact Donation Hub"
rounded: "full"
colors:
  warm_cotton_paper: "#F6F1E7"
  parchment_ledger: "#ECE4D3"
  sunlit_ivory_sheet: "#FBF9F3"
  deep_botanical_emerald: "#124234"
  pine_canopy_ink: "#0D2A22"
  mossy_sage_text: "#4A665A"
  terracotta_harvest: "#C45B38"
  solar_ochre_gold: "#D2932A"
  cobalt_spring_water: "#246E78"
  botanical_clay_rose: "#8C4A58"
  audit_graphite: "#6B6A62"
typography:
  editorial_report_certificate_display: { family: "Fraunces", weights: [400, 500, 600, 700] }
  program_narratives_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  audited_ratios_sankey_figures_serials: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1340px with generous 88px desktop / 52px mobile section cadence, refined 1px botanical ink rules (#124234 at 14%–22% opacity), and balanced 24px–32px folio padding."
radius: "Editorial stationery craftsmanship: crisp 4px–8px card corners on audit ledgers, field dossiers, and certificates; 9999px pills reserved for preset gift chips, flow filters, and verified badges."
---

# New Year Charity Impact Donation Hub — Design System

## Overview
A transparent annual nonprofit impact report and New Year giving campaign flagship website for [BRAND]. Pairs warm editorial cotton paper with deep botanical emerald, terracotta harvest, and sunlit ochre accents. Features a live New Year matched-giving hero dossier, an interactive multi-column SVG fund-allocation Sankey flow diagram tracing every dollar from Donor Contributions into Clean Water, School Meals, Solar Microgrids, Local Clinics, and Audited Operations with hover/click lineage breakdowns, a real-time interactive giving impact calculator with custom split sliders, an audited transparency financial ledger with expandable procurement dossiers, synthesized Web Audio gentle marimba chime feedback with a visible top-bar mute toggle, localStorage pledge persistence, an offline downloadable 2x PNG New Year Donor Impact Certificate in three letterpress finishes, and single-file src/content.ts customization with zero hardcoded calendar years or dates.

- Audience: Individual year-end philanthropists, family foundations, corporate matching donors, and transparency-minded supporters evaluating a charity's annual impact before making a New Year gift.
- Tone: Heirloom editorial transparency — warm, grounded, rigorously audited, and quietly hopeful, like a museum-printed botanical annual report paired with an open public ledger.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cotton Paper** `#F6F1E7` — Primary full-bleed archival paper background across the annual report
- **Parchment Ledger** `#ECE4D3` — Sankey blueprint matting, recessed calculator trays, and subtle section bands
- **Sunlit Ivory Sheet** `#FBF9F3` — Elevated audit cards, field dossiers, modal dialogs, and cotton certificate finish
- **Deep Botanical Emerald** `#124234` — Primary brand anchor: hero visual folio, primary buttons, active tabs, and emerald certificate finish
- **Pine Canopy Ink** `#0D2A22` — Primary editorial Fraunces headlines and high-contrast body typography
- **Mossy Sage Text** `#4A665A` — Secondary field notes, methodology annotations, and axis captions
- **Terracotta Harvest** `#C45B38` — Secondary vibrant editorial accent for hero highlights and School Meals Sankey ribbon
- **Solar Ochre Gold** `#D2932A` — Solar Microgrids Sankey flow, 2x matching-pool pills, and embossed certificate wax seal
- **Cobalt Spring Water** `#246E78` — Clean Water Sankey ribbon and village water outcome cards
- **Botanical Clay Rose** `#8C4A58` — Local Clinics Sankey flow and community health metrics
- **Audit Graphite** `#6B6A62` — 7% Operations & Independent Audit Sankey stream and fine ledger rules

## Typography
- **Editorial Report & Certificate Display** — Fraunces (OFL), weights 400/500/600/700. Self-host the font files.
- **Program Narratives & Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Audited Ratios, Sankey Figures & Serials** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1340px with generous 88px desktop / 52px mobile section cadence, refined 1px botanical ink rules (#124234 at 14%–22% opacity), and balanced 24px–32px folio padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke editorial vector and procedural canvas craftsmanship: subtle SVG warm-paper grain pattern; bespoke inline SVG botanical lantern crest; an architectural Deep Botanical Emerald hero transparency folio with geometric botanical linework and live matched-giving progress meter; a custom three-column cubic-Bezier SVG fund-allocation Sankey flow diagram; four bespoke warm-paper linocut-style inline SVG regional field vignettes (river watershed, school harvest bowl, solar microgrid ridge, coastal clinic lantern); and a 1800x1125 Canvas2D letterpress Donor Impact Certificate renderer with engraved filigree and embossed wax seal. Zero external photos or stock URLs.

## Shapes
- Border radius: Editorial stationery craftsmanship: crisp 4px–8px card corners on audit ledgers, field dossiers, and certificates; 9999px pills reserved for preset gift chips, flow filters, and verified badges. (token: `full`)

## Components
- Sticky Editorial Transparency Header (Sticky 72px header bar on translucent Warm Cotton Paper (#F6F1E7/92 with subtle backdrop-blur-md) and bottom 1px botanical hairline (#124234/16).)
- Editorial Split Hero & Live Matched-Giving Folio (Balanced above-the-fold desktop composition (min-height 640px, max-height 820px) fitting cleanly within 1440x900; stacks into a legible vertical editorial flow at 390px mobile with zero horizontal overflow.)
- Interactive Architectural SVG Fund-Allocation Sankey Diagram (Full-bleed editorial folio container with 1px botanical frame; SVG scales cleanly across desktop and wraps gracefully into a scrollable/tappable responsive stage with an accessible stacked flow summary list on 390px mobile.)
- Real-Time New Year Giving Impact Calculator & Custom Allocation Studio (Balanced 6/6 desktop workbench with generous padding and crisp hairline rules; stacks cleanly on 390px mobile with large accessible slider thumbs and preset chips.)
- Audited Financial Transparency Ledger & Regional Field Dossiers (Editorial 8/4 split for the Audited Ledger + Assurance Card, followed by a crisp 2x2 grid for the 4 Field Dossiers separated by fine botanical dividers.)
- Interactive Giving Modal, Saved Certificates Drawer & 2x PNG Donor Certificate Studio (Centered editorial modal (max-w-3xl, 92vw on mobile, scrollable) over warm charcoal backdrop blur; crisp 16:10 certificate framing.)

## Do's and Don'ts
- Don't: NEVER include any hardcoded calendar years (such as 2024, 2025, 2026, 2027, 2028) or specific calendar dates (such as Dec 31 or Jan 1) anywhere in headlines, reports, Sankey labels, audit statements, donor certificates, or footer — keep all copy evergreen ('Annual Transparency Report', 'New Year Giving Season', 'Current Giving Cycle').
- Don't: NEVER mention real charities, NGOs, global foundations, corporate sponsors, or real auditing firms; use strictly invented fictional names.
- Don't: NEVER leave the hero as plain typography on flat beige paper; the Deep Botanical Emerald interactive impact folio card, terracotta/ochre color accents, and live matched-giving tracker must visually anchor the first screen immediately.
- Don't: NEVER use external CDN links, Google Fonts <link> tags, stock photo URLs, external audio MP3/WAV files, backend payment APIs, or live checkout redirects — everything runs 100% offline as static files in dist/.
- Don't: NEVER use generic blue-purple AI neon gradients, dark crypto dashboard clichés, emoji icons, fake device mockups, or scroll-triggered clip-path/opacity-0 hiding that leaves sections blank.
- Don't: NEVER ship source maps or unminified source files inside dist/; ensure Vite uses base: './' and build.sourcemap: false.
- Don't: NEVER scatter foundation copy, Sankey numbers, unit impact formulas, or field dossiers across multiple components — centralize all editable organization data in src/content.ts.
- Don't: NEVER break at 390px mobile width: ensure zero horizontal overflow, clean responsive Sankey inspection, legible tables/cards, and accessible >=44px controls.

## Motion
- Hovering or clicking any source node, pool node, outcome node, or cubic-Bezier flow ribbon in the SVG Sankey diagram transitions connected path opacity to 0.88 and dimmed paths to 0.14 (240ms cubic-bezier(0.22, 1, 0.36, 1)) while updating the adjacent breakdown card.
- Adjusting the New Year giving slider, preset chips, 2x matching switch, or custom program split sliders immediately recalculates tangible water, meal, solar, and clinic counts with crisp tabular-nums transitions (180ms).
- Switching certificate paper finishes (Warm Cotton Ivory, Deep Botanical Emerald, Terracotta Archive) performs a smooth 220ms palette transition on the live letterpress certificate preview.
- All interactive Sankey selections, calculator presets, and certificate issuances play soft synthesized Web Audio organic chimes only after user interaction when unmuted.
- Every section renders visible by default at opacity 1 with zero scroll-hiding traps so desktop and mobile snapshots remain complete.

## Imagery
100% bespoke editorial vector and procedural canvas craftsmanship: subtle SVG warm-paper grain pattern; bespoke inline SVG botanical lantern crest; an architectural Deep Botanical Emerald hero transparency folio with geometric botanical linework and live matched-giving progress meter; a custom three-column cubic-Bezier SVG fund-allocation Sankey flow diagram; four bespoke warm-paper linocut-style inline SVG regional field vignettes (river watershed, school harvest bowl, solar microgrid ridge, coastal clinic lantern); and a 1800x1125 Canvas2D letterpress Donor Impact Certificate renderer with engraved filigree and embossed wax seal. Zero external photos or stock URLs.

## Tone
Heirloom editorial transparency — warm, grounded, rigorously audited, and quietly hopeful, like a museum-printed botanical annual report paired with an open public ledger.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-charity-impact-donation-hub · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
