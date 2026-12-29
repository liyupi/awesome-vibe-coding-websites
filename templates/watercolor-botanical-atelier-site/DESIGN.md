---
name: "Watercolor Botanical Atelier Site"
rounded: "full"
colors:
  cold_pressed_cotton_paper: "#FBF8F2"
  sepia_umber_ink: "#2B241E"
  cerulean_wash: "#60A5FA"
  peony_rose_pigment: "#F472B6"
  botanical_sage: "#4D7C6F"
  raw_ochre_earth: "#D97706"
  warm_deckle_cream: "#F3EDE2"
  walnut_slate_ink: "#574E45"
  cotton_deckle_rule: "#E5DCCB"
typography:
  atelier_display_botanical_italics: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  editorial_prose_folio_notes: { family: "Newsreader", weights: [400, 500, 600] }
  pigment_controls_swatch_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
spacing: "Breathable fine-art print-room pacing inside a max-w-[1280px] centered layout, generous paper margins, 24px–36px folio card insets, fine cotton-rule hairlines, and 72px–96px desktop section rhythm (48px on 390px mobile)."
radius: "Soft handmade stationery geometry: subtle 4px cotton plate corners enhanced with feathered SVG deckle accents, gentle 16px watercolor studio trays, circular 9999px ceramic pigment wells, and pill wash presets."
---

# Watercolor Botanical Atelier Site — Design System

## Overview
A delicate wet-on-wet fine-art botanical illustration and cotton-paper stationery atelier website for [BRAND] at [ATELIER_ADDRESS]. Grounded on cold-pressed cotton paper (#FBF8F2) with warm deckle-cream plinths (#F3EDE2), deep sepia-umber ink (#2B241E), and hairline cotton-rag rules (#E5DCCB), the site layers translucent watercolor pigment washes in cerulean (#60A5FA), peony rose (#F472B6), botanical sage (#4D7C6F), and raw ochre (#D97706) using organic HTML5 Canvas wet-on-wet pigment diffusion and SVG feTurbulence wash-edge filters. Graceful humanist serif typography (Cormorant Garamond and Newsreader) frames a live interactive hero watercolor botanical study, a centerpiece Live Watercolor Wash-Mixer & Bespoke Stationery Plate Studio (blend water dilution and 4 botanical pigments, drop interactive pigment blooms onto wet cotton paper, switch 4 stationery motifs, customize typography, persist in localStorage, and export crisp 2x PNG locally), four archival pressed-flora folio editions with expandable pigment recipes, a Watercolor design grammar guide with click-to-copy pigment chips, and a soft gesture-gated Web Audio harp-and-brush sound toggle.

- Audience: Fine-art botanical illustrators, bespoke cotton stationery presses, wedding and editorial paper studios, art directors, and frontend craftspeople exploring organic wet-on-wet watercolor design systems.
- Tone: Poetic, tactile, sunlit, and artisan-precise—rooted in cold-pressed 300 gsm cotton paper grain, capillary water-to-pigment ratios, pressed botanical Latin taxonomy, and gentle studio warmth with strictly zero calendar years or historical dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cold-Pressed Cotton Paper** `#FBF8F2` — Primary tactile 300 gsm cotton rag canvas offering luminous warm paper serenity and crisp pigment clarity
- **Sepia Umber Ink** `#2B241E` — High-contrast serif display headlines, botanical ink linework, and editorial captions (WCAG AAA on #FBF8F2)
- **Cerulean Wash** `#60A5FA` — Translucent sky-mineral pigment bloom, atmospheric wet washes, and dilution hydration indicators
- **Peony Rose Pigment** `#F472B6` — Delicate floral petal glaze, rose-tinted wet-on-wet halos, and botanical specimen bloom accents
- **Botanical Sage** `#4D7C6F` — Deep foliage watercolor wash, primary studio CTA fills, stem shading, and active audio indicators (high contrast with #FBF8F2 text)
- **Raw Ochre Earth** `#D97706` — Warm mineral earth wash, sunlit pollen glints, deckle border highlights, and active swatch accents
- **Warm Deckle Cream** `#F3EDE2` — Recessed cotton-rag folio trays, wash-mixer palette wells, and closing atelier colophon band
- **Walnut Slate Ink** `#574E45` — Calm, legible botanical prose, Latin species captions, and wash recipe annotations (WCAG AA+ on #FBF8F2)
- **Cotton Deckle Rule** `#E5DCCB` — Whisper-fine paper borders, palette tray dividers, and delicate gallery plate rules

## Typography
- **Atelier Display & Botanical Italics** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Editorial Prose & Folio Notes** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Pigment Controls & Swatch Labels** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Breathable fine-art print-room pacing inside a max-w-[1280px] centered layout, generous paper margins, 24px–36px folio card insets, fine cotton-rule hairlines, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted watercolor artistry: live interactive HTML5 Canvas wet-on-wet pigment bloom renderer with cold-pressed cotton paper grain, SVG feTurbulence/feDisplacementMap feathered watercolor wash masks, 4 intricate bespoke inline SVG botanical ink-and-wash floral specimens (Peony, Eucalyptus, Chamomile, Cerulean Iris), and 3 Watercolor design grammar diagrams—zero external photos or paid raster generation.

## Shapes
- Border radius: Soft handmade stationery geometry: subtle 4px cotton plate corners enhanced with feathered SVG deckle accents, gentle 16px watercolor studio trays, circular 9999px ceramic pigment wells, and pill wash presets. (token: `full`)

## Components
- Cotton-Paper Atelier & Harp Audio Header (Sticky 76px bar inside max-w-[1280px]; collapses gracefully on 390px mobile keeping the botanical mark, brand name, Atelier Audio toggle, and menu trigger aligned cleanly on one row with zero horizontal overflow.)
- Hero Wet-on-Wet Frontispiece & Botanical Wash Plate (12-column fine-art editorial split (5 cols humanist serif presentation / 7 cols deckle-framed live Watercolor Canvas + SVG botanical plate) inside max-w-[1280px]; stacks harmoniously on 390px mobile with the full framed plate visible above the fold.)
- Interactive Live Watercolor Wash-Mixer & Stationery Plate Studio (12-column ceramic-tray studio workbench (5 cols pigment mixing controls / 7 cols interactive clickable stationery preview canvas) inside max-w-[1280px]; adapts smoothly into a stacked single-column studio on 390px mobile with full-width sliders and touch-tap canvas blooms.)
- Archival Botanical Folio Editions & Wash Recipes (4-column desktop / 2-column tablet / 1-column mobile archival print gallery inside max-w-[1280px] with an accessible inline expandable wash-recipe dossier.)
- Watercolor Design Grammar & Mineral Pigment Swatches (3-column balanced gallery study plates (28px gutters) over a responsive 6-well horizontal pigment pan bar inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.)
- Atelier Colophon & Cotton-Paper Footer (3-column balanced editorial footer inside max-w-[1280px] framed by a subtle cotton-rag top rule; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 2023, 2024, 2025, 2026) or founding years anywhere in visible front-end copy, folio plaques, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No neon SaaS purple gradients, dark glassmorphism cards, or flat rigid digital circles pretending to be watercolor; maintain authentic cold-pressed cotton paper (#FBF8F2), translucent cerulean (#60A5FA), peony rose (#F472B6), botanical sage (#4D7C6F), raw ochre (#D97706), and feathered organic wash edges throughout.
- Don't: No low-contrast pastel text on cotton paper; keep all headings and body prose in high-contrast sepia-umber ink (#2B241E) or walnut slate (#574E45) (WCAG AA/AAA on #FBF8F2), and ensure text on botanical sage (#4D7C6F) buttons uses crisp #FBF8F2.
- Don't: No real stationery brands, art supply companies, paper mills, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all folio editions, wash presets, pigment definitions, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Fluid capillary pigment diffusion (450ms cubic-bezier(0.22, 1, 0.36, 1)) as watercolor washes expand softly across the HTML5 Canvas and blend via multiply layers.
- Organic feTurbulence SVG wash-edge displacement giving watercolor medallions authentic feathered granulation rather than flat digital circles, resting calmly under prefers-reduced-motion.
- Soft nylon-harp plucks and wet-brush sweep accents via Web Audio API when visitors mix pigments, click the wet canvas, or export a stationery plate while Atelier Audio is enabled.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver traps) and gracefully honors prefers-reduced-motion.

## Imagery
100% pure code-crafted watercolor artistry: live interactive HTML5 Canvas wet-on-wet pigment bloom renderer with cold-pressed cotton paper grain, SVG feTurbulence/feDisplacementMap feathered watercolor wash masks, 4 intricate bespoke inline SVG botanical ink-and-wash floral specimens (Peony, Eucalyptus, Chamomile, Cerulean Iris), and 3 Watercolor design grammar diagrams—zero external photos or paid raster generation.

## Tone
Poetic, tactile, sunlit, and artisan-precise—rooted in cold-pressed 300 gsm cotton paper grain, capillary water-to-pigment ratios, pressed botanical Latin taxonomy, and gentle studio warmth with strictly zero calendar years or historical dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/watercolor-botanical-atelier-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
