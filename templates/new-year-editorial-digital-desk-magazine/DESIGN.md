---
name: "New Year Editorial Digital Desk Magazine"
rounded: "none"
colors:
  warm_archival_ivory: "#F6F1E7"
  pressed_linen_cream: "#EFE7D8"
  letterpress_charcoal: "#1C1917"
  graphite_serif_ink: "#575049"
  champagne_gold_foil: "#B88A3B"
  burnished_foil_highlight: "#DFB86B"
  seal_vermilion: "#A63429"
  archival_rule_taupe: "#D8CEBC"
  candlelit_sepia_paper: "#ECE0C8"
  obsidian_night_ground: "#11100E"
typography:
  masthead_display_chapter_titles_drop_caps_pull_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  long_form_essay_prose_standfirst_decks: { family: "Newsreader", weights: [400, 500, 600] }
  editorial_ui_navigation_theme_pills_captions: { family: "DM Sans", weights: [400, 500, 600] }
  folio_numbers_plate_indices_margin_note_numerals: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Generous fine-press book proportions: max-w-[1320px] editorial spread container on desktop with 12-column grid (2-col left folio index, 6-col 62-66ch reading measure, 4-col interactive margin annotation rail), 96px-128px vertical breathing room between chapters, and 20px outer horizontal padding on 390px mobile."
radius: "Architectural print sharpness: 0px-2px hairline corners on cover frames, chapter plates, pull-quote rules, and book sheets; 9999px pill shape reserved solely for compact reading-mode and type-scale segmented controls."
---

# New Year Editorial Digital Desk Magazine — Design System

## Overview
A museum-grade inaugural New Year digital editorial magazine and annual essay showcase built for [BRAND] ([ISSUE_LABEL]). Designed like a collectible fine-press desk almanac brought to the browser, it opens with a foil-embossed serif masthead cover anchored by a bespoke engraved astronomical-botanical SVG cover plate, continues through an editor's opening letter and four richly typeset long-form essays with interactive clickable margin annotations, pull-quotes, and four unique bespoke SVG chapter plates, and closes with an interactive reader's seasonal ledger and archival colophon. Includes a persistent reading-progress hairline bar, a slide-out architectural Table of Contents drawer, an Ivory / Sepia / Obsidian Night reading-mode switcher persisted in localStorage, a prose type-scale toggle, a clean @media print monograph stylesheet, and single-file content architecture in src/content.ts.

- Audience: Founders, design studios, literary editors, essayists, and independent creators publishing an annual New Year monograph, manifesto, or collector's digital magazine.
- Tone: Reflective, cultured, precise, and warmly celebratory — reminiscent of collector print quarterlies and fine-press letterpress monographs, completely free of startup hype or hardcoded calendar dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Ivory** `#F6F1E7` — Default Ivory mode page canvas and fine cotton-paper ground
- **Pressed Linen Cream** `#EFE7D8` — Default Ivory mode elevated folio cards, cover mat, and annotation panels
- **Letterpress Charcoal** `#1C1917` — Default primary display headlines and high-contrast essay body ink
- **Graphite Serif Ink** `#575049` — Default secondary captions, bylines, folios, and marginalia prose
- **Champagne Gold Foil** `#B88A3B` — Embossed masthead foil gradient base, architectural borders, chapter rules, and reading progress bar
- **Burnished Foil Highlight** `#DFB86B` — Foil shimmer highlight, Night-mode accent gold, and engraved plate detailing
- **Seal Vermilion** `#A63429` — Festive New Year wax-seal emblem, drop-cap flourishes, footnote numerals, and active TOC indicator
- **Archival Rule Taupe** `#D8CEBC` — Crisp 1px editorial column hairlines, table borders, and double-frame cover lines
- **Candlelit Sepia Paper** `#ECE0C8` — Sepia reading-mode warm parchment background (paired with #281F16 deep umber ink and #E2D3B5 surface)
- **Obsidian Night Ground** `#11100E` — Obsidian Night reading-mode dark canvas (paired with #1A1815 elevated surface, #EDE6D8 warm alabaster ink, and #D4AA5A gold foil)

## Typography
- **Masthead Display, Chapter Titles, Drop Caps & Pull Quotes** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Long-Form Essay Prose & Standfirst Decks** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Editorial UI Navigation, Theme Pills & Captions** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Folio Numbers, Plate Indices & Margin Note Numerals** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous fine-press book proportions: max-w-[1320px] editorial spread container on desktop with 12-column grid (2-col left folio index, 6-col 62-66ch reading measure, 4-col interactive margin annotation rail), 96px-128px vertical breathing room between chapters, and 20px outer horizontal padding on 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero stock photography or external image URLs. Every visual anchor is a custom museum-grade multi-layered editorial SVG plate designed in the style of copperplate & gold-foil fine-press book illustrations: a monumental astronomical-botanical cover engraving plate plus four unique chapter header plates, engraved geometric chapter dividers, and a vermilion New Year wax-seal crest — all theme-responsive via CSS custom properties so they look equally luminous on Ivory paper, Sepia parchment, and Obsidian Night.

## Shapes
- Border radius: Architectural print sharpness: 0px-2px hairline corners on cover frames, chapter plates, pull-quote rules, and book sheets; 9999px pill shape reserved solely for compact reading-mode and type-scale segmented controls. (token: `none`)

## Components
- Persistent Reading-Progress Hairline & Editorial Top Bar (Fixed full-width bar (z-40) with subtle backdrop blur matching the active paper theme and a 1px bottom archival rule. On 390px mobile, center chapter label collapses into the TOC drawer so the Contents trigger, compact Ivory/Sepia/Night icon pills, and Print icon fit cleanly on one row with zero overflow.)
- Slide-Out Architectural Table of Contents Drawer (Left-anchored 380px full-height archival index sheet (max-w-[90vw] on mobile) framed by a 1px right champagne-gold hairline border, generous vertical index spacing, and a subtle warm-charcoal backdrop scrim (z-50).)
- Foil-Embossed Inaugural Cover Spread (Framed double-border fine-press cover sheet (max-w-[1260px], mx-auto, my-6 to my-10) with engraved SVG corner ornaments, inner 1px champagne-gold hairline mat, balanced generous vertical rhythm, and zero bare whitespace. On 390px mobile, cover double-frame narrows padding to 16px, SVG cover plate scales cleanly without clipping, and the 4-card index stacks into a clean 1-column list.)
- Prologue: Letter from the Editorial Desk (Asymmetric editorial spread (max-w-[1160px]): left 3-column metadata rail holding folio tag, edition summary box ('4 Essays · 14 Margin Notes · 5 Archival Plates · Print Ready'), and quick reading-mode hint; right 9-column two-column newspaper prose block collapsing cleanly to single column on mobile/tablet.)
- Chapter I — The Architecture of a Clean Slate (12-column editorial essay spread: 2-column sticky left chapter rail (chapter numeral, quick progress dots, 'Back to Index' link), 6-column centered serif reading measure (62-66ch, 1.82 line-height), and 4-column right margin-annotation rail where all 4 margin notes sit aligned cleanly with generous whitespace. Clicking an inline [n] badge activates and highlights the matching margin note (and toggles an inline expandable note card directly beneath the paragraph on screens < 1024px).)
- Chapter II — Notes on Slow Craft & Quiet Light (Identical disciplined 12-column asymmetric monograph grid with alternating plate caption alignment and crisp gold-foil chapter separator ornament at top.)

## Do's and Don'ts
- Don't: Never write any hardcoded four-digit calendar years or specific month-day holiday dates anywhere in the cover, masthead, essays, annotations, ledger, or colophon — use evergreen labels like Issue No. 01, New Year Edition, Annual Almanac, and Chapter One.
- Don't: Never reference any real publishing house, real magazine brand, commercial trademark, or VibeFather inside the editorial content (only the optional [CREDIT] footer link may reference VibeFather).
- Don't: Never use external CDN links for fonts, scripts, icons, or images — bundle all Fontsource fonts and SVG art locally.
- Don't: No backend, no API calls, no server logic, no source maps in production dist/, and no external image hotlinking.
- Don't: Never use generic AI SaaS clichés: no purple-blue gradients, no neon glowing buttons, no generic frosted glassmorphism cards, no emoji icons, and no placeholder lorem ipsum text.
- Don't: Never hide sections with opacity: 0 or clip-path: inset(...) waiting for an IntersectionObserver — all cover and essay content must be visible by default.
- Don't: Never allow horizontal overflow on 390px mobile viewports; ensure margin annotations cleanly switch from side-rail layout on desktop to inline expandable drawers below paragraphs on smaller screens.
- Don't: Never scatter copy across components — keep all issue copy, essays, annotations, and metadata centralized in src/content.ts.

## Motion
- Top hairline reading-progress bar continuously scrubs scaleX(0..1) via requestAnimationFrame as the reader scrolls through the issue, paired with subtle gold-to-vermilion foil sheen.
- Slide-out Table of Contents drawer enters from the left over a dimmed backdrop in 280ms cubic-bezier(0.22, 1, 0.36, 1) with focus management and Escape key dismissal.
- Clicking an inline footnote numeral pulses the corresponding margin annotation card with a 360ms gold-foil border glow and smoothly scrolls it into alignment if off-screen; on mobile (< 1024px) an inline annotation card smoothly expands beneath the paragraph.
- Reading-mode switching (Ivory / Sepia / Obsidian Night) cross-fades surface, ink, and SVG engraving stroke variables over 240ms ease-out; all animations gracefully disable under prefers-reduced-motion.

## Imagery
Zero stock photography or external image URLs. Every visual anchor is a custom museum-grade multi-layered editorial SVG plate designed in the style of copperplate & gold-foil fine-press book illustrations: a monumental astronomical-botanical cover engraving plate plus four unique chapter header plates, engraved geometric chapter dividers, and a vermilion New Year wax-seal crest — all theme-responsive via CSS custom properties so they look equally luminous on Ivory paper, Sepia parchment, and Obsidian Night.

## Tone
Reflective, cultured, precise, and warmly celebratory — reminiscent of collector print quarterlies and fine-press letterpress monographs, completely free of startup hype or hardcoded calendar dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-editorial-digital-desk-magazine · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
