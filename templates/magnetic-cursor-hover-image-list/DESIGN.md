---
name: "Magnetic Cursor Hover Image List"
rounded: "none"
colors:
  bone_paper: "#F4F1EB"
  gallery_mat: "#FAF8F4"
  stark_ink: "#141413"
  graphite_muted: "#6B6860"
  signal_vermilion: "#D94326"
  atelier_cobalt: "#1D4ED8"
  botanical_pine: "#134E4A"
  warm_ochre: "#C87D28"
typography:
  editorial_row_titles_poster_display_numerals: { family: "Cormorant Garamond", weights: [500, 600] }
  discipline_pills_controls_monograph_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  ordinal_indices_plate_numbers_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport flex-centered zero-chrome stage (min-h-screen w-full px-4 py-8 md:px-12 md:py-12). Standalone list container has max-w-[980px] w-full; each of the 5 rows has generous vertical padding (py-5 md:py-7) bounded by crisp 1px #141413 hairline dividers. Desktop floating preview card measures 288px wide by 368px tall (4:5 gallery poster + 32px bottom plate caption bar). Mobile (< 768px) adapts cleanly inside max-w-[358px] with zero horizontal overflow and inline expanded poster cards."
radius: "List rows 0px (razor-sharp architectural grid), floating preview card 6px outer frame / 2px inner artwork window, discipline tags 9999px (crisp pill), corner controls pills 9999px."
---

# Magnetic Cursor Hover Image List — Design System

## Overview
Build a standalone, zero-chrome Magnetic Cursor Hover Image List UI component for [BRAND] centered on a warm bone-white architectural studio canvas (#F4F1EB). Five stark black-hairline editorial index rows display an ordinal number, high-contrast serif title, geometric sans discipline tag, and directional arrow. Hovering smoothly glides a floating portrait preview card tracked to the cursor with 60fps spring inertia and horizontal velocity tilt, cross-sliding between five bespoke modernist SVG gallery posters—with a poised idle auto-preview resting cleanly on row 2 at initial load and a minimal bottom-right Controls & Code pill.

- Audience: Design engineers, editorial art directors, portfolio builders, and frontend developers seeking a reusable magnetic cursor-following gallery index component.
- Tone: Architectural monograph — restrained, razor-sharp hairlines, tactile gallery paper warmth, confident modernist pigment accents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Bone Paper** `#F4F1EB` — Full-viewport zero-chrome editorial studio stage background
- **Gallery Mat** `#FAF8F4` — Floating preview card mat border, code modal surface, and subtle active row tint
- **Stark Ink** `#141413` — 1px architectural hairline dividers, serif row titles, active discipline pill fill
- **Graphite Muted** `#6B6860` — Ordinal index numbers, inactive row text dimming, monospace plate metadata
- **Signal Vermilion** `#D94326` — Active row indicator beacon, Poster 01 architectural sun disc, and editorial focus accent
- **Atelier Cobalt** `#1D4ED8` — Poster 02 sculptural pigment ground and visual contrast anchor
- **Botanical Pine** `#134E4A` — Poster 04 conservatory elevation field and secondary pigment tone
- **Warm Ochre** `#C87D28` — Poster 02 & 05 ceramic and textile geometric highlights

## Typography
- **Editorial row titles & poster display numerals** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Discipline pills, controls & monograph captions** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Ordinal indices, plate numbers & code drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport flex-centered zero-chrome stage (min-h-screen w-full px-4 py-8 md:px-12 md:py-12). Standalone list container has max-w-[980px] w-full; each of the 5 rows has generous vertical padding (py-5 md:py-7) bounded by crisp 1px #141413 hairline dividers. Desktop floating preview card measures 288px wide by 368px tall (4:5 gallery poster + 32px bottom plate caption bar). Mobile (< 768px) adapts cleanly inside max-w-[358px] with zero horizontal overflow and inline expanded poster cards.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Five bespoke, museum-grade modernist vector art posters drawn purely in inline SVG (no external URLs or bitmaps): layered geometric architecture, sculptural vessel silhouettes, editorial specimen typography, botanical glasshouse domes, and woven kinetic bands, each finished with subtle inline SVG grain and catalog registration ticks.

## Shapes
- Border radius: List rows 0px (razor-sharp architectural grid), floating preview card 6px outer frame / 2px inner artwork window, discipline tags 9999px (crisp pill), corner controls pills 9999px. (token: `none`)

## Components
- Zero-Chrome Bone-White Studio Stage (Full-viewport container (min-h-screen w-full flex items-center justify-center overflow-x-hidden px-4 py-8 md:px-12) cleanly centered at both 1440x900 desktop and 390x844 mobile.)
- Five-Row Stark Hairline Editorial Index (Clean 4-column editorial flex/grid alignment per row (ordinal 56px, flexible serif title, right-aligned discipline pill, 36px arrow slot). On mobile (< 768px), ordinal + title stack cleanly above the discipline pill + arrow with >= 48px touch height, and tapping a row smoothly expands its bespoke 4:3 SVG poster inline right beneath the title (with row 02 pre-expanded on mobile load).)
- Magnetic Spring-Tracked Floating Poster Card (Fixed/absolute desktop overlay layer (hidden on mobile < 768px where inline row cards take over) positioned smoothly via GPU-accelerated translate3d and rotateZ transforms clamped strictly inside the viewport.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 container tagged with data-vf-stage-chrome; popovers open upward with zero layout shift.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, marketing hero section, intro paragraph, navigation bar, sidebar, or page footer outside the standalone 5-row index component—keep the #F4F1EB bone-white studio stage 100% pure and zero-chrome.
- Don't: Do NOT omit the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 floating Controls/Code/Credit wrapper so automated thumbnail and hover-video capture frames only the clean editorial component.
- Don't: Do NOT use any real design studios, fashion labels, architecture firms, museums, or award showcase brand names anywhere in rows, posters, metadata, or code.
- Don't: Do NOT display any calendar dates, exhibition years, or copyright years on rows, poster plates, or modals (use ordinal plate numbers like '01'–'05' and edition labels instead).
- Don't: Do NOT fetch external images, stock photos, CDN fonts, or external scripts; render all 5 posters as rich, high-craft inline SVG vector compositions and bundle fonts via Fontsource.
- Don't: Do NOT leave the initial desktop screen looking like plain text with no visible poster—open directly in the poised idle preview state showcasing Row 02's floating tilted SVG poster card.
- Don't: Do NOT allow horizontal overflow on 390x844 mobile viewports; smoothly switch to inline tap-to-expand poster previews on touch widths.
- Don't: Set base: './' and sourcemap: false in vite.config.ts, and document all font and icon licenses in ASSETS.md at the project root.

## Motion
- 60fps requestAnimationFrame spring simulation smoothly tracks the floating preview card toward cursor coordinates with configurable stiffness (default 0.14) and clamps safely within viewport boundaries.
- Instantaneous horizontal velocity drives dynamic card rotation tilt (clamp(-12deg, vx * 0.11, 12deg)) plus subtle scale elevation (0.96 -> 1.0) on enter/leave.
- Switching active rows slides a stacked 5-poster vertical filmstrip smoothly inside the masked card window (420ms cubic-bezier(0.22, 1, 0.36, 1)) or performs a crisp optical cross-fade with slight scale settle (1.06 -> 1.0), configurable in Controls.
- Hovered row shifts its serif title 16px right with subtle italic emphasis while non-hovered rows dim smoothly to 38% opacity over 240ms and the right arrow glides 4px diagonally up-right.
- Idle auto-preview rests visibly on row 02 at initial load with a delicate sinusoidal vertical breath (±4px over 3.8s) and optional gentle row-cycling, immediately handing control to the live cursor on first pointer movement; respects prefers-reduced-motion cleanly.

## Imagery
Five bespoke, museum-grade modernist vector art posters drawn purely in inline SVG (no external URLs or bitmaps): layered geometric architecture, sculptural vessel silhouettes, editorial specimen typography, botanical glasshouse domes, and woven kinetic bands, each finished with subtle inline SVG grain and catalog registration ticks.

## Tone
Architectural monograph — restrained, razor-sharp hairlines, tactile gallery paper warmth, confident modernist pigment accents.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-cursor-hover-image-list · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
