# Editorial Pull-Quote Share Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm archival newsprint solid canvas (#F3EFE4) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE high-craft newspaper broadsheet pull-quote highlighter & shareable social-card builder widget framed with classic editorial double rules and crisp ink typography (#151412). Features an interactive pull-quote where clicking any word toggles a realistic angled felt-marker highlight (opening with 4 signature words already highlighted in warm Amber for immediate visual recognition), a 4-swatch Highlighter Tint switcher ('Amber', 'Sage', 'Crimson', 'Ink'), a Typography toggle ('Serif' / 'Editorial Sans'), a live editable quote & author composer toggle, a 1-click 'Copy Markdown' button (copying formatted blockquote with **highlighted** spans), a genuine offline HTML5 Canvas 2x PNG Download button producing a crisp high-DPI archival share card locally, and soft felt-marker click Web Audio. Mute toggle, Controls popover (Card Aspect Ratio 16:10 / 1:1 / 4:5 for PNG export, Show Double Rules toggle, Clear/Reset Highlights), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Editorial publications, newsletter writers, essayists, indie creators, and frontend developers building high-conversion quotable highlight widgets and client-side social share cards in React and Tailwind CSS.
- Goal: Deliver one unmistakable newspaper broadsheet pull-quote highlight & share-card component centered on pure #F3EFE4 archival newsprint where classic double-rule authority, tactile per-word marker highlighting in four editorial ink tints, live editing, 1-click Markdown copy, and crisp offline 2x Canvas PNG download feel like fine printmaking.
- Tone: Archival broadsheet authority, warm newsprint tactility, restrained editorial typography, and effortless creator utility.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/playfair-display (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/quote.ts, src/lib/markerAudio.ts, src/lib/renderQuotePng.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/EditorialPullQuoteCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding Mute toggle, Controls popover trigger, and Code drawer trigger) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - CRITICAL: Keep the outer 100dvh studio viewport strictly pure uniform solid #F3EFE4! Zero full-viewport SVG grain filters or vignette shadows on the outer backdrop so the perimeter remains 100% solid #F3EFE4 archival newsprint.
  - Craft the centered broadsheet card (`bg-[#FAF7F0]`, sharp `2px` architectural print corners, classic newspaper thick-thin 3px/1px double top and bottom rules in `#151412`, subtle `#D8D1C2` hairline vertical borders) with an authentic editorial folio bar ('[BRAND]' left, '[MASTHEAD_TAG]' right), large crisp decorative typographic opening quotation mark, and an interactive word-token pull-quote initialized to '[DEFAULT_QUOTE]' (default: 'Clarity is never an accident of taste; it is the quiet discipline of removing what hesitates.') with indices for 'quiet discipline of removing' pre-highlighted in warm 'Amber' so the first frame immediately demonstrates the signature highlighter craft!
  - Support 4 rich editorial highlighter ink tints via tactile swatch pills inside the card's compact control bar: 'Amber' (default active: soft archival highlighter gold `#F4D06F` with deep `#151412` ink), 'Sage' (muted botanical press green `#B9D4BE` with `#142318` ink), 'Crimson' (editorial vermilion-rose tint `#E9B4B2` with `#3B0D0C` ink and `#991B1B` accent underline), and 'Ink' (inverted classic letterpress solid `#151412` highlight block with crisp `#FAF7F0` paper text). Clicking any word toggles its highlight smoothly with a subtle marker-sweep transition; include a subtle hint tag ('Click words to highlight').
  - Include a crisp segmented Typography switcher ('Serif' using Playfair Display vs 'Editorial Sans' using Inter tight-tracked editorial weights) plus a compact 'Edit' toggle button that smoothly reveals a clean inline broadsheet textarea for editing the quote text, author name, and role live (without bloating the resting state).
  - Implement two real zero-backend export actions cleanly aligned in the card's bottom action bar: (1) 'Copy Markdown' copying `> "..."` with `**highlighted words**` plus `— [AUTHOR_NAME], [AUTHOR_ROLE] ([BRAND])` via navigator.clipboard (with graceful fallback and animated 'Copied MD' confirm state), and (2) 'Download 2x PNG' powered by src/lib/renderQuotePng.ts which awaits `document.fonts.ready`, creates an offscreen 2x retina HTML5 `<canvas>` (e.g. 1600x1000 for 16:10, or 1400x1400 for 1:1, or 1200x1500 for 4:5), draws the archival paper card, crisp double broadsheet rules, masthead folio, wrapped typography with exact colored highlight rectangles behind every marked word, and author attribution, and triggers an immediate clean `.png` download (zero CORS tainting since fonts are self-hosted!).
  - Build src/lib/markerAudio.ts strictly with pure Web Audio API (zero external audio files, gesture-gated on first interaction): synthesize a soft organic felt-marker stroke / paper-brush tap (gentle bandpass-filtered noise burst 38ms around 1100Hz + soft woody 420Hz click) when highlighting words, a warm press-button click on swatch/typography toggles, and a crisp dual-chime confirmation tick on Copy Markdown / PNG Download, fully silenced when muted.
  - Keep EditorialPullQuoteCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Broadsheet Publication Name (default: "The Meridian Review"). Invented newspaper or journal name displayed in the broadsheet masthead folio and exported PNG card.
- [MASTHEAD_TAG] — Editorial Desk / Column Tag (default: "ISSUE XIV · DESIGN CRITICISM"). Concise print edition and desk label in uppercase monospace (zero calendar years).
- [DEFAULT_QUOTE] — Default Pull-Quote Text (default: "Clarity is never an accident of taste; it is the quiet discipline of removing what hesitates."). Original editorial sentence split into clickable words that users can highlight or live-edit.
- [AUTHOR_NAME] — Fictional Essayist Name (default: "Arthur Pendelton"). Invented author name shown in the broadsheet byline attribution.
- [AUTHOR_ROLE] — Author Editorial Byline (default: "Chief Design Essayist"). Short editorial title displayed beside the author's name.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/editorial-pull-quote-share-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Archival Newsprint Canvas `#F3EFE4` — Uniform 100dvh pure solid warm newsprint studio stage canvas
- Broadsheet Press Sheet `#FAF7F0` — Elevated crisp paper pull-quote card stock surface
- Letterpress Obsidian Ink `#151412` — Primary serif pull-quote ink, classic double rules, and Ink highlight block (>15.5:1 contrast)
- Aged Ledger Muted Ink `#6B655B` — Masthead desk folio, word-hint caption, and secondary editorial metadata (>5.2:1 contrast)
- Newsprint Hairline Rule `#D8D1C2` — Subtle inner column dividers, toolbar seams, and secondary button borders
- Broadsheet Crimson Accent `#991B1B` — Editorial drop quotation mark, desk indicator dot, and Crimson tint underline
- Amber Marker Highlight `#F4D06F` — Default warm golden felt-marker word highlight swatch
- Sage Press Highlight `#B9D4BE` — Botanical archival green felt-marker word highlight swatch
- Crimson Rose Highlight `#E9B4B2` — Muted vermilion-blush editorial word highlight swatch

### Typography
- Classic broadsheet pull-quote (Serif mode) & masthead title: Playfair Display (OFL), weights 500/600/700
- Editorial Sans pull-quote mode, author byline, toolbar & drawer UI: Inter (OFL), weights 400/500/600
- Masthead folio index ('ISSUE XIV · DESIGN CRITICISM'), word counter & TSX code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE broadsheet pull-quote highlight & share-card builder widget over generous #F3EFE4 archival newsprint whitespace. Desktop card width clamp(540px, 48vw, 660px) with 28px horizontal / 26px vertical print margins, classic double top-and-bottom broadsheet rules, generous pull-quote leading (1.42), compact single-row swatch & typography bar, and grounded export footer. Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapped toolbar swatches, >=40px tap targets, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 2px crisp letterpress broadsheet paper corners; 3px soft-edged felt-marker highlight spans; 2px sharp editorial toolbar switches; 9999px bottom-right corner chrome capsule.
- Motion: Word marker highlight: 180ms cubic-bezier(0.22, 1, 0.36, 1) highlight background fill-sweep and crisp micro-lift when clicking individual words.
- Motion: Tint swatch transition: 220ms smooth color transition across all highlighted phrases simultaneously when switching Amber, Sage, Crimson, or Ink.
- Motion: Live editor drawer reveal: 220ms smooth height/opacity expansion when toggling the inline quote editor without shifting the outer stage geometry abruptly.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, highlight fills and mode switches transition cleanly without motion.
- Imagery: 100% pure typographic broadsheet double rules, custom SVG editorial quotation ornament, inline Canvas 2x PNG renderer, and Lucide vector icons — zero external images or CDN links.

## Pages & Sections
### [BRAND] — Editorial Pull-Quote Share Card (`index.html`)
1. **Warm Archival Newsprint Studio Stage** — Full-viewport uniform solid pure warm archival newsprint canvas (#F3EFE4) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Editorial Pull-Quote Share Card with generous newsprint breathing room.
   Layout: min-h-[100dvh] w-full bg-[#F3EFE4] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F3EFE4 archival paper perimeter with zero edge-bleeding grain or vignette overlays.
2. **Broadsheet Masthead Folio & Double-Rule Frame** — Classic newspaper double-rule header (`border-t-[3px] border-[#151412]` paired with a `1px` parallel sub-rule 3px below) spanning the top of the `#FAF7F0` archival sheet, displaying '[BRAND]' in crisp serif small-caps on the left and '[MASTHEAD_TAG]' with a subtle crimson desk dot (`#991B1B`) on the right.
   Layout: pt-2.5 pb-3 border-b border-[#D8D1C2] flex items-center justify-between gap-3.
   Motion: Static timeless letterpress structure.
3. **Interactive Word-Highlighter Pull-Quote & Byline** — Editorial centerpiece presenting a refined crimson opening quotation glyph beside the interactive pull-quote rendered in classic Playfair Display serif (or crisp Inter Editorial Sans when toggled). Every word is an accessible interactive button whose highlighted state paints a warm organic marker highlight ('Amber', 'Sage', 'Crimson', or 'Ink'), with 4 signature words pre-highlighted on load. Below sits a classic short em-rule byline displaying '— [AUTHOR_NAME], [AUTHOR_ROLE]' alongside a live highlight counter pill (e.g. '4 words marked') and collapsible inline Edit Quote input panel.
   Layout: py-6 sm:py-7 border-b border-[#D8D1C2] flex flex-col gap-5.
   Motion: 180ms smooth felt-marker tint fill per word and clean inline editor toggle.
4. **Highlighter Tint Bar, Typography Switcher & Export Actions** — Two neatly structured compact print rows below the quote: upper toolbar houses the 4 clickable highlighter tint swatches ('Amber', 'Sage', 'Crimson', 'Ink') with active outline indicator, the segmented Typography toggle ('Serif' / 'Editorial Sans'), and the 'Edit Quote' toggle button. Bottom broadsheet footer row anchors the two primary share actions: 'Copy Markdown' (with animated emerald/ink 'Copied MD' state) and solid letterpress-ink 'Download 2x PNG' button (rendering a crisp 2x HTML5 Canvas archival card locally).
   Layout: pt-4 flex flex-col gap-3.5.
   Motion: 200ms active swatch detent, clipboard copy confirmation state, and instant local PNG export feedback.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE sleek warm-ink archival capsule pill (height 38px, border-[#151412]/18, bg-[#FAF7F0]/95 backdrop-blur-md text-[#151412]) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens an editorial popover offering Export PNG Aspect Ratio ('16:10 Card', '1:1 Square', '4:5 Portrait'), Show Classic Double Rules toggle, and 'Reset Highlights' action. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (EditorialPullQuoteCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover reveal and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for highlighter swatches, edit toggle, copy/download actions, mute, and corner chrome (Highlighter, Type, Pencil, Copy, Download, Check, Volume2, VolumeX, SlidersHorizontal, RotateCcw, Code2, X).
- font: Self-hosted via @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, newspaper site header, marketing hero copy, sidebar, or page footer outside the centered Editorial Pull-Quote Share Card.
- Do NOT apply full-viewport textured grain or edge shadows to the outer 100dvh canvas; keep the outer studio perimeter strictly uniform solid #F3EFE4.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the masthead, folio, or exported PNG card.
- Do NOT use real newspaper, magazine, or publishing brand names (no New York Times, New Yorker, Economist, Substack, Medium).
- Do NOT load external images, audio files, or CDN fonts; ensure the 2x PNG Canvas export draws 100% locally using self-hosted fonts so canvas.toBlob / toDataURL never throws a SecurityError.
- Do NOT allow clipped toolbar controls or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside EditorialPullQuoteCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-pull-quote-share-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
