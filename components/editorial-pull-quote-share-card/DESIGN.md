---
name: "Editorial Pull-Quote Share Card"
rounded: "none"
colors:
  archival_newsprint_canvas: "#F3EFE4"
  broadsheet_press_sheet: "#FAF7F0"
  letterpress_obsidian_ink: "#151412"
  aged_ledger_muted_ink: "#6B655B"
  newsprint_hairline_rule: "#D8D1C2"
  broadsheet_crimson_accent: "#991B1B"
  amber_marker_highlight: "#F4D06F"
  sage_press_highlight: "#B9D4BE"
  crimson_rose_highlight: "#E9B4B2"
typography:
  classic_broadsheet_pull_quote_serif_mode_masthead_title: { family: "Playfair Display", weights: [500, 600, 700] }
  editorial_sans_pull_quote_mode_author_byline_toolbar_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  masthead_folio_index_issue_xiv_design_criticism_word_counter_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE broadsheet pull-quote highlight & share-card builder widget over generous #F3EFE4 archival newsprint whitespace. Desktop card width clamp(540px, 48vw, 660px) with 28px horizontal / 26px vertical print margins, classic double top-and-bottom broadsheet rules, generous pull-quote leading (1.42), compact single-row swatch & typography bar, and grounded export footer. Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapped toolbar swatches, >=40px tap targets, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "2px crisp letterpress broadsheet paper corners; 3px soft-edged felt-marker highlight spans; 2px sharp editorial toolbar switches; 9999px bottom-right corner chrome capsule."
---

# Editorial Pull-Quote Share Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm archival newsprint solid canvas (#F3EFE4) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE high-craft newspaper broadsheet pull-quote highlighter & shareable social-card builder widget framed with classic editorial double rules and crisp ink typography (#151412). Features an interactive pull-quote where clicking any word toggles a realistic angled felt-marker highlight (opening with 4 signature words already highlighted in warm Amber for immediate visual recognition), a 4-swatch Highlighter Tint switcher ('Amber', 'Sage', 'Crimson', 'Ink'), a Typography toggle ('Serif' / 'Editorial Sans'), a live editable quote & author composer toggle, a 1-click 'Copy Markdown' button (copying formatted blockquote with **highlighted** spans), a genuine offline HTML5 Canvas 2x PNG Download button producing a crisp high-DPI archival share card locally, and soft felt-marker click Web Audio. Mute toggle, Controls popover (Card Aspect Ratio 16:10 / 1:1 / 4:5 for PNG export, Show Double Rules toggle, Clear/Reset Highlights), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Editorial publications, newsletter writers, essayists, indie creators, and frontend developers building high-conversion quotable highlight widgets and client-side social share cards in React and Tailwind CSS.
- Tone: Archival broadsheet authority, warm newsprint tactility, restrained editorial typography, and effortless creator utility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Newsprint Canvas** `#F3EFE4` — Uniform 100dvh pure solid warm newsprint studio stage canvas
- **Broadsheet Press Sheet** `#FAF7F0` — Elevated crisp paper pull-quote card stock surface
- **Letterpress Obsidian Ink** `#151412` — Primary serif pull-quote ink, classic double rules, and Ink highlight block (>15.5:1 contrast)
- **Aged Ledger Muted Ink** `#6B655B` — Masthead desk folio, word-hint caption, and secondary editorial metadata (>5.2:1 contrast)
- **Newsprint Hairline Rule** `#D8D1C2` — Subtle inner column dividers, toolbar seams, and secondary button borders
- **Broadsheet Crimson Accent** `#991B1B` — Editorial drop quotation mark, desk indicator dot, and Crimson tint underline
- **Amber Marker Highlight** `#F4D06F` — Default warm golden felt-marker word highlight swatch
- **Sage Press Highlight** `#B9D4BE` — Botanical archival green felt-marker word highlight swatch
- **Crimson Rose Highlight** `#E9B4B2` — Muted vermilion-blush editorial word highlight swatch

## Typography
- **Classic broadsheet pull-quote (Serif mode) & masthead title** — Playfair Display (OFL), weights 500/600/700. Self-host the font files.
- **Editorial Sans pull-quote mode, author byline, toolbar & drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Masthead folio index ('ISSUE XIV · DESIGN CRITICISM'), word counter & TSX code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE broadsheet pull-quote highlight & share-card builder widget over generous #F3EFE4 archival newsprint whitespace. Desktop card width clamp(540px, 48vw, 660px) with 28px horizontal / 26px vertical print margins, classic double top-and-bottom broadsheet rules, generous pull-quote leading (1.42), compact single-row swatch & typography bar, and grounded export footer. Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapped toolbar swatches, >=40px tap targets, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure typographic broadsheet double rules, custom SVG editorial quotation ornament, inline Canvas 2x PNG renderer, and Lucide vector icons — zero external images or CDN links.

## Shapes
- Border radius: 2px crisp letterpress broadsheet paper corners; 3px soft-edged felt-marker highlight spans; 2px sharp editorial toolbar switches; 9999px bottom-right corner chrome capsule. (token: `none`)

## Components
- Warm Archival Newsprint Studio Stage (min-h-[100dvh] w-full bg-[#F3EFE4] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Broadsheet Masthead Folio & Double-Rule Frame (pt-2.5 pb-3 border-b border-[#D8D1C2] flex items-center justify-between gap-3.)
- Interactive Word-Highlighter Pull-Quote & Byline (py-6 sm:py-7 border-b border-[#D8D1C2] flex flex-col gap-5.)
- Highlighter Tint Bar, Typography Switcher & Export Actions (pt-4 flex flex-col gap-3.5.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, newspaper site header, marketing hero copy, sidebar, or page footer outside the centered Editorial Pull-Quote Share Card.
- Don't: Do NOT apply full-viewport textured grain or edge shadows to the outer 100dvh canvas; keep the outer studio perimeter strictly uniform solid #F3EFE4.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the masthead, folio, or exported PNG card.
- Don't: Do NOT use real newspaper, magazine, or publishing brand names (no New York Times, New Yorker, Economist, Substack, Medium).
- Don't: Do NOT load external images, audio files, or CDN fonts; ensure the 2x PNG Canvas export draws 100% locally using self-hosted fonts so canvas.toBlob / toDataURL never throws a SecurityError.
- Don't: Do NOT allow clipped toolbar controls or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside EditorialPullQuoteCard.tsx or the exported Copy TSX snippet.

## Motion
- Word marker highlight: 180ms cubic-bezier(0.22, 1, 0.36, 1) highlight background fill-sweep and crisp micro-lift when clicking individual words.
- Tint swatch transition: 220ms smooth color transition across all highlighted phrases simultaneously when switching Amber, Sage, Crimson, or Ink.
- Live editor drawer reveal: 220ms smooth height/opacity expansion when toggling the inline quote editor without shifting the outer stage geometry abruptly.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, highlight fills and mode switches transition cleanly without motion.

## Imagery
100% pure typographic broadsheet double rules, custom SVG editorial quotation ornament, inline Canvas 2x PNG renderer, and Lucide vector icons — zero external images or CDN links.

## Tone
Archival broadsheet authority, warm newsprint tactility, restrained editorial typography, and effortless creator utility.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-pull-quote-share-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
