---
name: "Retro Analog OKLCH Color Picker"
rounded: "full"
colors:
  warm_archival_linen: "#F4EFE6"
  press_ivory_stock: "#FAF6EE"
  recessed_rag_well: "#EFE8DA"
  archival_rule_border: "#D2C6B2"
  espresso_letterpress_ink: "#1F1A17"
  warm_sepia_graphite: "#6B5F52"
  vermilion_press_accent: "#D95134"
  aged_brass_detent: "#B0823E"
  litho_pine_pass: "#1F7A52"
  oxblood_caution: "#B83A2D"
typography:
  instrument_specimen_title_studio_wordmark: { family: "Fraunces", weights: [500, 600, 700] }
  harmony_tabs_controls_popover_wcag_badges: { family: "Inter", weights: [400, 500, 600] }
  oklch_hex_tailwind_tokens_ruler_ticks_contrast_ratios_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE tactile retro print-studio OKLCH color card dead-center on uniform #F4EFE6 with generous warm linen gallery margin on all four edges. At 1440x900 desktop, the instrument card measures a realistic reusable UI proportion of 512px wide by ~635px tall (never stretched artificially across 1440px), structured internally with 20px perimeter padding, a compact 64px specimen + WCAG contrast header, a crisp 192px tall 2D OKLCH chromatic canvas, three evenly spaced 44px analog graduated L/C/H slider rows with engraved ruler ticks, a compact 86px harmony swatch bay, and a 46px bottom 1-click HEX/OKLCH/Tailwind copy bar. At 390x844 mobile, the card adapts cleanly to calc(100vw - 24px) with compact 16px padding, responsive 3-column/stacked token copy slots, >=44px touch targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "18px tactile print-studio outer card frame with subtle inner recessed hairline, 12px 2D chromatic canvas well and specimen swatch chip, 9999px analog slider tracks and WCAG contrast status pills, 8px machined slider thumb carriage and harmony paint-chip swatches, 10px 1-click token copy buttons, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# Retro Analog OKLCH Color Picker — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm archival linen solid canvas (#F4EFE6) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Presents one tactile retro print-studio OKLCH color studio card opening alive on [DEFAULT_SWATCH_NAME] (L=[DEFAULT_L], C=[DEFAULT_C], H=[DEFAULT_H]deg). Combines a live 2D OKLCH Lightness x Chroma chromatic picker canvas (with subtle etched sRGB gamut contour and precision crosshair), three analog graduated Lightness/Chroma/Hue sliders with calibrated mechanical notch ticks and live computed rails, a specimen header with real-time WCAG 2.1 AA/AAA contrast ratio pills, a perceptual OKLCH harmony swatch strip switching cleanly between Analogous, Triad, and Complementary modes, and a 1-click HEX / OKLCH / Tailwind token copy bar with subtle user-gesture Web Audio mechanical notch clicks. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, UI/UX designers, frontend developers, and design-system maintainers seeking a tactile, perceptually accurate OKLCH color picker component.
- Tone: Retro print-studio warmth, archival linen tactility, mechanical precision, and crisp typographic clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Linen** `#F4EFE6` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero background gradients or patterns
- **Press Ivory Stock** `#FAF6EE` — Primary tactile print-studio OKLCH card chassis and specimen paper reference surface
- **Recessed Rag Well** `#EFE8DA` — Inset control trays, harmony segmented pill track, and token copy slot resting fill
- **Archival Rule Border** `#D2C6B2` — 1.5px structural card perimeter rule, hairline dividers, and mechanical ruler tick marks
- **Espresso Letterpress Ink** `#1F1A17` — High-contrast primary instrument typography, active segmented tab fill, and dark WCAG reference ink
- **Warm Sepia Graphite** `#6B5F52` — Secondary graduated ruler numerals, uppercase channel labels (LIGHTNESS, CHROMA, HUE), and helper tags
- **Vermilion Press Accent** `#D95134` — Default starter ink specimen swatch, slider thumb indicator hairline, and active studio dot
- **Aged Brass Detent** `#B0823E` — Warm metallic hover border accent, mechanical focus ring, and gamut contour highlight
- **Litho Pine Pass** `#1F7A52` — WCAG AA / AAA pass badge fill tint (#E6F4EC) and 1-click Copied checkmark confirmation
- **Oxblood Caution** `#B83A2D` — WCAG Fail badge accent and out-of-sRGB-gamut P3 notice tag

## Typography
- **Instrument specimen title & studio wordmark** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Harmony tabs, controls popover & WCAG badges** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **OKLCH/HEX/Tailwind tokens, ruler ticks, contrast ratios & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE tactile retro print-studio OKLCH color card dead-center on uniform #F4EFE6 with generous warm linen gallery margin on all four edges. At 1440x900 desktop, the instrument card measures a realistic reusable UI proportion of 512px wide by ~635px tall (never stretched artificially across 1440px), structured internally with 20px perimeter padding, a compact 64px specimen + WCAG contrast header, a crisp 192px tall 2D OKLCH chromatic canvas, three evenly spaced 44px analog graduated L/C/H slider rows with engraved ruler ticks, a compact 86px harmony swatch bay, and a 46px bottom 1-click HEX/OKLCH/Tailwind copy bar. At 390x844 mobile, the card adapts cleanly to calc(100vw - 24px) with compact 16px padding, responsive 3-column/stacked token copy slots, >=44px touch targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted retro print-studio canvas and vector craft: mathematically plotted HiDPI 2D OKLCH chromatic canvas with etched dashed sRGB gamut boundary curve, SVG engraved mechanical ruler graduation ticks along all three analog slider bays, tactile paper-stock inner rules and subtle brass registration corner marks inside the card, and Lucide icons (zero photographs, bitmaps, or external network assets).

## Shapes
- Border radius: 18px tactile print-studio outer card frame with subtle inner recessed hairline, 12px 2D chromatic canvas well and specimen swatch chip, 9999px analog slider tracks and WCAG contrast status pills, 8px machined slider thumb carriage and harmony paint-chip swatches, 10px 1-click token copy buttons, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Warm Archival Linen Studio Stage (min-h-[100dvh] w-full bg-[#F4EFE6] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Ink Specimen Header & Live WCAG Contrast Pill (Flex header row inside the 512px studio card with subtle 1px bottom archival divider (#D2C6B2/70) separating it from the 2D chromatic canvas.)
- 2D OKLCH Chromatic Canvas & Analog Graduated Sliders (Full card width 2D canvas well (rounded-[12px] border border-[#D2C6B2] overflow-hidden) stacked over a 3-row vertical slider bay (gap-3) with clean left channel badges and right 68px mono value readouts.)
- Perceptual Harmony Swatch Strip & 1-Click Token Copy Bar (Border-t border-[#D2C6B2]/70 pt-3.5 flex flex-col gap-3.5; harmony chips use grid-cols-5 (Analogous) or grid-cols-4 (Triad/Complementary) with responsive compact labels; copy bar uses a 3-slot responsive grid (grid-cols-1 sm:grid-cols-3 gap-2).)
- Corner Stage Chrome Pill & Controls / Code Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30; Controls popover at fixed bottom-[64px] right-4 z-40 w-[300px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#D2C6B2] bg-[#FAF6EE] p-4 shadow-[0_20px_50px_-14px_rgba(31,26,23,0.18)]; Code drawer at fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#362E28] bg-[#1A1614] text-[#F5F0E6].)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing copy, full design-system sidebar, open control toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT put background gradients, noise images, vignettes, or stripes across the default #F4EFE6 warm archival linen studio backdrop; keep the outer studio backdrop strictly uniform solid #F4EFE6.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use any real color-matching trademarks, swatch books, or proprietary system names (NEVER Pantone, RAL, Munsell, or Adobe — use only invented archival ink names).
- Don't: Do NOT display any calendar years or dates anywhere in visible UI copy.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the component behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT include backend API calls, source maps (build.sourcemap must be false), or copied third-party color picker library source.

## Motion
- 60fps 2D chromatic plane scrubbing: dragging the precision crosshair across the Lightness x Chroma canvas updates the live specimen swatch, slider positions, WCAG contrast ratios, harmony palette, and copy tokens synchronously with zero layout thrash.
- Live OKLCH slider graduation sync: dragging Lightness, Chroma, or Hue smoothly re-renders the dependent gradient rails and 2D gamut plane while firing quiet 10ms Web Audio mechanical notch ticks whenever crossing calibrated ruler steps.
- Harmony mode morph: switching between Analogous, Triad, and Complementary smoothly slides the active espresso-ink tab highlight over 180ms and cross-fades the swatch strip chips; clicking any harmony chip smoothly snaps the picker coordinates into that color.
- Live WCAG badge transition: as lightness shifts across 3.0:1, 4.5:1, and 7.0:1 thresholds, the AA/AAA pass pills crisp-transition between Litho Pine (#1F7A52) and Oxblood Caution (#B83A2D) with tabular ratio updates.
- 1-click token copy confirmation: clicking HEX, OKLCH, or Tailwind triggers a crisp 140ms press detent, mechanical Web Audio shutter click, and an instant 1.5s 'Copied' emerald state on that slot.
- Corner Controls popover and slide-over Code drawer open over 180ms-240ms and dismiss cleanly via Escape or outside click, respecting prefers-reduced-motion everywhere.

## Imagery
100% code-crafted retro print-studio canvas and vector craft: mathematically plotted HiDPI 2D OKLCH chromatic canvas with etched dashed sRGB gamut boundary curve, SVG engraved mechanical ruler graduation ticks along all three analog slider bays, tactile paper-stock inner rules and subtle brass registration corner marks inside the card, and Lucide icons (zero photographs, bitmaps, or external network assets).

## Tone
Retro print-studio warmth, archival linen tactility, mechanical precision, and crisp typographic clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/retro-analog-oklch-color-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
