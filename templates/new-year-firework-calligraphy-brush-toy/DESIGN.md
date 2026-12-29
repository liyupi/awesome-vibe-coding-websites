---
name: "New Year Firework Calligraphy Brush Toy"
rounded: "none"
colors:
  warm_midnight_ink: "#09070C"
  lacquer_charcoal: "#141017"
  burnished_ebony: "#1E1822"
  gilded_hairline: "#362A1F"
  molten_gold: "#F4C869"
  incandescent_core: "#FFF8DC"
  cinnabar_vermilion: "#E03A26"
  starlight_emerald: "#2CD4A0"
  rice_paper_ivory: "#F7F1E3"
  warm_smoke: "#A79C8E"
typography:
  calligraphic_display_canvas_script: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  workbench_ui_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  sparkler_telemetry_share_hash: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Expansive canvas-first spacing: 56px top bar on desktop (52px on mobile), 16px studio gutter on desktop (12px on mobile), full-height interactive sky canvas taking ~68% width beside a clean 368px right Calligraphy Workbench panel, and 24px breathing room around the Evergreen Blessing Gallery strip below."
radius: "Refined Neo-Chinese modern radii: 14px for the midnight canvas stage frame, 10px for workbench control groups and blessing cards, 8px for buttons and inputs, and 3px sharp traditional lacquer corners for the square vermilion chop seal."
---

# New Year Firework Calligraphy Brush Toy — Design System

## Overview
Build an interactive golden sparkler calligraphy canvas and New Year firework handwriting toy for [BRAND] with a Neo-Chinese nocturnal cinematic aesthetic. The canvas opens pre-populated with a breathtaking glowing golden sparkler calligraphy greeting spelling [DEFAULT_BLESSING] and [SECONDARY_BLESSING] with active falling gravity-physics embers and a vermilion square chop seal ([SEAL_MARK]) so frame zero is immediately luminous and inviting. Visitors can draw velocity-sensitive freehand calligraphy strokes with pointer or touch OR type any English or CJK blessing to ignite its glyph contours in real time with a blazing sparkler tip, switch across three luminous brush palettes (Champagne Sparkler, Vermilion Flame, Starlight Emerald) and three night sky atmospheres, replay the full ignition animation, hear subtle procedural Web Audio sparkler sizzle plus pentatonic chime feedback with an instant mute toggle, share #wish= replay links that automatically animate for recipients, and export watermark-free 60fps WebM replay videos and 2x PNG posters offline in the browser. Zero calendar years or dates anywhere.

- Audience: Everyday visitors, designers, creators, families, and communities looking to hand-write or type luminous New Year sparkler blessings and send shareable animated greeting links or social clips.
- Tone: Warm, poetic, luminous, Neo-Chinese nocturnal elegance blended with playful tactile sparkler physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Midnight Ink** `#09070C` — Primary nocturnal sky canvas backdrop and studio base surface
- **Lacquer Charcoal** `#141017` — Top command bar, workbench control panel, and preset card surfaces
- **Burnished Ebony** `#1E1822` — Elevated input wells, brush selector pills, and interactive hover surfaces
- **Gilded Hairline** `#362A1F` — Precision 1px structural borders, Neo-Chinese corner filigree, and dividers
- **Molten Gold** `#F4C869` — Champagne Sparkler primary glow, active highlights, and primary export CTA
- **Incandescent Core** `#FFF8DC` — White-hot sparkler tip filament and radiant calligraphic centerline
- **Cinnabar Vermilion** `#E03A26` — Vermilion Flame brush palette, Neo-Chinese chop seal stamp, and accent sparks
- **Starlight Emerald** `#2CD4A0` — Starlight Emerald brush palette, copy confirmation toast, and celestial aurora glints
- **Rice Paper Ivory** `#F7F1E3` — High-contrast primary UI headlines and readable light text on dark lacquer
- **Warm Smoke** `#A79C8E` — Secondary helper labels, brush telemetry, and monospace hash readouts (WCAG AA compliant)

## Typography
- **Calligraphic Display & Canvas Script** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Workbench UI & Controls** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Sparkler Telemetry & Share Hash** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Expansive canvas-first spacing: 56px top bar on desktop (52px on mobile), 16px studio gutter on desktop (12px on mobile), full-height interactive sky canvas taking ~68% width beside a clean 368px right Calligraphy Workbench panel, and 24px breathing room around the Evergreen Blessing Gallery strip below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas 2D pyrotechnic calligraphy art and crisp inline SVG Neo-Chinese chop mark & filigree corner accents: warm midnight horizon gradients, sumi-ink silhouette mountain mist option, additive-blended molten gold/vermilion/emerald sparkler flares, calligraphic stroke halos, and a textured square vermilion seal stamp. Zero external bitmaps, zero stock images, zero emoji.

## Shapes
- Border radius: Refined Neo-Chinese modern radii: 14px for the midnight canvas stage frame, 10px for workbench control groups and blessing cards, 8px for buttons and inputs, and 3px sharp traditional lacquer corners for the square vermilion chop seal. (token: `none`)

## Components
- Nocturnal Atelier Top Bar (Sticky 56px top header (#09070C/95 with backdrop blur and 1px bottom border #362A1F). On 390px mobile, simplifies cleanly into a single 52px bar with chop logo + title on the left and >=44px icon buttons for Sound, Share, and Export on the right with zero horizontal overflow.)
- Interactive Sparkler Calligraphy Canvas Stage (Primary ~68% left stage column on 1440px desktop (minimum height 560px–640px, 16:10 or responsive fill with crisp DPR scaling) framed in a 1px Gilded Hairline (#362A1F) border over Warm Midnight Ink (#09070C). On 390px mobile, occupies the top of the viewport cleanly (height ~360px–400px) with full touch-drawing support and a single-row compact action strip right underneath.)
- Calligraphy & Pyrotechnics Workbench Panel (Fixed 368px right rail on desktop (>=1024px) in Lacquer Charcoal (#141017) with 1px Gilded Hairline (#362A1F) divider and uncluttered vertical spacing. On mobile (<1024px), sits immediately below the canvas stage with a clean 3-tab segmented switcher (>=44px tap targets) so users can draw, switch palettes, type blessings, and export comfortably on 390px screens.)
- Curated Evergreen Blessing Gallery (6-column grid on wide desktop (3x2 on standard 1440px desktop, 2-column on tablet, 1-column or clean 2-column compact cards on 390px mobile) inside a max-w-[1400px] container with 1px #362A1F borders.)
- Local Sparkler Craft Bar & Studio Footer (3-column horizontal strip collapsing to 1 column on mobile, separated by 1px #362A1F dividers above a 60px footer.)

## Do's and Don'ts
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, 2027, 2028) or specific calendar dates (such as Jan 1, Dec 31, January 1) anywhere in default blessings, preset gallery cards, chop seals, UI labels, or export filenames. Keep all copy strictly evergreen.
- Don't: NEVER load with an empty or dark blank canvas. Frame zero must arrive pre-populated with the illuminated golden sparkler greeting '[DEFAULT_BLESSING]', subtle '[SECONDARY_BLESSING]', gilded frame, vermilion chop seal, and live glowing embers.
- Don't: NEVER use real commercial brand names, trademarks, or VibeFather branding inside the toy UI or presets (except the optional [CREDIT] footer link).
- Don't: NEVER make external network requests, load CDN scripts or fonts (no fonts.googleapis.com), or bundle external audio/video/image files.
- Don't: NEVER ship source maps (set build.sourcemap: false in vite.config.ts) and always configure base: './' with relative asset paths.
- Don't: NEVER use generic blue-purple AI gradients, bloated glassmorphism cards, or emoji icons in buttons or toolbars.
- Don't: NEVER allow horizontal overflow on 390x844 mobile or allow page scrolling to hijack touch drawing inside the canvas (always apply touch-action: none to the interactive canvas).
- Don't: NEVER start Web Audio AudioContext before a user gesture, and never throw console errors if MediaRecorder or AudioContext is unavailable in headless browsers.
- Don't: NEVER hide sections with clip-path or opacity: 0 waiting for IntersectionObserver triggers; keep every section visible immediately.
- Don't: Always write ASSETS.md at the project root documenting all self-hosted fonts, lucide-react license, and procedural Canvas/Web Audio engines.

## Motion
- 60fps HTML5 Canvas 2D sparkler particle simulation with ballistic ember gravity, air drag, additive sparkler-head star flares, velocity-tapered molten gold calligraphy trails, and gentle distant sky firework blooms.
- Pre-populated animated hero greeting on frame zero: [DEFAULT_BLESSING] and decorative sweeping gold calligraphic flourishes are already brightly illuminated at load while a glowing sparkler ember cursor gently orbits and showers soft sparks across the strokes so first paint is never empty.
- Real-time stroke-by-stroke ignition replay for both typed English/CJK glyphs and freehand strokes, sweeping an incandescent sparkler head along every contour and triggering a celebratory firework finale.
- Full prefers-reduced-motion compliance: when reduced motion is enabled, the glowing calligraphy composition, gilded frame, chop seal, and static constellation sparkles render crisply without rapid particle bursts while freehand drawing, typing, and PNG/WebM export remain fully interactive.

## Imagery
100% procedural HTML5 Canvas 2D pyrotechnic calligraphy art and crisp inline SVG Neo-Chinese chop mark & filigree corner accents: warm midnight horizon gradients, sumi-ink silhouette mountain mist option, additive-blended molten gold/vermilion/emerald sparkler flares, calligraphic stroke halos, and a textured square vermilion seal stamp. Zero external bitmaps, zero stock images, zero emoji.

## Tone
Warm, poetic, luminous, Neo-Chinese nocturnal elegance blended with playful tactile sparkler physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-firework-calligraphy-brush-toy · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
