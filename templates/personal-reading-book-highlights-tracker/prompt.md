# Personal Reading Book Highlights Tracker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a true zero-bezel responsive mobile-first reading companion and book highlights tracker PWA in a warm archival literary bookbinder aesthetic, featuring an interactive bookshelf with code-drawn covers, live reading pace estimator, searchable highlight cards, spaced-review recall deck, offline Canvas quote-poster PNG generator, and localStorage Markdown export.

- Audience: Avid readers, writers, researchers, and students who want an offline-first sanctuary for logging reading progress, organizing book quotes, reviewing insights daily, and exporting shareable quote posters or Markdown digests.
- Goal: Deliver a tactile, calm, immediately populated reading app that feels native on a 390px phone via bottom tabs and bottom sheets while scaling seamlessly into a spacious left-rail multi-column editorial workspace on desktop—with zero fake device bezels and full localStorage persistence.
- Tone: Warm archival bookshop and fine literary press: tactile linen paper, deep library emerald binding, crisp serif passages, calm focus, and effortless daily ritual.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds run from any subdirectory without exposing source maps.
  - Import @fontsource/newsreader (400, 500, 600, 700, plus 400 italic for literary quotes), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Keep [BRAND], [READER_NAME], [ANNUAL_GOAL_BOOKS], [DEFAULT_PACE_WPM], [TAGLINE], and the 6 pre-populated 100% fictional books with 12 original highlights centralized in src/content.ts.
  - Encapsulate all localStorage persistence, reading-streak updates, spaced-review card states, and mock sync/export helpers inside a single clearly named src/lib/storageAdapter.ts file.
  - Implement procedural editorial SVG book cover artwork in src/components/BookCoverSvg.tsx using geometric bookbinding motifs, embossed spine creases, and color palettes derived per book—zero external images.
  - Implement offline high-DPI 2x Canvas quote-poster rendering (.png) and clean Markdown vault generation (.md) in src/lib/posterExport.ts using only locally loaded fonts and vector canvas paths so canvas export never taints.
  - Sync the four primary app views (Shelf, Highlights, Review Deck, Quote Studio & Export) to hash navigation (#/shelf, #/highlights, #/review, #/studio, defaulting cleanly to Shelf on index.html) and include prefers-reduced-motion fallbacks in src/index.css.

## Variables
- [BRAND] — App Name (default: "Marginia"). Short invented literary app name shown in the navigation rail, mobile header, and optional quote-poster footer.
- [READER_NAME] — Reader Profile Name (default: "Clara Lindholm"). Fictional reader name shown in the sanctuary greeting and exported Markdown digest.
- [ANNUAL_GOAL_BOOKS] — Reading Cycle Goal (default: "24"). Target book count for the active reading cycle (display as 'Cycle Goal', without attaching a calendar year).
- [DEFAULT_PACE_WPM] — Default Reading Speed (WPM) (default: "240"). Starting words-per-minute value for the live reading pace and time-remaining estimator.
- [TAGLINE] — Companion Subtitle (default: "Keep every passage worth returning to."). Short editorial motto displayed under the brand mark in the desktop navigation rail.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/personal-reading-book-highlights-tracker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/personal-reading-book-highlights-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/personal-reading-book-highlights-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
