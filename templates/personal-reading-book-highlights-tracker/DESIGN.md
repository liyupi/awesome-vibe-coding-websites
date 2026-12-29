---
name: "Personal Reading Book Highlights Tracker"
rounded: "full"
colors:
  archival_cotton_paper: "#F6F0E4"
  press_vellum_card: "#FFFDF7"
  library_forest_emerald: "#14453D"
  bookbinder_vermilion: "#C84B31"
  ochre_highlighter_gold: "#D89B28"
  prussian_margin_blue: "#2B5876"
  charcoal_letterpress_ink: "#1F1C18"
  warm_umber_muted: "#635A4E"
typography:
  editorial_headings_literary_quotes: { family: "Newsreader", weights: [400, 500, 600, 700] }
  app_navigation_controls_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  page_counters_wpm_markdown_preview: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "8px mobile-first rhythm: 16px outer padding on mobile (<768px) with 84px bottom clearance above the fixed tab bar; 32px workspace padding and 24px grid gutters on desktop beside a 256px left navigation rail (80px compact icon rail at 768–1023px)."
radius: "16px spotlight banners and modals, 12px editorial cards and bottom-sheet top corners (20px top radius on mobile sheets), 8px book covers with crisp 2px left spine edge, and full-round pills for tags and status chips."
---

# Personal Reading Book Highlights Tracker — Design System

## Overview
Build [BRAND], a true zero-bezel responsive mobile-first reading companion and book highlights tracker PWA in a warm archival literary bookbinder aesthetic, featuring an interactive bookshelf with code-drawn covers, live reading pace estimator, searchable highlight cards, spaced-review recall deck, offline Canvas quote-poster PNG generator, and localStorage Markdown export.

- Audience: Avid readers, writers, researchers, and students who want an offline-first sanctuary for logging reading progress, organizing book quotes, reviewing insights daily, and exporting shareable quote posters or Markdown digests.
- Tone: Warm archival bookshop and fine literary press: tactile linen paper, deep library emerald binding, crisp serif passages, calm focus, and effortless daily ritual.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Cotton Paper** `#F6F0E4` — Primary app canvas with delicate fine-paper grain feel and warm literary legibility
- **Press Vellum Card** `#FFFDF7` — Elevated highlight quote cards, book sheets, spaced-review cards, and drawers framed by #DFD4BE hairlines
- **Library Forest Emerald** `#14453D` — Bold primary structural anchor for the desktop left navigation rail, hero currently-reading spotlight card, active tab pills, and primary buttons (#1B5B50 hover)
- **Bookbinder Vermilion** `#C84B31` — Strong secondary terracotta accent featured in the first screen for the reading streak flame badge, review-due pill, vermilion quote markers, and '+ Capture' CTA
- **Ochre Highlighter Gold** `#D89B28` — Warm golden highlight ribbon, reading pace progress bar fill, and starred favorite quote indicator
- **Prussian Margin Blue** `#2B5876` — Cool archival ink accent for 'Craft & Systems' quote tags and secondary book cover themes
- **Charcoal Letterpress Ink** `#1F1C18` — Primary heading and body typography on light paper surfaces (>12:1 contrast)
- **Warm Umber Muted** `#635A4E` — Author bylines, chapter/page indices, inactive tab labels, and helper captions (WCAG AA compliant)

## Typography
- **Editorial Headings & Literary Quotes** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **App Navigation, Controls & Notes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Page Counters, WPM & Markdown Preview** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 8px mobile-first rhythm: 16px outer padding on mobile (<768px) with 84px bottom clearance above the fixed tab bar; 32px workspace padding and 24px grid gutters on desktop beside a 256px left navigation rail (80px compact icon rail at 768–1023px).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG and Canvas visuals: six bespoke editorial geometric/botanical SVG book covers with linen spine folds, circular progress rings, weekly streak markers, Canvas-rendered quote posters, and Lucide vector icons.

## Shapes
- Border radius: 16px spotlight banners and modals, 12px editorial cards and bottom-sheet top corners (20px top radius on mobile sheets), 8px book covers with crisp 2px left spine edge, and full-round pills for tags and status chips. (token: `full`)

## Components
- Zero-Bezel Responsive App Shell (Full-viewport CSS grid/flex app shell (min-h-screen, zero horizontal overflow at 390px and 1440px). Creation forms ('+ Capture Highlight' and '+ Add Book') open as slide-up bottom sheets on mobile and centered editorial dialogs on desktop.)
- Currently Reading Spotlight & Live Pace Estimator (Full-width rounded-2xl spotlight banner at the top of the workspace; 2-column horizontal split on tablet/desktop (book cover + title + progress controls on left, live pace metrics + actions on right) stacking into an airy vertical card on 390px mobile.)
- Reading Streak & Weekly Rhythm Strip (3-column equal grid on desktop, 2+1 grid on tablet, and compact stacked cards on mobile.)
- Interactive Fictional Bookshelf & Book Inspector (3-column shelf grid on desktop (1440px), 2-column grid on tablet, and crisp 1-column horizontal book rows on 390px mobile so covers, titles, and progress bars never crowd or truncate awkwardly.)
- Search Bar, Color Marker & Tag Filter Bar (Full-width editorial filter bar with flex-wrapped controls on desktop and a clean horizontal pill strip + filter sheet button on mobile so zero overflow occurs.)
- Editorial Highlight Quote Cards & Quick Capture Sheet (2-column editorial card grid on desktop, single airy column on mobile with >= 44px icon button hit areas and clear visual hierarchy.)

## Do's and Don'ts
- Don't: NEVER draw a fake phone bezel, device frame, notch, or mobile mockup wrapper around the app on desktop or tablet—the browser viewport itself IS the responsive PWA.
- Don't: No backend, server API routes, authentication, analytics, or third-party external CDN requests anywhere in the build.
- Don't: Never load fonts from Google Fonts or other CDNs; self-host every font via @fontsource packages.
- Don't: Never use real published book titles, real author names, real ISBNs, or copyrighted literary quotes—every pre-populated book, author, and highlight passage must be 100% original fiction.
- Don't: Never reference or display logos, trademarks, or sync branding of third-party e-reader or book-tracking platforms.
- Don't: Never display calendar years, dates, or timestamps anywhere in the UI, streak strip, quote cards, or Markdown export (use relative counts like '14-day streak', 'Mon–Sun', and 'Cycle Goal' instead).
- Don't: Never write 'VibeFather' anywhere inside the demo UI (except the optional [CREDIT] footer link when provided).
- Don't: Never use href='./' for links; use hash routes ('#/shelf', '#/highlights', '#/review', '#/studio') or href='#' for interactive links.
- Don't: Never leave the initial screen empty; pre-populate the shelf, highlights, streak, and review deck with rich fictional data persisted cleanly to localStorage via src/lib/storageAdapter.ts.
- Don't: Never emit source maps in production (build.sourcemap must be false) and never copy src/ into dist/.
- Don't: Never cause horizontal page overflow at 390×844 mobile or 1440×900 desktop, keep every mobile tab and sheet control >= 44px touch target, and respect prefers-reduced-motion.

## Motion
- Smooth 220ms view transitions when switching between Shelf, Highlights, Review Deck, and Quote Studio without hiding content behind scroll clip-paths.
- Tactile book-cover hover tilt and subtle warm paper shadow lift (translateY -3px, 180ms ease-out) on bookshelf cards.
- Spring-eased slide-up bottom sheets on mobile (<768px) and slide-over inspector panels on desktop (>=768px) for capturing highlights or updating reading progress.
- Spaced-review recall card reveal and directional dismiss transitions (240ms spring ease) when marking passages Review Again, Keep Active, or Mastered.
- Full prefers-reduced-motion support reducing all slides and flips to clean instant opacity transitions.

## Imagery
100% code-drawn SVG and Canvas visuals: six bespoke editorial geometric/botanical SVG book covers with linen spine folds, circular progress rings, weekly streak markers, Canvas-rendered quote posters, and Lucide vector icons.

## Tone
Warm archival bookshop and fine literary press: tactile linen paper, deep library emerald binding, crisp serif passages, calm focus, and effortless daily ritual.

---
— Prompt by VibeFather · https://vibefather.ai/t/personal-reading-book-highlights-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
