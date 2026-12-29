---
name: "Mobile Photo Grid Lightbox Pinch"
rounded: "none"
colors:
  obsidian_studio_backdrop: "#090A0E"
  editorial_card_surface: "#11131A"
  lightbox_veil: "#050608"
  terracotta_sunbeam_accent: "#D97757"
  cobalt_zenith_accent: "#60A5FA"
  solstice_ochre_accent: "#EAB308"
  gallery_bone_ink: "#F2F0EC"
  graphite_meta_ink: "#8A8F9E"
typography:
  editorial_serif_titles: { family: "Cormorant Garamond", weights: [500, 600] }
  clean_ui_controls: { family: "Instrument Sans", weights: [400, 500, 600] }
  plate_numbers_optical_metadata: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered zero-chrome studio stage with w-[min(368px,calc(100vw-32px))] gallery card, 16px outer card padding, 10px 2x2 grid gap, and generous breathable margins inside the fullscreen lightbox overlay."
radius: "24px outer gallery card, configurable 14px default photo tile radius (switchable to 6px Sharp or 20px Editorial in Controls), 9999px floating lightbox toolbar pills and dot indicators."
---

# Mobile Photo Grid Lightbox Pinch — Design System

## Overview
A museum-grade standalone Mobile 2x2 Editorial Photo Grid with Shared-Element Zoom Lightbox component centered on a zero-chrome obsidian studio stage (#090A0E). Featuring four original high-craft geometric architectural vector art prints for [BRAND], tapping any plate smoothly expands via FLIP shared-element geometry into a dark immersive lightbox supporting double-tap and two-finger pinch zoom, bounded pan drag, horizontal swipe navigation, and elastic pull-down dismissal back into the grid tile.

- Audience: Design engineers, creative developers, and mobile product teams crafting tactile image viewers, editorial galleries, and portfolio lightboxes.
- Tone: Quiet, museum-curated dark editorial minimalism with architectural precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Backdrop** `#090A0E` — Pure solid full-viewport studio stage canvas
- **Editorial Card Surface** `#11131A` — Compact dark gallery card housing with 1px muted hairline frame
- **Lightbox Veil** `#050608` — Deep immersive backdrop behind expanded artwork that fades proportionally during pull-down dismiss
- **Terracotta Sunbeam Accent** `#D97757` — Warm architectural highlight anchoring Plate 01 and active subtle editorial accents
- **Cobalt Zenith Accent** `#60A5FA` — Cool skylight architectural contrast anchoring Plate 02
- **Solstice Ochre Accent** `#EAB308` — Warm helical light shaft accent anchoring Plate 03
- **Gallery Bone Ink** `#F2F0EC` — Primary editorial serif title and lightbox caption ink
- **Graphite Meta Ink** `#8A8F9E` — Monospace plate numbers, lens metadata, and subtle gesture cues

## Typography
- **Editorial Serif Titles** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Clean UI Controls** — Instrument Sans (OFL), weights 400/500/600. Self-host the font files.
- **Plate Numbers & Optical Metadata** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered zero-chrome studio stage with w-[min(368px,calc(100vw-32px))] gallery card, 16px outer card padding, 10px 2x2 grid gap, and generous breathable margins inside the fullscreen lightbox overlay.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn bespoke SVG architectural art prints (zero external images, zero stock photography, zero real landmarks): Plate 01 'Cantilever Atrium' (diagonal terracotta sunlight slicing fluted brutalist ribs), Plate 02 'Oculus Vault' (cool cobalt-silver zenithal ellipse across curved concrete arches), Plate 03 'Solstice Stair' (amber helical stairwell geometry with nested light crescents), and Plate 04 'Monolith Pavilion' (sage-tinted still water reflecting twin travertine slabs and mist glow), each enhanced with subtle toggleable SVG noise grain.

## Shapes
- Border radius: 24px outer gallery card, configurable 14px default photo tile radius (switchable to 6px Sharp or 20px Editorial in Controls), 9999px floating lightbox toolbar pills and dot indicators. (token: `none`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#090A0E] flex items-center justify-center p-4 relative.)
- Standalone 2x2 Editorial Photo Grid Card (w-[min(368px,calc(100vw-32px))] rounded-[24px] bg-[#11131A] border border-white/[0.09] shadow-[0_28px_80px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.06)] p-4 flex flex-col gap-3.5. Grid uses grid-cols-2 gap-2.5 with switchable aspect-square (default) or aspect-[4/5].)
- Shared-Element Pinch & Elastic-Dismiss Lightbox (fixed inset-0 z-40 flex flex-col justify-between bg-[#050608] p-4 sm:p-6 touch-none select-none overflow-hidden. Artwork viewport centers cleanly with max-w-[min(560px,92vw)] and aspect ratio matching the selected tile while allowing zoomed content to span the full canvas cleanly.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Drawers constrain width to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto for 0px overflow at 390x844.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, navbar, marketing headline, explanatory paragraph, or visible page footer outside the standalone 2x2 photo grid card; keep the studio backdrop pure #090A0E.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code wrapper (including its popovers and the [CREDIT] link tucked inside the Controls drawer).
- Don't: Do NOT load any external images, stock photos, CDN fonts, or remote scripts; draw all four architectural art prints 100% locally in crisp scalable SVG.
- Don't: Do NOT draw a fake phone frame, notch, status bar, or recognizable commercial hardware silhouette.
- Don't: Do NOT reference any real social platforms, camera makers, mobile operating systems, or third-party brands.
- Don't: Do NOT show any calendar dates, months, timestamps, or years anywhere in EXIF metadata, plate labels, or UI copy.
- Don't: Do NOT emit source maps in dist/ or use absolute /assets/ URLs; keep vite base as './' and guarantee zero horizontal overflow at 390x844 mobile and zero console errors.

## Motion
- Shared-element FLIP open/close measures the origin tile bounding box and animates translate3d + scale smoothly over 340ms using a crisp editorial spring curve cubic-bezier(0.22, 1, 0.36, 1) directly into the centered lightbox frame and back on dismiss.
- Double-tap (within 280ms) or double-click toggles smoothly between 1.0x and 2.2x zoom anchored to the pointer focal point over 240ms.
- Multi-touch two-finger pinch and trackpad/mouse wheel continuously scale between 1.0x and 3.0x with immediate 1:1 response and smooth rubber-band clamping at pan edges.
- Horizontal swipe at 1.0x zoom tracks finger drag 1:1 with adjacent plate peeking, committing next/previous transition on >22% drag or brisk flick velocity.
- Vertical pull-down at 1.0x zoom attenuates scale (1.0 down to 0.84) and lightbox backdrop opacity (1.0 down to 0.25); releasing beyond 110px completes the FLIP return into the active plate's grid tile, while shorter drags spring crisply back to center.
- All spring transitions respect prefers-reduced-motion: reduce by switching to clean opacity cross-fades.

## Imagery
100% pure code-drawn bespoke SVG architectural art prints (zero external images, zero stock photography, zero real landmarks): Plate 01 'Cantilever Atrium' (diagonal terracotta sunlight slicing fluted brutalist ribs), Plate 02 'Oculus Vault' (cool cobalt-silver zenithal ellipse across curved concrete arches), Plate 03 'Solstice Stair' (amber helical stairwell geometry with nested light crescents), and Plate 04 'Monolith Pavilion' (sage-tinted still water reflecting twin travertine slabs and mist glow), each enhanced with subtle toggleable SVG noise grain.

## Tone
Quiet, museum-curated dark editorial minimalism with architectural precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-photo-grid-lightbox-pinch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
