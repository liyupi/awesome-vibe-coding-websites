# New Year Wallpapers Quote Poster Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A warm-gold festive New Year mobile/desktop wallpaper and annual motto poster studio crafted for [BRAND] ([EDITION_BADGE]). Built like an archival fine-press print studio brought to the browser, it combines 12 museum-grade typographic and geometric foil presets (Champagne Obsidian, Vermilion Lacquer, Ivory Gold Foil, Editorial Swiss, Celestial Ink, Emerald Silk, Porcelain & Cinnabar, Espresso Brass, Rosewood & Champagne, Slate Archival Grid, Warm Sand Sunburst, and Midnight Gold Leaf), live editing of Annual Word, Motto Quote, Attribution, ornament frames, alignment, and procedural metallic foil grain, accurate live preview switching cleanly across 9:19.5 Phone Lockscreen, 16:9 Desktop Wallpaper, and 3:4 Social Cover aspect ratios, and genuine offline watermark-free 2x PNG download rendered via HTML Canvas using self-hosted fonts. All presets, curated word/quote banks, specimens, and copy live in one clean src/content.ts file.

- Audience: Designers, founders, writers, and creators making refined New Year phone lockscreens, desktop wallpapers, and printable annual motto posters.
- Goal: Deliver an immediate, high-craft creative studio where anyone can compose and download museum-quality, watermark-free 2x PNG wallpapers and motto posters offline in seconds across phone, desktop, and print formats.
- Tone: Tactile, fine-press, luminous, and composed — evoking hot-foil printmaking, warm cotton paper, and collector stationery with zero startup clichés or hardcoded calendar dates.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the static studio runs from any subpath without source maps.
  - Import self-hosted Fontsource faces in src/main.tsx: Cormorant Garamond (400, 500, 600, 700, 400-italic, 600-italic), Newsreader (400, 500, 600, 400-italic), DM Sans (400, 500, 600), and JetBrains Mono (400, 500), and await document.fonts.ready before initial canvas render and PNG export.
  - Implement a single deterministic canvas rendering engine in src/lib/posterCanvas.ts that draws both the live preview canvas and full-resolution 2x export canvases (9:19.5 at 1170x2532, 16:9 at 2560x1440, 3:4 at 1800x2400) using exclusively local fonts, procedural offscreen grain tiles, and vector canvas paths so canvas.toBlob('image/png') never taints and works 100% offline.
  - Store all 12 curated presets, 8 curated annual words, 6 evergreen motto quotes, 3 featured gallery specimens, and studio UI labels inside a single typed src/content.ts module.
  - Persist current studio customization state and workbench light/dark mode in localStorage, and include a crisp @media print stylesheet that prints the active poster cleanly with studio UI controls hidden.

## Variables
- [BRAND] — Print studio name (default: "GildPress Studio"). Fictional fine-press wallpaper and poster studio name shown in the top bar and colophon.
- [EDITION_BADGE] — Evergreen edition stamp (default: "New Year Edition · Issue No. 01"). Evergreen edition line printed in the studio header and optional poster seal without hardcoded calendar years.
- [DEFAULT_WORD] — Initial annual word on the poster canvas (default: "LUMINOUS"). Single inspiring display word rendered on initial load.
- [DEFAULT_QUOTE] — Initial annual motto quote (default: "Begin softly, build with care, and let quiet discipline outlast the noise."). Evergreen annual motto rendered beneath the annual word on initial load.
- [DEFAULT_ATTRIBUTION] — Initial poster attribution or edition line (default: "CHAPTER ONE · ATELIER NOTE"). Small-caps mono credit or chapter line rendered at the base of the poster.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-wallpapers-quote-poster-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-wallpapers-quote-poster-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-wallpapers-quote-poster-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
