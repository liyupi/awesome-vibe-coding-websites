# Reading Log & Book Highlights App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel warm-paper mobile-first PWA reading log & book highlight notebook ([BRAND] for [READER_NAME], daily goal '[DAILY_GOAL]', '[STREAK_LABEL]'). Lets readers log daily pages in one tap, capture book passages with color margin tags, inspect a 12-week reading streak heatmap, browse curated bookshelves, and export all book quotes as clean Markdown — 100% persisted in localStorage.

- Audience: Avid nonfiction & fiction readers, researchers, book-club members, and indie builders designing high-retention mobile consumer PWAs.
- Goal: Deliver an ultra-tactile, calm mobile reading app that opens straight into today's book progress and quote capture without any clutter or fake iPhone chrome.
- Tone: Warm literary linen calm — tactile paper tones, crisp serif book titles, generous 48px touch targets, and zero distracting clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/literata (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/literata (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build as a true ZERO-BEZEL responsive mobile PWA: edge-to-edge native-feeling layout at 390x844 mobile with fixed bottom 4-tab dock (`Reading`, `Highlights`, `Shelf`, `Stats`), gracefully adapting to a clean centered multi-column desktop reader canvas at 1440x900 without any fake phone mockup border or black bezel.
  - Persist all books, logged pages, reading session history, and captured highlights in localStorage and provide real one-click Markdown highlights download/copy.

## Variables
- [BRAND] — Reading companion PWA name (default: "FolioMark"). Invented warm mobile reading app
- [BRAND_SLUG] — Lowercase domain handle (default: "foliomark"). Used in exported markdown filename
- [DAILY_GOAL] — Daily page target text (default: "30 pages / day"). Displayed in daily reading ring
- [READER_NAME] — Reader first name (default: "Clara"). Warm greeting in top bar
- [STREAK_LABEL] — Current reading habit streak (default: "14-Day Reading Streak"). Header habit badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/reading-log-book-highlights-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/reading-log-book-highlights-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
