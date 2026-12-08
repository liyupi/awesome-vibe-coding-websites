# Vinyl Record Sleeve Label Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile 12-inch vinyl LP record cover, Japanese obi-strip, and center disc label studio for [BRAND] preloaded with '[DEFAULT_ALBUM]' by [DEFAULT_ARTIST] ([CATALOG_NO]). Features 6 procedural cover archetypes, a live peeking spinning vinyl preview, Front/Back/Label views, and authentic offline 2x HTML5 Canvas PNG export.

- Audience: Independent musicians, electronic producers, DJs, playlist makers, and editorial graphic designers.
- Goal: Let anyone craft iconic, collectible-grade 12-inch vinyl artwork, obi strips, and disc labels in seconds and download print-ready 2x square PNGs completely offline.
- Tone: Tokyo & Zurich indie record-pressing house — tactile archival cardboard, bold offset jazz colorcraft, loving print detail.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/space-grotesk (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement a genuine offscreen HTML5 Canvas 2x PNG export engine (2000×2000 px crisp square PNG) that faithfully renders whichever view is active (Front 12" Sleeve with optional Obi Strip & subtle vintage ring wear, Back Tracklist Sleeve, or Circular Center Vinyl Label).

## Variables
- [BRAND] — Vinyl cover studio name (default: "GroovePress"). Invented record-sleeve design tool
- [BRAND_SLUG] — Export filename prefix (default: "groovepress"). Prefix for downloaded PNGs
- [DEFAULT_ARTIST] — Preloaded artist name (default: "KAIRO ENSEMBLE"). Invented jazz/ambient artist
- [DEFAULT_ALBUM] — Preloaded album title (default: "SOLAR DRIFT SESSIONS"). Invented LP album title
- [CATALOG_NO] — Preloaded vinyl catalog code (default: "CAT. NO. GP-037 · STEREO 33⅓"). No calendar years; archival catalog code
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vinyl-record-sleeve-label-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vinyl-record-sleeve-label-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vinyl-record-sleeve-label-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
