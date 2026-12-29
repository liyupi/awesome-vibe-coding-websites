---
name: "Noir Detective Cinema Showcase"
rounded: "none"
colors:
  velvet_theater_black: "#060607"
  nitrate_shadow_slate: "#111215"
  sprocket_rule_gray: "#27272A"
  stark_silver_white: "#F4F4F5"
  halide_ash: "#A1A1AA"
  solitary_crimson: "#DC2626"
  carbon_dossier_paper: "#E4DFD3"
typography:
  condensed_cinema_poster_display: { family: "Oswald", weights: [500, 600, 700] }
  detective_dossier_screenplay_typewriter: { family: "Courier Prime", weights: [400, 700] }
  archival_editorial_notes: { family: "Libre Franklin", weights: [400, 500, 600] }
spacing: "Razor-sharp cinema-frame grid inside max-w-[1320px] separated by 1px #27272A documentary hairlines and 35mm sprocket-perforation bands, with 24px–32px dossier padding and 72px–96px desktop section rhythm (48px on 390px mobile)."
radius: "Severe silver-halide cuts: 0px–2px sharp film-frame edges on dossiers and cinema bays, paired with crisp 2px rectangular cinema ticket buttons and minimal indicator dots."
---

# Noir Detective Cinema Showcase — Design System

## Overview
A stark monochrome silver-halide classic film noir and screenplay archive website for [BRAND] at [ARCHIVE_DISTRICT]. Engineered around deep velvet black (#060607), crisp silver-white (#F4F4F5), and a solitary crimson danger accent (#DC2626), the showcase unites dramatic diagonal Venetian-blind light beams rendered dynamically via HTML5 Canvas and CSS lighting layers, an interactive scene spotlight-angle slider, a live film-grain intensity toggle, moody Web Audio API upright jazz-bass note accents (with a clear header mute toggle), typewriter monospace detective case dossiers with evidence tabs and redaction reveals, an annotated screenplay reader, and a 35mm reel screening roster.

- Audience: Independent filmmakers, screenwriters, cinema archivists, editorial art directors, and creative developers looking for uncompromising high-contrast monochrome film-noir atmosphere.
- Tone: Taut, atmospheric, razor-edged, and literary—evoking rain-slicked piers, carbon-copy police dossiers, and 35mm nitrate prints, with strictly zero calendar years or real movie references.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Velvet Theater Black** `#060607` — Deep pitch-dark silver-nitrate backdrop providing maximum dramatic chiaroscuro depth
- **Nitrate Shadow Slate** `#111215` — Elevated dossier folders, screenplay script cards, and 35mm projection bay panels
- **Sprocket Rule Gray** `#27272A` — Sharp 1px documentary borders, film-strip dividers, and recessed slider channels
- **Stark Silver White** `#F4F4F5` — High-contrast cinema poster display type, spotlight highlights, and active labels (WCAG AAA on #060607)
- **Halide Ash** `#A1A1AA` — Legible secondary archive notes, camera directions, and reel metadata (WCAG AA on #060607)
- **Solitary Crimson** `#DC2626` — Single disciplined danger accent for classified case stamps, projector cue dots, and active evidence pins
- **Carbon Dossier Paper** `#E4DFD3` — Muted warm tungsten highlight strictly reserved for spotlight beam accents and key typewriter cue strips

## Typography
- **Condensed Cinema Poster Display** — Oswald (OFL), weights 500/600/700. Self-host the font files.
- **Detective Dossier & Screenplay Typewriter** — Courier Prime (OFL), weights 400/700. Self-host the font files.
- **Archival Editorial Notes** — Libre Franklin (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Razor-sharp cinema-frame grid inside max-w-[1320px] separated by 1px #27272A documentary hairlines and 35mm sprocket-perforation bands, with 24px–32px dossier padding and 72px–96px desktop section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted silver-halide cinema artwork: HTML5 Canvas diagonal Venetian-blind shadow beam and atmospheric rain/grain engine, stark high-contrast monochrome inline SVG detective-office window silhouette and harbor noir geometry, crisp SVG evidence floorplan diagrams, and 35mm film-sprocket borders—zero external images or paid raster generation.

## Shapes
- Border radius: Severe silver-halide cuts: 0px–2px sharp film-frame edges on dossiers and cinema bays, paired with crisp 2px rectangular cinema ticket buttons and minimal indicator dots. (token: `none`)

## Components
- Projector Cue & Monochrome Marquee Header (Sticky 72px severe monochrome bar inside max-w-[1320px]; cleanly collapses into a velvet-black mobile drawer at 390px keeping the brand and Jazz Bass mute toggle immediately reachable with zero overflow.)
- Hero & Interactive Venetian-Blind Spotlight Cinema Stage (12-column stark theatrical split (6 cols monumental typography / 6 cols framed chiaroscuro Canvas+SVG cinema stage and lighting console) inside max-w-[1320px]; stacks cleanly at 390px mobile with full-width 4:3 lighting viewport and accessible touch sliders.)
- Interactive Typewriter Detective Case Dossiers (12-column dossier split (4 cols stacked case index / 8 cols open typewriter inspection sheet and SVG clue schematic) inside max-w-[1320px]; collapses to horizontal case selector pills above single-column dossier on 390px mobile.)
- Annotated Screenplay Vault & Lighting Cues (Centered editorial screenplay bay (max-w-[1040px] inside max-w-[1320px]) with clean left dialogue margins and right crimson director-note rail on desktop; flows into crisp inline expandable notes on 390px mobile.)
- 35mm Screening Roster & Chiaroscuro Token Strip (3-column screening reel cards (24px gutters) over a 4-column monochrome swatch bar inside max-w-[1320px]; stacks cleanly to single-column cards on 390px mobile.)
- Cinema Vault Colophon & Monochrome Footer (3-column sharp monochrome footer inside max-w-[1320px]; collapses cleanly on 390px mobile.)

## Do's and Don'ts
- Don't: Strictly zero calendar years or decade strings (never write 1940s, 1950s, 1944, 2024, 2025, 2026) anywhere in visible front-end copy, reels, or dossiers.
- Don't: No external font CDNs, remote .mp3/.wav audio tracks, third-party APIs, stock photo hotlinks, or paid raster image generation.
- Don't: No real classic movie titles, film studios, directors, actors, or competitor names anywhere in code or copy.
- Don't: No purple/cyan cyberpunk gradients or multicolor chrome clichés; stay strictly monochrome silver-halide (#060607, #111215, #F4F4F5, #A1A1AA) punctuated solely by solitary crimson (#DC2626).
- Don't: No auto-playing audio on page load; Web Audio upright jazz-bass notes start strictly after a user click with a prominent header Mute/Live switch.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all dossiers, screenplay excerpts, reel roster, and chiaroscuro tokens in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Real-time diagonal Venetian-blind light beam rotation: dragging the Spotlight Angle slider (-40° to +40°) smoothly shifts HTML5 Canvas and CSS light shafts across the monochrome detective window scene and hero typography.
- Live silver-halide film-grain intensity toggle switches subtle animated Canvas grain between Clean Print (0%), Silver 400 (subtle), and Heavy 1600 (tactile classic print) without obscuring text legibility.
- Interactive crimson evidence pin selection and classified-line redaction reveal transitions (200ms crisp reveal) paired with optional moody Web Audio upright-bass note plucks.
- Every section renders visibly on initial paint (never hidden via opacity: 0 or clip-path reveal traps), and prefers-reduced-motion freezes film-grain flicker and rain/smoke drift while preserving crisp static Venetian lighting.

## Imagery
100% bespoke code-crafted silver-halide cinema artwork: HTML5 Canvas diagonal Venetian-blind shadow beam and atmospheric rain/grain engine, stark high-contrast monochrome inline SVG detective-office window silhouette and harbor noir geometry, crisp SVG evidence floorplan diagrams, and 35mm film-sprocket borders—zero external images or paid raster generation.

## Tone
Taut, atmospheric, razor-edged, and literary—evoking rain-slicked piers, carbon-copy police dossiers, and 35mm nitrate prints, with strictly zero calendar years or real movie references.

---
— Prompt by VibeFather · https://vibefather.ai/t/noir-detective-cinema-showcase · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
