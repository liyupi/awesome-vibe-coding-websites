---
name: "Morphing Expandable Search Pill"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  porcelain_glass_surface: "#FAFBFD"
  architectural_hairline_border: "#E2E8F0"
  deep_slate_primary_ink: "#0F172A"
  graphite_secondary_ink: "#475569"
  electric_cobalt_focus_accent: "#2563EB"
  iris_violet_component_accent: "#7C3AED"
  emerald_mint_flow_accent: "#059669"
  sunlit_amber_match_highlight: "#FEF08A"
  warm_alabaster_finish: "#F8F6F2"
  cool_mist_glass_finish: "#F1F5F9"
  pitch_obsidian_finish: "#040507"
typography:
  search_input_match_titles_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  category_chips_summaries_controls: { family: "Inter", weights: [400, 500, 600] }
  result_counts_keycaps_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox stage positioning ONE sculptural floating porcelain-glass search assembly dead-center with generous studio-white whitespace around it. When pre-expanded on 1440×900 desktop, the shell spans ~58% viewport width (clamp(620px, 58vw, 840px)) housing a 64px glowing search input header, a 46px live category filter chip strip, and 3 crisp 62px instant-highlighted match rows plus a sleek 36px micro-status footer; when collapsed, it morphs smoothly into a sculptural 232px × 56px floating pill centered on the same optical axis. On 390×844 mobile, the expanded shell spans calc(100vw - 24px) with cleanly scrollable or wrapped compact category chips and 3 uncluttered result rows while maintaining strictly 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill."
radius: "28px continuous porcelain-glass shell radius when expanded, morphing smoothly via spring interpolation into full pill (9999px) when collapsed; full pill (9999px) for category filter chips, active sliding filter capsule, and bottom-right floating corner pill; 14px for highlighted result rows; 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer."
---

# Morphing Expandable Search Pill — Design System

## Overview
A pure-stage minimalist atomic UI component studio showcasing one sculptural floating porcelain-glass expandable search bar for [BRAND] dead-center on a pure crisp studio white (#FFFFFF) 100dvh canvas at generous hero scale (~58% desktop viewport width): pre-expanded cleanly on initial paint to display a glowing search input pre-seeded with [INITIAL_QUERY], live category filter chips (All / Docs / Components / Flows) with a sliding spring pill indicator, and 3 crisp instant-highlighted match rows, paired with a fluid Hooke's-law spring collapse toggle morphing seamlessly back into a compact '[PILL_LABEL] ⌘/' pill and re-expanding on click or '/' key, gesture-gated Web Audio micro-acoustics, and ONE sleek collapsed bottom-right floating pill (Controls | Code, <= 40px tall) opening a unified 4-finish switcher, live spring physics sliders, SFX toggle, and 1-click Copy TSX drawer.

- Audience: [AUDIENCE] crafting luminous light-mode and adaptive quick-search bars, documentation launchers, and tactile morphing glass controls in React 19 and Tailwind CSS 4.
- Tone: Luminous, architectural, porcelain-glass crisp, and optically precise — like a finely bevelled white sapphire instrument hovering over pure gallery white.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio White** `#FFFFFF` — Default full-bleed 100dvh radiant studio-white canvas with abundant calm gallery whitespace
- **Porcelain Glass Surface** `#FAFBFD` — Sculptural translucent frosted porcelain-glass search shell elevated with subtle multi-layer gallery diffusion shadow
- **Architectural Hairline Border** `#E2E8F0` — Precision 1px optical rim separating the porcelain-glass pill and expanded panel cleanly from the #FFFFFF canvas
- **Deep Slate Primary Ink** `#0F172A` — Active input text, match row titles, active filter label, and drawer headings (>17:1 contrast on #FFFFFF)
- **Graphite Secondary Ink** `#475569` — Match row summaries, placeholder text, and tabular category counts (>7.5:1 WCAG AAA contrast)
- **Electric Cobalt Focus Accent** `#2563EB` — Glowing search input focus halo, active Docs category accent, and subtle optical rim highlight
- **Iris Violet Component Accent** `#7C3AED` — Components category icon tint, badge accent, and secondary specular glass sheen
- **Emerald Mint Flow Accent** `#059669` — Flows category icon tint, badge accent, and inline selection confirmation pulse
- **Sunlit Amber Match Highlight** `#FEF08A` — Warm crisp highlight marker tint behind matched query substrings paired with #92400E high-contrast text
- **Warm Alabaster Finish** `#F8F6F2` — Alternate gallery stone-paper canvas paired with #FFFDF9 warm porcelain glass and #D97706 amber-cobalt rim
- **Cool Mist Glass Finish** `#F1F5F9` — Alternate silver-ice studio backdrop elevating translucent crystal-white glass (#FFFFFF) with crisp blue-slate borders
- **Pitch Obsidian Finish** `#040507` — Alternate dark nocturnal studio finish paired with #0D1119 dark obsidian glass pill, #F8FAFC ink, and luminous #60A5FA glow

## Typography
- **Search Input, Match Titles & Drawer Headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Category Chips, Summaries & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Result Counts, Keycaps & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox stage positioning ONE sculptural floating porcelain-glass search assembly dead-center with generous studio-white whitespace around it. When pre-expanded on 1440×900 desktop, the shell spans ~58% viewport width (clamp(620px, 58vw, 840px)) housing a 64px glowing search input header, a 46px live category filter chip strip, and 3 crisp 62px instant-highlighted match rows plus a sleek 36px micro-status footer; when collapsed, it morphs smoothly into a sculptural 232px × 56px floating pill centered on the same optical axis. On 390×844 mobile, the expanded shell spans calc(100vw - 24px) with cleanly scrollable or wrapped compact category chips and 3 uncluttered result rows while maintaining strictly 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted porcelain-glass surfaces, precision optical borders, layered gallery ambient shadows, warm match-highlight markers, and crisp Lucide vector glyphs — zero photographs, zero raster bitmaps, and zero external URLs.

## Shapes
- Border radius: 28px continuous porcelain-glass shell radius when expanded, morphing smoothly via spring interpolation into full pill (9999px) when collapsed; full pill (9999px) for category filter chips, active sliding filter capsule, and bottom-right floating corner pill; 14px for highlighted result rows; 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer. (token: `full`)

## Components
- Pure Studio White Stage & Sculptural Morphing Porcelain-Glass Search Bar (Full-bleed 100dvh flexbox stage centering the floating porcelain-glass unit horizontally and vertically with generous pure white breathing room. Expanded desktop width clamp(620px, 58vw, 840px) with rounded-[28px] shell, border border-[#E2E8F0], bg-[#FAFBFD]/92 backdrop-blur-2xl, glowing cobalt focus border highlight, and layered soft gallery elevation shadow; collapsed compact pill measures 232px × 56px rounded-full with Search icon, [PILL_LABEL], and subtle touch-hidden '⌘/' keycap badge. Mobile 390×844 spans calc(100vw - 24px) expanded and 216px collapsed with 0px horizontal overflow.)
- Live Category Filter Chips & Instant-Highlighted Match Rows (Horizontal pill-chip bar (px-5 py-2.5 border-y border-[#E2E8F0]/80 flex items-center gap-2 overflow-x-auto no-scrollbar on narrow viewports with zero page overflow) above a spacious vertical match list (p-2.5 space-y-1.5) displaying 3 crisp match rows on initial load (up to 5 scrollable rows when unfiltered), each featuring a 36px category-tinted icon tile, Plus Jakarta Sans title + 1-line description with highlighted spans, category pill badge, and touch-hidden '↵' keycap hint on the active row; finishes with a sleek 36px hairline micro-footer displaying live match count and keyboard hints (hidden on touch via .kbd-hint).)
- Bottom-Right Collapsed Floating Pill (Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-[#E2E8F0] bg-white/88 backdrop-blur-xl shadow-[0_8px_28px_rgba(15,23,42,0.08)] adapting seamlessly to Pitch Obsidian dark finish when toggled.)
- Floating Controls Glass Popover (Fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_60px_rgba(15,23,42,0.14)]. Dismisses cleanly on Escape or clicking outside.)
- Copy TSX Slide-Over Code Drawer (Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent scrim; header bar displays 'MorphingSearchPill.tsx', 1-click Copy TSX button, and Close button above a cleanly scrollable monospace code viewport.)

## Do's and Don'ts
- Don't: Do NOT render any full-width top navbar, studio header, permanent open multi-row control or preset deck, permanent open code bar, or footer anywhere on the live stage.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Don't: Do NOT add duplicate dark/light or theme toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Don't: Do NOT use real brand names, trademarks, proprietary app icons, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in the UI, categories, or sample search index.
- Don't: Do NOT load any external CDN stylesheets, scripts, analytics, audio files, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT use real external URLs on interactive elements; use native button and input elements for search controls and match rows, and href='#' only if an anchor element is ever needed.
- Don't: Do NOT initialize or trigger Web Audio before the first user pointer or keyboard gesture, and never ship external .mp3 or .wav audio files.
- Don't: Do NOT show keyboard shortcut badges on touch devices — hide all .kbd-hint badges ('⌘/', 'Esc', '↵') under @media (hover: none), (pointer: coarse).
- Don't: Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the pre-expanded search pill behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) inside the standalone MorphingSearchPill component or exported Copy TSX module.
- Don't: Do NOT include any backend code, API calls, source maps, or restricted third-party UI kit code.

## Motion
- Fluid Hooke's-law spring collapse/expand morph: toggling between expanded search bar and compact '[PILL_LABEL] ⌘/' pill animates width, height, corner radius (28px <-> 9999px), and porcelain-glass shadow depth via a real-time JS spring integrator (default stiffness 320, damping 26, overshoot 1.0x) with crisp elastic settle.
- Glowing optical focus halo: focusing or typing inside the search input illuminates a soft electric cobalt (#2563EB) radial outer glow and crisp inner ring across the porcelain glass header, gently breathing while filtering.
- Sliding spring category chip pill: clicking All, Docs, Components, or Flows slides a crisp translucent white-on-slate capsule behind the selected chip via spring physics while updating visible match rows smoothly.
- Instant match-highlight typography: every keystroke immediately re-filters the 12-item local index, wraps matched character spans in warm sunlit amber (#FEF08A) optical highlights, and updates per-category tabular counters with zero layout shift.
- Gesture-gated Web Audio micro-acoustics: Web Audio API synthesizes delicate tactile acoustics strictly after first user gesture — a soft crystalline rise on expand, a crisp porcelain click on collapse, a light detent tick on category switch, and a warm two-note confirmation chime on selecting a match — with instant mute toggle in Controls.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, spring morph overshoot and staggered row entrances degrade cleanly into crisp 110ms direct opacity and geometry updates.

## Imagery
100% code-crafted porcelain-glass surfaces, precision optical borders, layered gallery ambient shadows, warm match-highlight markers, and crisp Lucide vector glyphs — zero photographs, zero raster bitmaps, and zero external URLs.

## Tone
Luminous, architectural, porcelain-glass crisp, and optically precise — like a finely bevelled white sapphire instrument hovering over pure gallery white.

---
— Prompt by VibeFather · https://vibefather.ai/t/morphing-expandable-search-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
