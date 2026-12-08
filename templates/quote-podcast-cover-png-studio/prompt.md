# Quote & Podcast Cover PNG Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG editorial pull-quote & podcast episode cover studio ([BRAND], sample show '[SAMPLE_SHOW]', '[SAMPLE_EP]', quote '[SAMPLE_QUOTE]'). Pairs 5 museum-grade bookcloth/obsidian/newsprint themes with generative acoustic waveform bars, 3 social/cover aspect ratios, and pixel-faithful offline 2x PNG + standalone SVG export.

- Audience: Podcast producers, newsletter writers, nonfiction authors, founder communicators, and audio storytellers.
- Goal: Create unmistakable book-editorial quote cards and crisp podcast episode art in 20 seconds without fighting generic social templates.
- Tone: Warm literary monograph studio — crisp serif quotation marks, calm proofing desk neutrality, and surgical offline export speed.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a shared deterministic SVG generator (`src/lib/quoteRenderer.ts`) with smart multi-line typography wrapping, subtle quotation mark ornaments, and seeded generative waveform bars so the live preview, standalone `.svg` download, and offscreen 2x HTML5 Canvas `.png` export match 100% with zero text clipping across Square, Widescreen, and Portrait layouts.
  - Persist saved cards in localStorage and include 6 curated one-click starter cards.

## Variables
- [BRAND] — Quote & cover studio name (default: "PressQuote"). Invented editorial visual-asset studio
- [BRAND_SLUG] — Lowercase domain handle (default: "pressquote"). Used in exported PNG/SVG filename
- [SAMPLE_SHOW] — Default podcast or publication title (default: "The Material Craft Dispatch"). Editable show/publication header
- [SAMPLE_EP] — Default episode / issue label (default: "Ep. 34 · 38 min · Season III"). Editable metadata pill without years
- [SAMPLE_QUOTE] — Default featured pull-quote text (default: "Taste is simply knowing which ten details to remove so the essential two can breathe."). Editable centerpiece quotation
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/quote-podcast-cover-png-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/quote-podcast-cover-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/quote-podcast-cover-png-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
