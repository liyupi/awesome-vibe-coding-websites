---
name: "Velvet Luxury Private Club Site"
rounded: "full"
colors:
  deep_cabernet_velvet: "#140A0E"
  plush_plum_velvet: "#231118"
  burnished_rose_brass: "#D6A77A"
  warm_silk_ivory: "#F6EFEA"
  crushed_wine_sheen: "#3A1B27"
  antique_blush_linen: "#C9B3BA"
  muted_champagne_border: "#4A2833"
  deep_oxblood_inset: "#1B0D13"
typography:
  high_contrast_parlor_display_serif: { family: "Playfair Display", weights: [400, 500, 600, 700] }
  italic_sleeve_notes_salon_subheads: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  concierge_ui_acoustic_telemetry: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
spacing: "Unhurried private-club pacing inside a max-w-[1280px] centered layout, lush generous dark margins, 28px–40px plush velvet card insets, crisp 1px muted-champagne framing, and 80px–104px desktop vertical rhythm (48px on 390px mobile)."
radius: "Tailored upholstery restraint: crisp 4px brass-trimmed parlor plaques, soft 14px velvet lounge panels, full 9999px vinyl platters and brass acoustic medallions."
---

# Velvet Luxury Private Club Site — Design System

## Overview
A sumptuous dark-burgundy private listening salon and members' parlor website for [BRAND] at [SALON_ADDRESS]. Grounded on deep cabernet velvet (#140A0E) and plush plum surfaces (#231118) accented with burnished rose-brass (#D6A77A), warm silk ivory ink (#F6EFEA), crushed wine sheen (#3A1B27), and muted champagne hairlines (#4A2833), the site features a subtle pointer-following velvet-nap radial light sheen, refined high-contrast display serifs (Playfair Display and Cormorant Garamond), an illuminated hero spinning vinyl turntable vitrine, a centerpiece Interactive Evening Vinyl Listening Program & Salon Seating Reservation Showcase (audition 4 nocturnal pressings with warm Web Audio jazz chords, select among 6 acoustic velvet booths on a bespoke inline SVG parlor floorplan, and complete local reservation persistence in localStorage), four nocturnal salon rooms with curatorial dossiers, a Velvet design grammar guide with click-to-copy pigment chips, and a visible gesture-gated Salon Audio toggle.

- Audience: Private listening clubs, boutique cocktail and vinyl parlors, luxury hospitality brands, interior art directors, and frontend craftspeople exploring tactile dark-velvet luxury interfaces.
- Tone: Hushed, sumptuous, tactile, and unhurried—rooted in analog vinyl warmth, velvet acoustic absorption, rose-brass craftsmanship, and candlelit hospitality with strictly zero calendar years or dated event schedules.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Cabernet Velvet** `#140A0E` — Primary nocturnal crushed-velvet canvas establishing sumptuous intimacy and dramatic depth
- **Plush Plum Velvet** `#231118` — Elevated upholstered parlor panels, turntable vitrine plinth, booth reservation workbench, and footer surface
- **Burnished Rose-Brass** `#D6A77A` — Signature luxury hairline rules, turntable hardware accents, active booth outlines, and primary CTA fills (paired with #140A0E ink for WCAG AAA contrast)
- **Warm Silk Ivory** `#F6EFEA` — Luminous high-contrast serif display headlines, primary body copy, and acoustic readouts (WCAG AAA on #140A0E and #231118)
- **Crushed Wine Sheen** `#3A1B27` — Pointer-following directional velvet-nap luster gradient and subtle plush card hover illumination
- **Antique Blush Linen** `#C9B3BA` — Readable secondary curatorial prose, vinyl sleeve notes, and seating descriptions (WCAG AA+ on #140A0E and #231118)
- **Muted Champagne Border** `#4A2833` — Fine parlor panelling hairlines, floorplan dividers, and subtle reservation input frames
- **Deep Oxblood Inset** `#1B0D13` — Recessed acoustic floorplan wells, audio cue trays, and turntable tonearm cradle

## Typography
- **High-Contrast Parlor Display Serif** — Playfair Display (OFL), weights 400/500/600/700. Self-host the font files.
- **Italic Sleeve Notes & Salon Subheads** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Concierge UI & Acoustic Telemetry** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Unhurried private-club pacing inside a max-w-[1280px] centered layout, lush generous dark margins, 28px–40px plush velvet card insets, crisp 1px muted-champagne framing, and 80px–104px desktop vertical rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted velvet luxury artistry: tactile velvet-nap micro-grain textures with pointer-tracking directional sheen, intricate bespoke inline SVG brass-and-walnut analog vinyl turntable with pivoting tonearm, interactive architectural inline SVG Salon Parlor Floorplan with 6 acoustic booths, 4 bespoke architectural parlor room vignettes, and 3 Velvet design grammar diagrams—zero external photos or paid raster generation.

## Shapes
- Border radius: Tailored upholstery restraint: crisp 4px brass-trimmed parlor plaques, soft 14px velvet lounge panels, full 9999px vinyl platters and brass acoustic medallions. (token: `full`)

## Components
- Cabernet Velvet & Salon Audio Header (Sticky 76px parlor header inside max-w-[1280px]; collapses cleanly on 390px mobile keeping the brass crest, brand title, Salon Audio toggle, and menu button balanced in one row with zero horizontal overflow.)
- Hero Candlelit Parlor Frontispiece & Velvet Turntable Vitrine (12-column editorial luxury split (5 cols Playfair Display narrative / 7 cols plush-plum Velvet Turntable Vitrine) inside max-w-[1280px]; stacks gracefully on 390px mobile with the turntable centered and legible.)
- Interactive Evening Vinyl Program & Salon Seating Reservation Showcase (Curated 4-card vinyl selector over a 12-column interactive SVG floorplan + reservation workbench inside max-w-[1280px]; stacks cleanly into single-column cards on 390px mobile with touch-friendly booth selection pills mirroring the SVG map.)
- Private Salon Chambers & Parlor Dossiers (4-column desktop / 2-column tablet / 1-column mobile luxury chamber gallery inside max-w-[1280px] with an accessible inline expandable salon dossier panel.)
- Velvet Luxury Design Grammar & Material Swatches (3-column balanced luxury study plaques (28px gutters) over a responsive 6-chip horizontal swatch strip inside max-w-[1280px]; collapses smoothly to 1 column on 390px mobile.)
- Salon Colophon & Nocturnal Parlor Footer (3-column balanced editorial footer inside max-w-[1280px] framed by a subtle muted-champagne top rule; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 1928, 2023, 2024, 2025, 2026) or founding dates anywhere in visible front-end copy, vinyl pressings, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No gaudy neon magenta glow, cyberpunk purple-cyan gradients, or shiny plastic buttons; keep the sumptuous deep cabernet velvet (#140A0E), plush plum (#231118), burnished rose-brass (#D6A77A), and warm silk ivory (#F6EFEA) palette authentic throughout.
- Don't: No low-contrast dark burgundy text on dark plum backgrounds; keep all headlines and prose in luminous silk ivory (#F6EFEA) or antique blush (#C9B3BA) (WCAG AA+/AAA), and always pair rose-brass (#D6A77A) CTA fills with deep cabernet (#140A0E) text.
- Don't: No real private clubs, hotel chains, hi-fi hardware brands, real musicians/albums, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all vinyl pressings, booth coordinates, room dossiers, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Silky pointer-following velvet-nap radial light sheen interpolating smoothly (lerp) across hero and parlor cards, settling softly into an ambient directional luster under prefers-reduced-motion.
- Slow, dignified 33⅓ RPM rotational sheen across the inline SVG vinyl record with smooth 500ms tonearm swing and gentle harmonic VU pulse when previewing a chord.
- Lush warm Web Audio jazz 7th/9th chord voicings (filtered Rhodes-velvet timbre) whenever a visitor enables Salon Audio or auditions an evening vinyl pressing.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver traps) and gracefully honors prefers-reduced-motion.

## Imagery
100% pure code-crafted velvet luxury artistry: tactile velvet-nap micro-grain textures with pointer-tracking directional sheen, intricate bespoke inline SVG brass-and-walnut analog vinyl turntable with pivoting tonearm, interactive architectural inline SVG Salon Parlor Floorplan with 6 acoustic booths, 4 bespoke architectural parlor room vignettes, and 3 Velvet design grammar diagrams—zero external photos or paid raster generation.

## Tone
Hushed, sumptuous, tactile, and unhurried—rooted in analog vinyl warmth, velvet acoustic absorption, rose-brass craftsmanship, and candlelit hospitality with strictly zero calendar years or dated event schedules.

---
— Prompt by VibeFather · https://vibefather.ai/t/velvet-luxury-private-club-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
