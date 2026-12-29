---
name: "Mini Map Pin Drop Zoom FX"
rounded: "full"
colors:
  warm_alabaster: "#F4F1EB"
  limestone_block: "#E5DFD4"
  canal_celadon: "#CBE2DD"
  botanical_sage: "#D9E8D3"
  editorial_crimson: "#E11D48"
  amber_star: "#D97706"
  espresso_ink: "#18181B"
  frosted_paper: "#FFFFFF"
typography:
  editorial_venue_headline_on_the_frosted_callout_card: { family: "Instrument Serif", weights: [400] }
  venue_subtitle_street_typography_district_badges_and_studio_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  map_coordinates_scale_bar_clip_timecode_and_code_export: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. In Full-Bleed mode, stylized vector cartography fills edge-to-edge while keeping the crimson pin slightly below center so the blooming frosted callout card has generous headroom (44px+ desktop, 20px mobile side margins). In Transparent Mini-Map mode, the map renders inside a centered beveled rounded card surrounded by clean alpha transparency. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile)."
radius: "Stylized city blocks use crisp 3px–5px architectural corners; frosted venue callout card uses 20px luminous glass radius with a 12px inner venue thumbnail frame; Transparent Mini-Map card uses 26px radius; floating studio pill uses 9999px radius and collapsible drawer uses 16px soft editorial corners."
---

# Mini Map Pin Drop Zoom FX — Design System

## Overview
A pure full-viewport 60fps editorial vector city map push-in and elastic crimson pin-drop callout motion studio for [BRAND]. The camera glides smoothly over procedural geometric city blocks, parks, and a waterfront canal into a target plaza, an elastic crimson pin slams down with concentric expanding radar ripples, and a frosted-glass editorial venue card blooms open with a procedural architectural thumbnail, [BRAND] title, [PLACE_SUBTITLE], [DISTRICT_TAG], and star [RATING]. Includes Light Daylight and Midnight Atlas map themes, Transparent PiP Mini-Map overlay mode, synthesized Web Audio pop foley, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Travel vloggers, real-estate video editors, hospitality marketers, editorial filmmakers, and motion developers needing trademark-free 60fps map pin-drop callouts and transparent overlay exports.
- Tone: Editorial sunlit cartography, frosted daylight calm, architectural minimal, tactile, and crisp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#F4F1EB` — Primary editorial sunlit map canvas ground in Daylight mode
- **Limestone Block** `#E5DFD4` — Geometric architectural building footprints with soft isometric offset shadows
- **Canal Celadon** `#CBE2DD` — Serene editorial waterfront canal ribbon and subtle shoreline contour
- **Botanical Sage** `#D9E8D3` — Geometric neighborhood park polygons and stylized canopy accents
- **Editorial Crimson** `#E11D48` — Sculpted elastic location pin, animated approach route dashes, and expanding radar ripples
- **Amber Star** `#D97706` — Warm venue rating star badge and sunlit highlight tint inside the architectural thumbnail
- **Espresso Ink** `#18181B` — High-contrast serif venue headline, crisp map labels, and dark control ink
- **Frosted Paper** `#FFFFFF` — Luminous translucent frosted venue callout card surface and crisp primary avenues

## Typography
- **Editorial venue headline on the frosted callout card** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Venue subtitle, street typography, district badges, and studio UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Map coordinates, scale bar, clip timecode, and code export** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. In Full-Bleed mode, stylized vector cartography fills edge-to-edge while keeping the crimson pin slightly below center so the blooming frosted callout card has generous headroom (44px+ desktop, 20px mobile side margins). In Transparent Mini-Map mode, the map renders inside a centered beveled rounded card surrounded by clean alpha transparency. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets or map tiles: warm alabaster ground (or deep slate Midnight Atlas), geometric city building footprints with crisp architectural shadow offsets, botanical park polygons with minimalist tree clusters, turquoise curved canal with subtle water contour lines, arterial avenues and secondary lanes with invented street labels (Alder Terrace, Canal Walk, Marais Way, Linden Plaza), animated dashed route line, sculpted glossy crimson pin with expanding radar ripples, and a crisp layered procedural vector venue vignette (Sunlit Cafe Arch, Harbour Gallery, Botanical Pavilion, or Alpine Loft).

## Shapes
- Border radius: Stylized city blocks use crisp 3px–5px architectural corners; frosted venue callout card uses 20px luminous glass radius with a 12px inner venue thumbnail frame; Transparent Mini-Map card uses 26px radius; floating studio pill uses 9999px radius and collapsible drawer uses 16px soft editorial corners. (token: `full`)

## Components
- Full-Viewport Editorial Vector Map & Pin-Drop Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Camera framing and frosted callout card width scale cleanly across viewports so 1440×900 desktop showcases sweeping architectural avenues with a spacious horizontal callout card, while 390×844 mobile scales the callout card neatly within viewport margins above the crimson pin with crisp legibility, zero edge clipping, and zero horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guides.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; switches cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not load any external map tiles, map SDKs, venue photographs, font CDNs, audio files, or third-party scripts; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not include any real mapping service names, logos, attributions, commercial venue brands, video editing software names, or competitor platforms anywhere in the map, UI, code, or generated snippets.
- Don't: Do not display any calendar dates, years, opening dates, or wall-clock timestamps anywhere in the map or UI (only map coordinates, star rating, distance, and clip playback seconds like 04.2s / 07.0s).
- Don't: Do not add any top website navigation bar, persistent sidebar, marketing copy sections, travel guides, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not use Math.random() inside renderAt(elapsedSec) — keep city blocks, camera push-in, elastic pin physics, radar rings, and card bloom 100% deterministic for repeatable scrubbing and frame-accurate WebM/PNG export.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Don't: Do not allow clipped frosted venue callout cards, illegible street text, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps 7.0-second editorial cartography reveal via renderAt(ctx, width, height, elapsedSec, state): smoothly glides across the district, slams the elastic pin, blooms the frosted venue card, and loops seamlessly.
- Act I (0.00s–1.85s) Vector City Glide & Zoom Push-In: camera starts at wide overview (zoom 0.68×, subtle -8° angle, offset pan) and smoothly dollies and rotates (cubic-in-out ease) to lock onto the destination intersection (zoom 1.48×, 0° angle), while a crisp crimson dashed transit route traces progressively along two avenues into the plaza.
- Act II (1.60s–2.70s) Elastic Crimson Pin Slam & Radar Ripples: sculpted teardrop pin falls from -130px above the plaza, compressing on contact (squash scaleX 1.24 / scaleY 0.76) before rebounding elastically (0.94 / 1.09 → 1.00) with a darkening elliptical ground contact shadow; impact triggers three staggered concentric crimson radar rings expanding cleanly across the surrounding street blocks.
- Act III (2.40s–3.65s) Frosted Editorial Venue Card Bloom: rising smoothly upward from the pin crown along a sleek hairline connector stem with damped spring pop (scale 0.68 → 1.04 → 1.00, opacity 0 → 1), the frosted-glass venue card unveils the procedural architectural thumbnail, [DISTRICT_TAG], serif [BRAND], [PLACE_SUBTITLE], warm amber ★ [RATING] badge, and [COORDINATES], followed by a soft diagonal daylight sheen pass across the card glass.
- Act IV (3.65s–6.25s) Editorial Hold & Ambient Radar Breath: gentle continuous radar pulse emanates softly from the pin base every 1.4s while subtle architectural map parallax holds serene editorial legibility.
- Act V (6.25s–7.00s) Graceful Fold & Loop Reset: venue card folds cleanly back toward the pin and camera eases smoothly back to wide overview; prefers-reduced-motion opens paused on the signature zoomed-in callout frame (elapsedSec = 4.20s) showing crisp street geometry, crimson pin, active radar ripple, and fully bloomed frosted venue card.

## Imagery
100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets or map tiles: warm alabaster ground (or deep slate Midnight Atlas), geometric city building footprints with crisp architectural shadow offsets, botanical park polygons with minimalist tree clusters, turquoise curved canal with subtle water contour lines, arterial avenues and secondary lanes with invented street labels (Alder Terrace, Canal Walk, Marais Way, Linden Plaza), animated dashed route line, sculpted glossy crimson pin with expanding radar ripples, and a crisp layered procedural vector venue vignette (Sunlit Cafe Arch, Harbour Gallery, Botanical Pavilion, or Alpine Loft).

## Tone
Editorial sunlit cartography, frosted daylight calm, architectural minimal, tactile, and crisp.

---
— Prompt by VibeFather · https://vibefather.ai/t/mini-map-pin-drop-zoom-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
