---
name: "Hand-Drawn Sketch Poll Vote Card"
rounded: "full"
colors:
  warm_cream_notebook_stage: "#FAF7F0"
  cotton_cardstock_cream: "#FFFDF8"
  archival_fineliner_ink: "#231F20"
  warm_pencil_graphite: "#6B6258"
  soft_paper_shadow: "#E5DEC9"
  tangerine_marker: "#F2845C"
  sage_leaf_marker: "#72B896"
  honey_highlighter: "#F2C14E"
  dusty_periwinkle_marker: "#8E9BE0"
  kraft_paper_finish: "#F0E7D5"
  chalkboard_ink_finish: "#1C1E22"
typography:
  hand_drawn_poll_question_headline_celebratory_accents: { family: "Caveat", weights: [600, 700] }
  poll_option_labels_hints_friendly_sketch_buttons: { family: "Patrick Hand", weights: [400] }
  tabular_vote_percentages_vote_counts_tsx_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE organic hand-drawn SVG poll card dead-center over generous #FAF7F0 cream whitespace. Desktop card width clamp(430px, 36vw, 500px) with 24px-28px internal padding, 12px vertical rhythm between the 4 roomy (>=54px tall) option rows, and a clean sketched footer bar. Mobile 390x844 spans calc(100vw - 28px) with 20px internal padding and strictly 0px horizontal overflow. Outer bottom-right chrome pill pins strictly at 16px inset (bottom-4 right-4)."
radius: "Organic hand-drawn SVG Bezier contours (approximately 14px–18px irregular sketchbook corners on outer card, 10px–12px hand-sketched corners on poll option boxes); 9999px sketched capsule on the bottom-right corner chrome pill; 14px sketched border on Controls popover."
---

# Hand-Drawn Sketch Poll Vote Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm cream notebook solid canvas (#FAF7F0) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE organic hand-drawn SVG ink-border community poll card asking '[POLL_QUESTION]' across 4 fictional craft-tool options. Clicking any option animates a hand-drawn diagonal marker/crosshatch SVG fill bar with jittered ink strokes, smooth counting vote percentages, a celebratory hand-drawn checkmark doodle with tiny ink burst strokes, and gentle gesture-gated felt-tip pen scratch Web Audio SFX. Supports switching votes anytime or clicking Reset to clear the vote. Mute toggle, paper-finish/marker-style Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Indie makers, newsletter writers, creative communities, and frontend designers building warm hand-drawn interactive widgets in React and Tailwind CSS.
- Tone: Warm, handcrafted, sketchbook-authentic, friendly, and playfully expressive — like black archival fineliner ink and pastel artist markers on heavy cream cotton paper.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cream Notebook Stage** `#FAF7F0` — Default uniform 100dvh pure solid studio backdrop
- **Cotton Cardstock Cream** `#FFFDF8` — Warm archival sketchbook poll card surface
- **Archival Fineliner Ink** `#231F20` — Hand-drawn SVG ink borders, display poll question, option text, and checkmark doodles (>15:1 contrast)
- **Warm Pencil Graphite** `#6B6258` — Secondary hints, total vote count, and subtle helper annotations (>5.5:1 contrast)
- **Soft Paper Shadow** `#E5DEC9` — Warm hand-offset paper shadow underneath the sketch card
- **Tangerine Marker** `#F2845C` — Option 1 diagonal crosshatch marker fill and celebratory sparkle accent
- **Sage Leaf Marker** `#72B896` — Option 2 diagonal crosshatch marker fill
- **Honey Highlighter** `#F2C14E` — Option 3 marker fill and hand-drawn underline accent beneath the top badge
- **Dusty Periwinkle Marker** `#8E9BE0` — Option 4 diagonal crosshatch marker fill
- **Kraft Paper Finish** `#F0E7D5` — Alternate warm studio canvas finish in Controls popover
- **Chalkboard Ink Finish** `#1C1E22` — Alternate dark chalkboard sketch studio finish in Controls popover

## Typography
- **Hand-drawn poll question headline & celebratory accents** — Caveat (OFL), weights 600/700. Self-host the font files.
- **Poll option labels, hints & friendly sketch buttons** — Patrick Hand (OFL), weights 400. Self-host the font files.
- **Tabular vote percentages, vote counts & TSX code drawer** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE organic hand-drawn SVG poll card dead-center over generous #FAF7F0 cream whitespace. Desktop card width clamp(430px, 36vw, 500px) with 24px-28px internal padding, 12px vertical rhythm between the 4 roomy (>=54px tall) option rows, and a clean sketched footer bar. Mobile 390x844 spans calc(100vw - 28px) with 20px internal padding and strictly 0px horizontal overflow. Outer bottom-right chrome pill pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn organic SVG ink borders, diagonal crosshatch marker fills, celebratory checkmark doodles, and corner pencil star accents — zero external textures, raster images, or URLs.

## Shapes
- Border radius: Organic hand-drawn SVG Bezier contours (approximately 14px–18px irregular sketchbook corners on outer card, 10px–12px hand-sketched corners on poll option boxes); 9999px sketched capsule on the bottom-right corner chrome pill; 14px sketched border on Controls popover. (token: `full`)

## Components
- Pure Warm Cream Notebook Studio Stage (min-h-[100dvh] w-full bg-[#FAF7F0] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Organic SVG Ink-Border Poll Header (px-6 pt-6 pb-4 flex flex-col gap-1.5 relative.)
- 4 Interactive Crosshatch Marker Poll Options (px-6 py-2 flex flex-col gap-3; each option button min-h-[56px] relative overflow-hidden flex items-center justify-between px-4 py-3.)
- Sketched Footer Tally & Reset Vote Bar (px-6 pt-3 pb-5 flex items-center justify-between gap-3.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, multi-poll dashboard, sidebar, or page footer outside the centered sketch poll card.
- Don't: Do NOT draw full-viewport ruled notebook lines, dot grids, or paper textures reaching the outer #FAF7F0 studio backdrop perimeter; keep the outer studio backdrop strictly uniform solid #FAF7F0.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use real design-tool or software trademarks inside the poll options or copy.
- Don't: Do NOT display any calendar dates, poll deadlines, or years anywhere in UI copy.
- Don't: Do NOT load external raster paper images, CDN fonts, or external audio files; draw all ink borders and marker fills in inline SVG and synthesize felt-tip pen scratch audio via Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT initialize or play Web Audio before the first user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the poll card behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome inside SketchPollVoteCard.tsx or the exported Copy TSX snippet.

## Motion
- Hand-drawn diagonal marker/crosshatch fill reveal: clicking any option expands its SVG clipped diagonal marker/crosshatch fill cleanly over 420ms cubic-bezier(0.22, 1, 0.36, 1) with subtle sketchy stroke draw-in.
- Smooth counting vote percentages: vote totals and percentages interpolate smoothly over 360ms using requestAnimationFrame and tabular-nums whenever a vote is cast, switched, or reset.
- Celebratory hand-drawn checkmark doodle: selecting an option draws a lively ink checkmark and 3 tiny sparkle ticks via SVG stroke-dashoffset over 280ms.
- Tactile sketch option hover wobble: hovering any option lifts the hand-drawn box -1.5px with subtle warm ink shadow emphasis.
- Gesture-gated felt-tip pen scratch audio: soft synthesized Web Audio marker shading sweep on vote/switch and eraser swoosh on Reset, controlled from data-vf-stage-chrome.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, marker fills, checkmark doodles, and percentage readouts update cleanly in 100ms without wobble.

## Imagery
100% original code-drawn organic SVG ink borders, diagonal crosshatch marker fills, celebratory checkmark doodles, and corner pencil star accents — zero external textures, raster images, or URLs.

## Tone
Warm, handcrafted, sketchbook-authentic, friendly, and playfully expressive — like black archival fineliner ink and pastel artist markers on heavy cream cotton paper.

---
— Prompt by VibeFather · https://vibefather.ai/t/hand-drawn-sketch-poll-vote-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
