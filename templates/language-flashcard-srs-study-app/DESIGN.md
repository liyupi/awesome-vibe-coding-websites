---
name: "Spaced-Repetition Language Study App"
rounded: "full"
colors:
  warm_parchment: "#F5F1E8"
  linen_card: "#FBF9F4"
  archival_cream: "#EBE4D5"
  letterpress_rule: "#D6CCBA"
  sumi_ink: "#1B1917"
  slate_graphite: "#5C574F"
  vermilion_stamp: "#C8402C"
  prussian_cobalt: "#1F4B7A"
  forest_sage: "#2D6A4F"
  ochre_ink: "#B87314"
typography:
  vocabulary_headwords_editorial_headings_book_titles: { family: "Newsreader", weights: [400, 500, 600, 700] }
  ui_navigation_controls_translations_notes: { family: "DM Sans", weights: [400, 500, 600, 700] }
  sm_2_intervals_ipa_phonetics_shortcuts_chart_axes: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "8px editorial rhythm; mobile screens use 16px outer margins, generous 16px vertical rhythm, and 84px bottom clearance above the fixed bottom tab bar; tablet and desktop pair a fixed 252px Archival Cream left rail with a 28px–36px padded max-w-[1220px] fluid study workspace and 24px split gutters."
radius: "18px on the centerpiece 3D vocabulary flashcard, 14px on primary panels and drawers, 10px on SM-2 rating buttons and inputs, 6px on heatmap squares, and 9999px pill caps on deck tags and phonetic chips."
---

# Spaced-Repetition Language Study App — Design System

## Overview
A focused, warm-paper editorial spaced-repetition (SRS) language study web application built for [BRAND]. It combines tactile 3D-flip vocabulary cards across Japanese, Spanish, French, and German decks with genuine SM-2 Again/Hard/Good/Easy interval scheduling, procedural Web Speech pronunciation playback with a toggleable phonetic and syllable breakdown, an interactive SVG forgetting-and-retention curve paired with a 10-week rolling review heatmap, and a complete deck editor with JSON import/export and localStorage persistence. Delivered as a true three-breakpoint responsive mobile-first web app with a mobile bottom tab bar and an adaptive tablet/desktop editorial rail — never enclosed in a fake phone frame.

- Audience: Self-directed language learners, polyglots, university students, and educators seeking a calm, distraction-free, offline-capable spaced-repetition study studio.
- Tone: Calm, literary, attentive, and archival — crisp letterpress clarity, tactile paper depth, zero cartoon mascots, and zero gamified noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Parchment** `#F5F1E8` — Primary full-viewport archival paper canvas background
- **Linen Card** `#FBF9F4` — Elevated 3D flashcard front/back surfaces, editor panels, and active reading cards
- **Archival Cream** `#EBE4D5` — Left editorial navigation rail, card-stack underlayers, recessed control wells, and zero-review heatmap cells
- **Letterpress Rule** `#D6CCBA` — 1px bookbinding borders, table dividers, chart gridlines, and subtle card edges
- **Sumi Ink** `#1B1917` — Primary vocabulary headwords, headings, and crisp editorial copy (WCAG AAA contrast on Warm Parchment and Linen Card)
- **Slate Graphite** `#5C574F` — Secondary labels, IPA phonetics, example translations, axis ticks, and inactive icons (WCAG AA contrast >= 6.2:1)
- **Vermilion Stamp** `#C8402C` — Primary editorial accent: brand seal, active streak stamp, Again SM-2 rating button, and unreviewed forgetting decay curve
- **Prussian Cobalt** `#1F4B7A` — Secondary editorial accent: active navigation bar, Good SM-2 rating button, pronunciation audio button, and SM-2 reinforced retention curve
- **Forest Sage** `#2D6A4F` — Easy SM-2 rating button, mastered card status pill, and peak daily review heatmap intensity
- **Ochre Ink** `#B87314` — Hard SM-2 rating button, learning-queue badge, and phonetic stress highlight

## Typography
- **Vocabulary headwords, editorial headings & book titles** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **UI navigation, controls, translations & notes** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **SM-2 intervals, IPA phonetics, shortcuts & chart axes** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 8px editorial rhythm; mobile screens use 16px outer margins, generous 16px vertical rhythm, and 84px bottom clearance above the fixed bottom tab bar; tablet and desktop pair a fixed 252px Archival Cream left rail with a 28px–36px padded max-w-[1220px] fluid study workspace and 24px split gutters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn editorial vector craft and typography — no photographs, no mascots, and no fake phone hardware bezels. Signature visual anchors include the layered 3D Linen Card paper stack with fine corner index marks, bespoke inline SVG Vermilion-and-Cobalt bookplate emblem, inline SVG pitch-accent and pronunciation waveform indicator, interactive SVG Ebbinghaus forgetting-and-retention curve chart, and the 10-week Archival-to-Forest-Sage daily review heatmap.

## Shapes
- Border radius: 18px on the centerpiece 3D vocabulary flashcard, 14px on primary panels and drawers, 10px on SM-2 rating buttons and inputs, 6px on heatmap squares, and 9999px pill caps on deck tags and phonetic chips. (token: `full`)

## Components
- Adaptive Editorial App Shell & Multi-Deck Rail (Full-bleed Warm Parchment (#F5F1E8) viewport layout (100% width, min-h-screen) with ZERO fake phone bezel or device mockup. Mobile (< 768px): calm sticky 56px top header bar with [BRAND] mark, active deck switcher pill, sound toggle, and compact goal pill, paired with a fixed 68px bottom tab bar (4 equal columns, >= 48px touch targets, safe-area inset padding, Prussian Cobalt active icon and top indicator bar). Tablet & Desktop (>= 768px): persistent 252px Archival Cream (#EBE4D5) left editorial rail with 1px Letterpress Rule border, brand colophon, 4 nav items, inline Quick Deck switcher list with due badges, daily review progress bar, and sound toggle; right side is a clean scrollable workspace with zero horizontal overflow at 390px and 1440px.)
- Tactile 3D-Flip Vocabulary Flashcard Stage (Hero Anchor) (Occupies 8 of 12 columns on desktop (>= 1024px) and full width on mobile (< 768px). The 3D flashcard uses a responsive generous height (min-h-[340px] on mobile, min-h-[390px] on desktop) with comfortable 24px–36px internal margins, sharp 1px Letterpress Rule border, and warm multi-layer paper elevation shadows. The 4 SM-2 rating buttons arrange in a clean 4-column row on tablet/desktop and a balanced 2x2 grid on 390px mobile with >= 48px touch heights.)
- Live Session Telemetry & Card SM-2 Inspector Rail (4 of 12 columns on desktop (>= 1024px) stacked with 20px vertical spacing; full-width stacked summary cards below the rating dock on mobile.)
- Library Summary Header & New Deck Trigger (Full-width Linen Card banner with 1px Letterpress Rule border and balanced 2-row flex header that wraps gracefully on 390px viewports.)
- Four Preloaded Editorial Language Deck Cards (JP / ES / FR / DE) (2-column editorial card grid on tablet/desktop (24px gap) and full-width single-column stack on mobile; each card uses Linen Card (#FBF9F4) with subtle top-left index number and >= 44px touch buttons.)
- Interactive SVG Forgetting & SM-2 Retention Curve (Hero Analytics) (Full-width Linen Card container with 1px Letterpress Rule border, clean horizontal gridlines at 25%/50%/75%/100%, legend chips, and zero horizontal overflow on 390px screens.)

## Do's and Don'ts
- Don't: NEVER draw a fake phone frame, smartphone bezel, notch, simulated status bar clock, or device mockup around the app — the viewport itself IS the responsive application.
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar month/day dates anywhere in the UI, retention curve, heatmap, or card metadata; use strictly relative study horizons ('Day 0'–'Day 60'), rolling week columns ('Wk 1'–'Wk 10'), weekday initials ('M'–'S'), and SM-2 interval tokens ('<10m', '1d', '4d', '11d').
- Don't: NEVER mention or imitate real language-learning apps, flashcard software brands, cartoon owl mascots, or commercial dictionary publishers.
- Don't: No backend, API calls, user login, or external audio/media requests; use browser Web Speech API with procedural Web Audio fallback and persist all decks, cards, SM-2 schedules, and settings in localStorage.
- Don't: No CDN font links, no external scripts, no stock photos, and no external .mp3/.wav audio downloads; bundle all Fontsource fonts and Lucide icons locally.
- Don't: No source maps in production output (build.sourcemap = false), and keep relative asset paths via Vite base: './'.
- Don't: Every internal route must use hash navigation (#/, #/decks, #/retention, #/editor) or relative file links (./index.html), never bare root paths.
- Don't: Never hide visible sections with clip-path or zero opacity awaiting an IntersectionObserver; the first flashcard must be immediately visible and interactive on initial load, honoring prefers-reduced-motion.
- Don't: Never trigger Web Audio before the first user gesture, and always expose a clear mute/unmute toggle in the persistent shell.
- Don't: Ensure zero horizontal overflow and >= 44px touch targets across 390x844 mobile, 768x1024 tablet, and 1440x900 desktop viewports, with zero console errors.
- Don't: No mention of VibeFather or any competitor product anywhere in the built application except the optional [CREDIT] footer link.

## Motion
- Tactile 3D flashcard flip using CSS perspective(1200px) and rotateY(180deg) over 520ms cubic-bezier(0.22, 1, 0.36, 1) with backface-visibility: hidden and subtle shadow elevation shift.
- Smooth card-advance glide (240ms ease-out) as the rated card exits and the stacked Archival Cream paper card beneath rises forward into focus.
- Press detent on SM-2 rating buttons and phonetic toggles (translateY(1px) scale(0.985) over 110ms) paired with optional soft paper-turn and wooden-tap Web Audio sounds.
- Interactive SVG retention curve scrubs smoothly across Day 0–Day 60 with live pointer crosshair tracking and animated dashed/solid stroke transitions when adjusting the ease-factor simulator.
- All content renders visible immediately on load (never clip-path hidden); under prefers-reduced-motion: reduce, the 3D card rotation switches cleanly to a 150ms opacity swap.

## Imagery
100% crisp code-drawn editorial vector craft and typography — no photographs, no mascots, and no fake phone hardware bezels. Signature visual anchors include the layered 3D Linen Card paper stack with fine corner index marks, bespoke inline SVG Vermilion-and-Cobalt bookplate emblem, inline SVG pitch-accent and pronunciation waveform indicator, interactive SVG Ebbinghaus forgetting-and-retention curve chart, and the 10-week Archival-to-Forest-Sage daily review heatmap.

## Tone
Calm, literary, attentive, and archival — crisp letterpress clarity, tactile paper depth, zero cartoon mascots, and zero gamified noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/spaced-repetition-language-study-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
