# New Year Editorial Digital Desk Magazine

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade inaugural New Year digital editorial magazine and annual essay showcase built for [BRAND] ([ISSUE_LABEL]). Designed like a collectible fine-press desk almanac brought to the browser, it opens with a foil-embossed serif masthead cover anchored by a bespoke engraved astronomical-botanical SVG cover plate, continues through an editor's opening letter and four richly typeset long-form essays with interactive clickable margin annotations, pull-quotes, and four unique bespoke SVG chapter plates, and closes with an interactive reader's seasonal ledger and archival colophon. Includes a persistent reading-progress hairline bar, a slide-out architectural Table of Contents drawer, an Ivory / Sepia / Obsidian Night reading-mode switcher persisted in localStorage, a prose type-scale toggle, a clean @media print monograph stylesheet, and single-file content architecture in src/content.ts.

- Audience: Founders, design studios, literary editors, essayists, and independent creators publishing an annual New Year monograph, manifesto, or collector's digital magazine.
- Goal: Deliver an unhurried, tactile editorial reading experience that feels like a $50 fine-press print edition on desktop and mobile while remaining effortlessly editable via src/content.ts and printable to a clean PDF booklet.
- Tone: Reflective, cultured, precise, and warmly celebratory — reminiscent of collector print quarterlies and fine-press letterpress monographs, completely free of startup hype or hardcoded calendar dates.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the static output runs cleanly from any subpath without source maps.
  - Import self-hosted Fontsource faces in src/main.tsx: Cormorant Garamond (400, 500, 600, 700, 400-italic, 600-italic), Newsreader (400, 500, 600, 400-italic), DM Sans (400, 500, 600), and JetBrains Mono (400, 500).
  - Define three semantic CSS custom-property themes on :root / [data-theme='ivory' | 'sepia' | 'night'] in src/index.css (--paper, --surface, --ink, --ink-muted, --gold, --gold-bright, --vermilion, --rule, --plate-bg) with smooth 240ms color transitions and a subtle inline SVG feTurbulence paper-grain overlay at 3% opacity.
  - Centralize every editorial string, masthead field, cover teaser, editor's letter, essay paragraph, inline annotation anchor, margin note, pull-quote, chapter metadata, desk ledger defaults, and colophon credit inside one typed src/content.ts module.
  - Include a dedicated @media print stylesheet in src/index.css that hides interactive chrome (top reading bar, TOC drawer, theme controls, progress bar), forces archival charcoal ink on white paper, formats margin annotations visibly as numbered editorial notes, and sets break-inside: avoid on SVG plates, pull-quotes, and chapter headings.

## Variables
- [BRAND] — Publication masthead name (default: "Halcyon Almanac"). Fictional editorial magazine or studio publication title displayed on the embossed foil cover, sticky header, and colophon.
- [ISSUE_LABEL] — Evergreen issue and edition line (default: "Almanac Issue No. 01 · New Year Edition"). Evergreen edition line using issue numbers or seasonal labels without hardcoded calendar years.
- [COVER_HEADLINE] — Cover feature headline (default: "The Architecture of Fresh Beginnings"). Main display theme headline set beneath the foil masthead on the inaugural cover spread.
- [EDITOR_NAME] — Editor-in-chief name (default: "Eleanor Vance-Moreau"). Fictional editor signature for the opening letter and print colophon.
- [CITY_EDITION] — Editorial desk locations (default: "Geneva & Kyoto Desk"). Publication bureau imprint shown on the cover folio bar and archival colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-editorial-digital-desk-magazine in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-editorial-digital-desk-magazine?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-editorial-digital-desk-magazine · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
