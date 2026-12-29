---
name: "Spatial File Tree Breadcrumb Bar"
rounded: "full"
colors:
  warm_paper_canvas: "#FBFBF9"
  crisp_sheet: "#FFFFFF"
  warm_charcoal: "#1C1917"
  quiet_indigo: "#4338CA"
  indigo_whisper: "#EEF2FF"
  forest_sage: "#15803D"
  terracotta_ink: "#C2410C"
  stone_well: "#F5F4F0"
  stone_muted: "#57534E"
  hairline_stone: "#E7E5E0"
typography:
  workspace_ui_folder_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  paths_file_badges_keycaps_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport centered stage (min-h-[100dvh] flex items-center justify-center p-4 sm:p-8) holding a single unified component assembly constrained to max-w-[660px] w-full, with a 52px-tall breadcrumb rail separated by an 8px spatial gap from the anchored folder tree panel (max-h-[440px] internal list), and 16px inset for the bottom-right corner chrome pill."
radius: "16px outer breadcrumb rail and folder tree card radius, 10px search input and active tree row radius, 6px file-type badge and keycap radius, and full pill radius (9999px) for status indicators and corner chrome."
---

# Spatial File Tree Breadcrumb Bar — Design System

## Overview
A standalone, calm-workspace multi-level breadcrumb bar and anchored collapsible folder tree navigator for [BRAND] with clickable sibling menus, color-coded file badges, inline segment renaming, live slash-path copying, and keyboard quick-jump filtering—staged alone on a pure uniform warm-paper canvas with a minimal corner chrome pill for presets, subtle sound toggle, and copyable TSX code.

- Audience: Product designers, frontend engineers, and developer-tool teams building documentation portals, cloud file managers, or collaborative editors who need a refined drop-in spatial path navigator.
- Tone: Calm, editorial, uncluttered workspace craft with warm tactile restraint and sharp typographic hierarchy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Paper Canvas** `#FBFBF9` — Flat uniform full-viewport daylight studio backdrop with zero patterns or outer chrome
- **Crisp Sheet** `#FFFFFF` — Primary breadcrumb rail and anchored spatial folder tree popover surface
- **Warm Charcoal** `#1C1917` — Primary file names, active breadcrumb segment text, and crisp heading labels
- **Quiet Indigo** `#4338CA` — Active selected tree node accent bar, keyboard focus highlight, and TSX badge ink
- **Indigo Whisper** `#EEF2FF` — Soft highlight wash behind the active tree item and TSX file type badge
- **Forest Sage** `#15803D` — Path-copied confirmation badge, synced status indicator dots, and SVG file badge ink
- **Terracotta Ink** `#C2410C` — MDX document file-type badge accent paired with warm apricot wash (#FFF7ED)
- **Stone Well** `#F5F4F0` — Quick-jump filter well, subtle row hover fill, and keyboard shortcut keycap pills
- **Stone Muted** `#57534E` — Parent breadcrumb segments, file size metadata, and keyboard hint captions (>= 7:1 WCAG AA contrast)
- **Hairline Stone** `#E7E5E0` — 1px outer card borders, nested folder vertical guide rails, and subtle dividers

## Typography
- **Workspace UI & Folder Labels** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Paths, File Badges, Keycaps & TSX Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered stage (min-h-[100dvh] flex items-center justify-center p-4 sm:p-8) holding a single unified component assembly constrained to max-w-[660px] w-full, with a 52px-tall breadcrumb rail separated by an 8px spatial gap from the anchored folder tree panel (max-h-[440px] internal list), and 16px inset for the bottom-right corner chrome pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-crafted vector UI: custom inline SVG geometric workspace emblem for [BRAND], crisp 1.5px stroke icons from lucide-react, semantic color-coded monospace extension badges (MDX, TSX, JSON, SVG, SQL), and zero external bitmaps.

## Shapes
- Border radius: 16px outer breadcrumb rail and folder tree card radius, 10px search input and active tree row radius, 6px file-type badge and keycap radius, and full pill radius (9999px) for status indicators and corner chrome. (token: `full`)

## Components
- Pure Studio Canvas Stage (Full viewport height flex container (min-h-[100dvh] w-full flex items-center justify-center bg-[#FBFBF9] px-4 py-8 sm:px-8) centering the component at realistic reusable workspace dimensions (w-full max-w-[660px]) with zero horizontal overflow on 1440x900 desktop and 390x844 mobile.)
- Multi-Level Spatial Breadcrumb Rail (Single-row flex rail (min-h-[52px] px-3 py-2 flex items-center justify-between gap-2) with overflow-safe truncation; on mobile (< 640px), intermediate folders collapse automatically into an interactive '…' dropdown chip so root, active file, copy, and tree toggle remain spacious with >= 44px tap targets.)
- Quick-Jump Filter & Collapsible Folder Tree Panel (Crisp Sheet (#FFFFFF) rounded-16px card with 1px Hairline Stone (#E7E5E0) border, soft architectural shadow, internal 8px padding, and crisp 1px vertical indent lines at each tree depth; keyboard arrow keys (ArrowUp / ArrowDown / ArrowLeft / ArrowRight / Enter) traverse visible nodes seamlessly with visible focus ring.)
- Spatial Tree Status & Keyboard Hint Strip (Compact flex strip (px-3.5 py-2 border-t border-[#E7E5E0] bg-[#FAF9F6] rounded-b-[16px] flex items-center justify-between gap-2 text-xs text-[#57534E]); keycap hints hide gracefully on narrow 390px screens while keeping the live path count clean.)
- Corner Stage Chrome Pill & TSX Code Drawer (Fixed bottom-right wrapper (fixed bottom-4 right-4 z-40) carrying data-vf-stage-chrome='' styled as a translucent porcelain pill (bg-white/90 backdrop-blur-md border border-[#E7E5E0] rounded-full p-1 shadow-sm flex items-center gap-1). The code drawer stays closed by default and opens as a clean 460px sheet (full-width on 390px mobile) also tagged with data-vf-stage-chrome=''.)

## Do's and Don'ts
- Don't: Do not surround the breadcrumb and tree component with marketing headers, landing copy, sidebars, desktop OS window frames, or footers—keep the viewport a pure uniform #FBFBF9 daylight canvas.
- Don't: Do not omit the exact attribute data-vf-stage-chrome on the bottom-right corner chrome pill wrapper and its collapsible TSX code drawer overlay.
- Don't: Do not open the component with the folder tree collapsed; always open directly in its signature active state with the breadcrumb rail and expanded 3-level folder tree visible.
- Don't: Do not stretch the component across 1440px; keep realistic reusable workspace dimensions (max-w-[660px]) centered cleanly on the studio canvas.
- Don't: Do not reference real IDE, design tool, or note-taking brand names, proprietary file icon names, competitor names, or calendar years/dates anywhere in copy or file names.
- Don't: Do not load Google Fonts, remote CDN scripts, or external audio/image assets; self-host all Fontsource packages and synthesize subtle UI clicks solely via the Web Audio API.
- Don't: Do not emit source maps or require any backend filesystem API; configure base: './' and build.sourcemap: false in vite.config.ts.
- Don't: Do not allow horizontal overflow at 390x844 mobile; collapse middle breadcrumb segments into an interactive ellipsis popover on small screens and maintain >= 44px touch targets.

## Motion
- Folder expand/collapse uses smooth height and opacity spring transitions (220ms cubic-bezier(0.22, 1, 0.36, 1)) with 90-degree chevron rotation.
- Active tree selection indicator glides smoothly between items with Framer Motion shared layoutId (stiffness 480, damping 36).
- Breadcrumb trail segments animate in gently from right (x: 8 to 0, 180ms) whenever navigation descends into a deeper folder or switches sibling files.
- Copy path button morphs from Copy icon to Forest Sage Check badge for 1800ms with a crisp micro-scale spring.
- All spring transitions collapse to instant clean state swaps under prefers-reduced-motion.

## Imagery
Pure code-crafted vector UI: custom inline SVG geometric workspace emblem for [BRAND], crisp 1.5px stroke icons from lucide-react, semantic color-coded monospace extension badges (MDX, TSX, JSON, SVG, SQL), and zero external bitmaps.

## Tone
Calm, editorial, uncluttered workspace craft with warm tactile restraint and sharp typographic hierarchy.

---
— Prompt by VibeFather · https://vibefather.ai/t/spatial-file-tree-breadcrumb-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
