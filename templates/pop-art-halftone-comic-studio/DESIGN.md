---
name: "Pop Art Halftone Comic Studio"
rounded: "none"
colors:
  newsprint_cream: "#FFFDF5"
  pitch_ink_black: "#111111"
  canary_yellow: "#FACC15"
  signal_scarlet: "#EF4444"
  cyan_halftone: "#06B6D4"
  cobalt_press_blue: "#1D4ED8"
  bubblegum_magenta: "#EC4899"
  charcoal_halftone_ink: "#262626"
typography:
  comic_display_action_bursts: { family: "Bangers", weights: [400] }
  panel_captions_bold_studio_ui: { family: "Space Grotesk", weights: [500, 700] }
  dialogue_print_specs_body: { family: "DM Sans", weights: [400, 500, 700] }
spacing: "Crisp comic-page gutter architecture inside a max-w-[1280px] centered layout, 16px–24px sharp black-bordered panel gaps, 24px–32px internal panel padding, and 64px–88px vertical chapter spacing (44px on 390px mobile)."
radius: "Comic brutalist clarity: sharp 0px–4px rectangular comic panels framed by 3px solid #111111 borders, crisp 9999px oval speech bubbles with SVG comic tails, and 2px hard-shadowed control pills."
---

# Pop Art Halftone Comic Studio — Design System

## Overview
An energetic Pop Art graphic-novel and Ben-Day halftone print collective website for [BRAND] at [STUDIO_ADDRESS]. Defined by crisp 3px pitch-black comic panel borders (#111111), hard offset ink drop shadows, archival newsprint cream (#FFFDF5), canary yellow (#FACC15), signal scarlet (#EF4444), and cyan halftone (#06B6D4), the site pairs Bangers display lettering and procedural inline SVG Ben-Day dot patterns with an interactive Comic-Panel and Speech-Bubble Poster Creator (live exclamation and caption editing, halftone colorway swaps, starburst toggles, localStorage persistence, and crisp offline 2x PNG Canvas export), four silkscreen editions with ink-layer breakdowns, a Pop Art craft grammar showcase, and a playful gesture-gated Web Audio comic-pop toggle.

- Audience: Graphic-novel studios, independent screenprint collectives, playful brand designers, zine publishers, and frontend developers exploring bold Pop Art halftone interfaces.
- Tone: Punchy, witty, confident, and printmaker-authentic—celebrating ink registration, silkscreen mesh counts, halftone dot screens, and playful comic exclamations with strictly zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Newsprint Cream** `#FFFDF5` — High-key archival comic paper ground keeping thick black borders and ink colors electric
- **Pitch Ink Black** `#111111` — Signature 3px comic panel borders, hard offset shadows, Ben-Day outlines, and primary display ink (WCAG AAA on #FFFDF5)
- **Canary Yellow** `#FACC15` — Hero splash backdrop, jagged starburst fills, comic caption strips, and tactile accent highlights
- **Signal Scarlet** `#EF4444` — Primary CTA buttons, dramatic exclamation burst accents, and stacked headline drop shadows
- **Cyan Halftone** `#06B6D4` — Procedural Ben-Day dot patterns, secondary panel backdrops, and speech-bubble accent shading
- **Cobalt Press Blue** `#1D4ED8` — Deep graphic-novel contrast ink, edition plate markers, and high-visibility active tabs
- **Bubblegum Magenta** `#EC4899` — Alternate screenprint colorway swatch, pop badge accents, and playful halftone highlights
- **Charcoal Halftone Ink** `#262626` — Readable body paragraphs, print edition specifications, and dialogue caption text (WCAG AAA on #FFFDF5)

## Typography
- **Comic Display & Action Bursts** — Bangers (OFL), weights 400. Self-host the font files.
- **Panel Captions & Bold Studio UI** — Space Grotesk (OFL), weights 500/700. Self-host the font files.
- **Dialogue & Print Specs Body** — DM Sans (OFL), weights 400/500/700. Self-host the font files.

## Layout
- Spacing system: Crisp comic-page gutter architecture inside a max-w-[1280px] centered layout, 16px–24px sharp black-bordered panel gaps, 24px–32px internal panel padding, and 64px–88px vertical chapter spacing (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted Pop Art print artwork: procedural inline SVG Ben-Day dot screen patterns, multi-panel hero comic artwork with jagged starbursts and ink squeegee illustrations, live customizable SVG comic poster studio with offline 2x PNG Canvas export, and 4 bespoke SVG silkscreen edition plates—zero external photos or stock illustrations.

## Shapes
- Border radius: Comic brutalist clarity: sharp 0px–4px rectangular comic panels framed by 3px solid #111111 borders, crisp 9999px oval speech bubbles with SVG comic tails, and 2px hard-shadowed control pills. (token: `none`)

## Components
- 3px Comic Masthead & Pop SFX Header (Sticky 76px comic masthead inside max-w-[1280px]; folds cleanly on 390px mobile keeping logo, Pop SFX toggle, and mobile drawer toggle aligned in one crisp row with zero overflow.)
- Hero Multi-Panel Splash Spread & Live Action Burst (12-column comic-book gutter layout (6 cols splash typography / 6 cols 3-panel stacked SVG comic strip) inside max-w-[1280px]; stacks cleanly on 390px mobile with crisp 3px borders preserved and zero text clipping.)
- Interactive Comic-Panel & Speech-Bubble Poster Creator (12-column split press workbench (5 cols comic control panel / 7 cols centered live SVG poster preview) inside max-w-[1280px]; collapses to a crisp stacked mobile layout on 390px screens with full-width export actions.)
- Limited Silkscreen Editions & Ink Separation Inspector (4-column desktop / 2-column tablet / 1-column mobile 3px-bordered comic grid inside max-w-[1280px] with clean inline ink-plate separation drawer.)
- Pop Art Halftone Design Grammar & CMYK Ink Swatches (3-column hard-bordered specimen cards (24px gutters) over a responsive 6-swatch horizontal bar inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.)
- Print Collective Colophon & Footer (3-column crisp bordered footer inside max-w-[1280px]; stacks neatly on 390px mobile with zero overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 1962, 1965, 2024, 2025, 2026) or dates anywhere in visible front-end copy, issue stamps, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No soft blurry SaaS drop shadows or muted pastel beige; commit fully to crisp 3px solid #111111 comic borders, hard offset ink shadows, canary yellow (#FACC15), signal scarlet (#EF4444), and cyan halftone (#06B6D4).
- Don't: No low-contrast yellow text on white paper; keep all text legible in pitch black #111111 or charcoal #262626 on light/yellow panels, and pure white #FFFDF5 on scarlet/black buttons (WCAG AA/AAA).
- Don't: No real comic publishers, trademarked heroes, real artists' estates, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all print editions, colorways, poster presets, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Snappy tactile press detents (140ms cubic-bezier(0.2, 0.9, 0.3, 1)): buttons and comic panels shift down-right by 3px while collapsing their hard black offset shadow on press.
- Crisp instantaneous colorway and starburst morphs inside the live Poster Creator SVG preview, synchronized with the hero action burst.
- Subtle comic starburst micro-tilt and halftone badge bounce on hover that settle cleanly to static crisp states under prefers-reduced-motion.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted Pop Art print artwork: procedural inline SVG Ben-Day dot screen patterns, multi-panel hero comic artwork with jagged starbursts and ink squeegee illustrations, live customizable SVG comic poster studio with offline 2x PNG Canvas export, and 4 bespoke SVG silkscreen edition plates—zero external photos or stock illustrations.

## Tone
Punchy, witty, confident, and printmaker-authentic—celebrating ink registration, silkscreen mesh counts, halftone dot screens, and playful comic exclamations with strictly zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/pop-art-halftone-comic-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
