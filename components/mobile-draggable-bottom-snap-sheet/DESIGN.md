---
name: "Mobile Draggable Bottom Snap Sheet"
rounded: "full"
colors:
  studio_porcelain_canvas: "#F5F7FA"
  daylight_map_alabaster: "#EDF2F7"
  park_canopy_sage: "#DCEEE3"
  river_mist_blue: "#D6E8F8"
  frosted_sheet_glass: "#FFFFFF"
  hairline_rim_slate: "#DCE3ED"
  deep_obsidian_ink: "#0F172A"
  graphite_secondary: "#64748B"
  wayfind_cobalt: "#2563EB"
  courtyard_emerald: "#0E9F6E"
typography:
  venue_title_section_headings_and_detent_pill_controls: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  neighborhood_descriptions_quick_action_labels_and_stage_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  elevation_percentage_telemetry_distance_metrics_quiet_hour_values_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered viewport card constrained to w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden with clean 1px glass perimeter; inside the sheet, 20px horizontal padding, generous 48px pointer-drag handle zone, and >=44px tap targets on detent jump pills, quick action buttons, map pins, and copy address chip."
radius: "Viewport container card 28px (rounded-[28px]), bottom sheet top corners 26px (rounded-t-[26px]), drag grabber pill full pill (9999px), detent switcher track & active capsule full pill (9999px), venue action tiles 14px (rounded-[14px]), and corner Controls/Code pill full pill (9999px)."
---

# Mobile Draggable Bottom Snap Sheet — Design System

## Overview
A standalone, zero-chrome Mobile 3-Detent Spring Bottom Sheet UI component (Peek / Half / Full) for [BRAND] spotlighting [SPOT_NAME] ([DISTRICT]) centered inside a crisp frosted mobile viewport card on a clean bright studio canvas (#F5F7FA). Delivers true pointer-capture drag-handle tracking with velocity fling snapping, rubber-band overdrag resistance, continuous dynamic frosted backdrop dim & depth scaling, smooth detent indicator pills & one-tap jump controls, and ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile interaction designers, frontend engineers, and design-system teams crafting native-caliber gesture-driven frosted glass bottom sheets.
- Tone: Frosted daylight clarity, tactile gesture physics, crisp architectural minimalism, calm cartographic depth, and silky continuous interpolation.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain Canvas** `#F5F7FA` — Pure bright zero-chrome studio stage background framing the centered mobile viewport card cleanly
- **Daylight Map Alabaster** `#EDF2F7` — Soft architectural vector map base ground inside the viewport card
- **Park Canopy Sage** `#DCEEE3` — Sunlit geometric park blocks and courtyard green patches on the vector neighborhood map
- **River Mist Blue** `#D6E8F8` — Soft curved canal ribbon and water feature contour on the vector map
- **Frosted Sheet Glass** `#FFFFFF` — Translucent bottom sheet surface (rgba(255,255,255,0.88) with backdrop-blur-2xl) and specular top rim highlight
- **Hairline Rim Slate** `#DCE3ED` — 1px frosted viewport card border, sheet top specular divider, and tactile chip borders
- **Deep Obsidian Ink** `#0F172A` — Venue title, primary headings, active detent pill label, and WCAG AAA body contrast
- **Graphite Secondary** `#64748B` — District distance, walking time, quiet-hour labels, and resting drag handle tint
- **Wayfind Cobalt** `#2563EB` — Active map pin pulse, primary Directions CTA, route arc indicator, and focused detent accents
- **Courtyard Emerald** `#0E9F6E` — Open-now live indicator dot, low-crowd occupancy bars, and copied-address toast confirmation

## Typography
- **Venue title, section headings, and detent pill controls** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Neighborhood descriptions, quick action labels, and stage controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Elevation percentage telemetry, distance metrics, quiet-hour values, and TSX/CSS code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered viewport card constrained to w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden with clean 1px glass perimeter; inside the sheet, 20px horizontal padding, generous 48px pointer-drag handle zone, and >=44px tap targets on detent jump pills, quick action buttons, map pins, and copy address chip.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted daylight vector UI: custom sunlit SVG neighborhood contour map with park blocks, soft canal ribbon, dotted walking route path, pulsing user location beacon, and 3 clickable place pins, plus clean SVG acoustic/occupancy bar meters and Lucide React icons. Zero raster photos, zero external map tiles, and zero external URLs.

## Shapes
- Border radius: Viewport container card 28px (rounded-[28px]), bottom sheet top corners 26px (rounded-t-[26px]), drag grabber pill full pill (9999px), detent switcher track & active capsule full pill (9999px), venue action tiles 14px (rounded-[14px]), and corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Bright Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone frosted mobile viewport card (w-full max-w-[392px] h-[640px] max-h-[82dvh], strict 0px horizontal overflow at 390x844 and 1440x900).)
- Vector Neighborhood Backdrop & Dynamic Frosted Dim (Absolute full-bleed backdrop layer inside the viewport card with a crisp floating top-left compass pill and floating top-right live elevation mono pill (e.g. '54% · Half') when visible above the sheet.)
- Tactile Drag Handle & 3-Detent Jump Pill Header (Centered drag grabber bar over a balanced header strip containing the 3 equal detent jump buttons (>=44px accessible touch height) and crisp hairline bottom rule.)
- Progressive 3-Detent Sheet Content (Peek / Half / Full) (Clean 20px-padded vertical column inside the frosted sheet with dynamic inner scroll activation only when snapped to Full and zero clipped text at any detent.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted glass drawers (`w-[324px]` for Controls, `w-[460px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page header, hero title, navbar, marketing copy, description paragraph, or page footer outside the centered standalone mobile viewport card on the #F5F7FA canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, home indicator bar, or mobile OS status bar around the viewport card.
- Don't: Do NOT use test-harness wording inside the sheet or viewport card (e.g., 'Bottom Sheet Demo', 'Detent Test'); keep all venue copy realistic and product-authentic.
- Don't: Do NOT use any real map provider, coffee chain, transit system, or commercial brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI — use only relative labels such as 'Now', '+1h', '6 min walk'.
- Don't: Do NOT make external network requests, load map tiles or CDN fonts, or emit source maps in dist/; ensure true pointer drag + velocity fling works smoothly with mouse and touch and maintains strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Pointer drag on the top handle zone tracks live Y offset at 60fps via MotionValue (useMotionValue + useTransform) with logarithmic rubber-band damping (0.28 factor) when dragged past Full or below Peek
- Pointer release projects landing height using velocityY * 0.18s lookahead so a crisp upward or downward flick effortlessly skips a detent and settles with a physical spring (default Snappy: stiffness 440, damping 36, mass 0.9; Silky: stiffness 280, damping 30; Elastic: stiffness 360, damping 24)
- Frosted backdrop scrim opacity (0 -> 0.42), backdrop blur (0px -> 6px), and underlying map layer scale (1.00 -> 0.955) interpolate continuously in lockstep with the live sheet Y motion value — zero discrete jump
- Detent indicator pills ('Peek', 'Half', 'Full') animate their active frosted capsule using Motion shared layoutId spring glide (stiffness 500, damping 36) synchronized with the drag destination
- Progressive sheet content blocks smoothly crossfade and translate by 8px as elevation crosses the Half and Full thresholds, honoring prefers-reduced-motion: reduce with clean instant snaps

## Imagery
100% pure code-drawn frosted daylight vector UI: custom sunlit SVG neighborhood contour map with park blocks, soft canal ribbon, dotted walking route path, pulsing user location beacon, and 3 clickable place pins, plus clean SVG acoustic/occupancy bar meters and Lucide React icons. Zero raster photos, zero external map tiles, and zero external URLs.

## Tone
Frosted daylight clarity, tactile gesture physics, crisp architectural minimalism, calm cartographic depth, and silky continuous interpolation.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-draggable-bottom-snap-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
