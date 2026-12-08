# Social Media Carousel Slide Designer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A fast, offline-first visual carousel creator studio called [BRAND], pre-loaded with a polished 6-slide carousel authored by [AUTHOR_NAME] ([AUTHOR_HANDLE]) on '[DECK_TOPIC]'. Lets creators edit slide copy, switch between 6 distinct designer palettes and 5 structured slide layouts, toggle 4:5 vs 1:1 dimensions, and export crisp 2x PNG files purely in the browser via HTML5 Canvas.

- Audience: Founders, indie hackers, developer advocates, B2B marketers, and newsletter authors publishing visual carousels without paying for bloated cloud design tools.
- Goal: Take a creator from raw idea to crisp, publication-ready 1080x1350 (4:5) or 1080x1080 (1:1) carousel PNGs in under two minutes completely offline.
- Tone: Crisp studio utility — tactile creative tool aesthetic where the artwork stage commands center focus.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/bricolage-grotesque (500, 600, 700, 800), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so canvas font rendering works 100% locally without tainting
  - Implement a dedicated pure HTML5 2D Canvas slide renderer in src/canvasExporter.ts that faithfully draws every slide layout (Cover Hook, Big Stat, Split Comparison, Code Snippet, Closing CTA), theme background, decorative grid/accents, wrapped typography, slide counter, and author footer at exact 1080x1350 (4:5) or 1080x1080 (1:1) resolution and downloads a real .png via canvas.toBlob()
  - Store starter 6-slide carousel deck and 6 theme definitions in src/content.ts keyed off [BRAND], [AUTHOR_NAME], [AUTHOR_HANDLE], [DECK_TOPIC], and [CTA_LABEL], with localStorage draft persistence in src/storage.ts

## Variables
- [BRAND] — Studio app name (default: "SwipeCraft"). Invented carousel studio brand
- [AUTHOR_NAME] — Creator display name (default: "Maya Lin"). Shown in slide footer
- [AUTHOR_HANDLE] — Creator handle (default: "@mayabuilds"). Shown in slide footer
- [DECK_TOPIC] — Default slide 1 headline (default: "7 Pricing Page Tweaks That Doubled Conversions"). Pre-loaded cover slide title
- [CTA_LABEL] — Closing slide CTA text (default: "Save this playbook & share with a founder"). Shown on final CTA slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/social-media-carousel-slide-designer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/social-media-carousel-slide-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/social-media-carousel-slide-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
