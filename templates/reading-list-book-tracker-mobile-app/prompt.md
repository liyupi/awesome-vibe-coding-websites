# Reading List Book Tracker Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A warm, responsive zero-bezel reading list and book progress tracker PWA called [BRAND] tailored for [READER_NAME]. Combines custom SVG typographic book-spine & hardcover art with effortless page logging, interactive reading goal rings ([YEARLY_GOAL] books goal), saved passage/quote cards, shelf filters (including [FAVORITE_SHELF]), and instant offline localStorage persistence.

- Audience: Daily readers, nonfiction learners, and book-club members seeking a calm, distraction-free personal library tracker.
- Goal: Make logging pages, capturing favorite passages, and picking the next book feel as satisfying as sliding a cloth bookmark into a hardcover volume.
- Tone: Literary, warm, calm, and tactile — zero noisy social metrics or algorithmic clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/newsreader (400, 500, 600, 700, italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx
  - Store pre-populated fictional book catalog, saved quotes, reading sessions, and shelf presets in src/content.ts, and encapsulate localStorage persistence in src/storage.ts
  - Never draw a fake phone bezel or device frame — render full-bleed responsive PWA layouts with a fixed bottom tab bar on <768px mobile and a crisp 240px left bookcloth navigation rail + multi-column workspace on >=768px desktop

## Variables
- [BRAND] — Reading tracker app name (default: "FolioShelf"). Invented personal book app name
- [READER_NAME] — Reader first name (default: "Clara"). Personalized greeting name
- [YEARLY_GOAL] — Annual book target count (default: "24"). Numeric target for reading goal ring
- [FAVORITE_SHELF] — Featured custom shelf label (default: "Essays & Craft"). Custom tag/collection shelf
- [DAILY_TARGET] — Daily reading cadence target (default: "25 min / day"). Shown on streak widget
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/reading-list-book-tracker-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Linen `#F6F1E7` — Primary full-bleed reading canvas background
- Cream Paper `#FFFDF8` — Elevated book cards, quote sheets, and modal drawers
- Deep Forest Cloth `#1B4332` — Primary brand accent, active navigation rail pill, primary buttons, and goal ring fill
- Spine Vermilion `#C84B31` — Secondary tactile bookmark accent, streak flame badge, and current-page slider thumb
- Mustard Bookmark `#D4A017` — Star ratings, quote highlight bar, and milestone accents
- Charcoal Ink `#1E2421` — Primary serif titles and crisp body typography
- Stone Muted `#5C645E` — Author names, page counts, and reading pace labels
- Bookbinder Rule `#E3DAC9` — Hairline borders and shelf dividers

### Typography
- Book titles, saved quotes & welcome display: Newsreader (OFL), weights 400/500/600/700
- UI controls, shelves & session logs: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Page counts, percentages & streak counters: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Responsive 3-breakpoint PWA shell: <768px full-bleed mobile app with sticky header, touch-friendly 64px bottom tab bar (>=44px tap targets), and slide-up drawers; >=768px 240px left sidebar rail + spacious main reading desk and live book inspector.
- Radius: 10px crisp hardcover cards, 4px book-cover corners with subtle spine groove shadow, and 999px filter chips.
- Motion: Smooth SVG circular progress ring animation when logging new pages (instant under prefers-reduced-motion)
- Motion: Tactile lift on SVG cloth book covers on hover and crisp slide-up drawer when logging pages or adding a new title
- Imagery: Rich, custom-designed SVG editorial hardcover book covers for every fictional book (distinct cloth colors, foil-style geometric motifs, spine creases, and serif title typesetting) — zero external cover URLs or broken stock images.

## Pages & Sections
### [BRAND] — Reading List & Book Tracker (`index.html`)
1. **Adaptive PWA Navigation (Bottom Tabs on Mobile / Left Rail on Desktop)** — 4 clear destinations: 1) Reading Now (active desk + quick page logger), 2) Library (all shelves: Currently Reading, Up Next, Finished, [FAVORITE_SHELF]), 3) Quotes (captured passages & margin notes), and 4) Stats (reading goal ring, weekly pages chart, genre breakdown). Persistent '+ Add Book' action button opens a clean creation drawer to add new titles directly into localStorage.
   Layout: Fixed 4-tab bottom bar on <768px mobile; persistent 240px Deep Forest Cloth-accented sidebar rail on >=768px desktop with zero fake device bezels.
2. **View 1 — Reading Desk & Live Page-Progress Logger** — Welcomes [READER_NAME] with a compact top Telemetry Strip: Annual Goal Ring (e.g., 14 / [YEARLY_GOAL] books completed), 12-Day Reading Streak badge ([DAILY_TARGET]), and Total Pages Logged this month. Below sits the Featured Currently Reading Deck (3 realistic fictional books with custom SVG cloth covers, current page / total pages progress bars, and direct '+15 pp' quick-increment buttons plus a 'Log Session' modal slider that updates page count, auto-promotes completed books to Finished with a subtle celebration toast, and records reading minutes).
   Layout: Top 3-card compact KPI strip above a rich Currently Reading hero card stack + right-side quick session log / up-next preview on desktop.
3. **View 2 — Full Library & Shelf Filter Grid** — Pre-populated with 12 completely original fictional books across Literary Fiction, Architecture & Craft, Science Essays, and Biography. Includes live search input, shelf status tabs ('All', 'Reading', 'Up Next', 'Finished', '[FAVORITE_SHELF]'), and a 'Grid / Spine Shelf' visual view switcher (Spine Shelf displays books standing upright side-by-side like a tactile wooden bookshelf!). Clicking any book opens its Book Detail Sheet where users update status, set a 1–5 Mustard Bookmark star rating, adjust page progress, or delete/edit notes.
   Layout: Filter toolbar + responsive 3–4 column book cover grid (or horizontal wooden spine shelf view) with interactive detail inspector.
4. **View 3 — Saved Quotes & Margin Notes** — Editorial gallery of 6 pre-saved book passages styled like creamy index cards with Mustard Bookmark left rules, Newsreader italic typography, book title, page citation, and topic tag. Includes a '+ Save Passage' form drawer linking to any book in the library and a one-click 'Copy Quote' button.
   Layout: 2-column masonry-style index card grid on desktop, single-column reading stream on mobile.
5. **View 4 — Personal Reading Analytics & Goal Editor** — Visualizes reading rhythm purely offline via custom SVG charts: 1) Adjustable Annual Goal Ring (users can increment/decrement their [YEARLY_GOAL] live), 2) 14-Day Pages-Per-Day vertical bar chart in Deep Forest Cloth & Spine Vermilion, 3) Genre Distribution horizontal stacked bar, and 4) Reading Pace summary (Avg Pages/Day, Est. Days to Finish Current Book, Export Library JSON backup button).
   Layout: 2x2 spacious editorial analytics bento grid.

## Assets
- font: Self-hosted via @fontsource/newsreader, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono
- icon: lucide-react (ISC license) for shelf tabs, bookmarks, stars, timers, and drawer controls
- image: Custom bespoke SVG cloth hardcover book covers and wooden spine-shelf artwork rendered purely in code with zero external URLs

## Don'ts
- Always set base: './' in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
- NEVER draw a fake phone frame or device bezel around the PWA — the browser viewport itself IS the app.
- No backend, external book-cover APIs (no OpenLibrary/Google Books hotlinks), CDN scripts, or Google Fonts links — persist all books, progress updates, quotes, and goals in localStorage.
- No source maps in production build (build.sourcemap: false) and keep dist/ under 20 MB.
- Never reference real book tracking brands or copyrighted book titles (no Goodreads, StoryGraph, Kindle, Libby, Audible, or real bestsellers — invent 12 memorable fictional books and authors).
- Never display specific calendar years anywhere in reading goals, logs, or footers (use 'This Year Goal', 'This Month', 'Last 14 Days').
- Never load into an empty library; always ship with rich realistic pre-populated books, progress, and quotes, zero horizontal overflow on 390x844 mobile, and zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/reading-list-book-tracker-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
