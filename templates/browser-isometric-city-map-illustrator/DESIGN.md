---
name: "Browser Isometric City Map Illustrator"
rounded: "full"
colors:
  warm_cotton_paper: "#F5EFE4"
  drafting_sheet_cream: "#FFFBF3"
  prussian_studio_ink: "#1E2530"
  risograph_vermilion: "#E84B35"
  cobalt_canal_blue: "#2269B2"
  botanical_pine_sage: "#2F7D5B"
  marigold_ochre: "#ECA72C"
  slate_drafting_lead: "#5A6472"
typography:
  display_cartouche_serif: { family: "Fraunces", weights: [600, 700] }
  studio_ui_inspector_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  coordinates_scale_export_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact editorial drafting density on a 4px rhythm: 56px top studio header, 256px left architectural stamp drawer, expansive flex-1 isometric drafting canvas with 20px inset print mat margin, and 276px right print palette & inspector panel. Zero vertical scroll on desktop 1440x900; clean responsive bottom dock and slide-up sheets on 390x844 mobile."
radius: "Crisp printmaker corners: 10px for major floating cards and cartouche panels, 8px for tile stamp buttons and palette swatch cards, 999px for segmented tool pills and district switcher chips, paired with 1.5px #1E2530 ink outlines and 2px 2px 0 offset tactile shadows."
---

# Browser Isometric City Map Illustrator — Design System

## Overview
Build [BRAND], a tactile, designer-favorite zero-backend browser isometric neighborhood and campus map illustrator with an editorial risograph print studio aesthetic. The app opens immediately onto an interactive 12x12 axonometric SVG drafting stage preloaded with three charming illustrated districts (starting on [DEFAULT_DISTRICT_NAME]), sixteen vector architectural tiles with 4-way rotation, custom numbered map callout pins, five instant editorial print palettes, grid/shadow/pin toggles, undo/redo history, localStorage persistence, and true offline crisp SVG plus 2x and 4K PNG map export.

- Audience: Brand designers, editorial illustrators, real-estate and hospitality teams, campus wayfinding directors, zine makers, and indie developers who need stylized architectural neighborhood maps.
- Tone: Tactile, architectural, editorial, playful, and precision-crafted like an independent risograph cartography studio.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cotton Paper** `#F5EFE4` — Primary drafting table backdrop and default Risograph Warm map canvas paper ground
- **Drafting Sheet Cream** `#FFFBF3` — Elevated tool rail surfaces, inspector cards, floating cartouche, and modal panels
- **Prussian Studio Ink** `#1E2530` — Primary typography, crisp 1.5px architectural borders, isometric stroke outlines, and hard offset tactile shadows
- **Risograph Vermilion** `#E84B35` — Signature primary hero accent for terracotta gabled roofs, active tool state, primary export CTA, compass north arrow, and callout pin badges
- **Cobalt Canal Blue** `#2269B2` — Strong secondary hero accent for sunken water canals, glass skylights, metro transit portals, and architectural highlight strokes
- **Botanical Pine Sage** `#2F7D5B` — Tertiary accent for layered isometric pine trees, pocket parks, botanical courtyards, and saved-state indicators
- **Marigold Ochre** `#ECA72C` — Warm highlight accent for café striped awnings, civic dome spires, sunlit windows, and active tile selection halos
- **Slate Drafting Lead** `#5A6472` — Secondary UI labels, coordinate readouts, inactive icons, and subtle grid guidelines

## Typography
- **Display & Cartouche Serif** — Fraunces (OFL), weights 600/700. Self-host the font files.
- **Studio UI & Inspector Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Coordinates, Scale & Export Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact editorial drafting density on a 4px rhythm: 56px top studio header, 256px left architectural stamp drawer, expansive flex-1 isometric drafting canvas with 20px inset print mat margin, and 276px right print palette & inspector panel. Zero vertical scroll on desktop 1440x900; clean responsive bottom dock and slide-up sheets on 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn crisp vector SVG isometric architecture, procedural paper-grain SVG filter, miniature palette-reactive stamp thumbnails, compass rose, scale bar, and Lucide interface icons. Zero external images or bitmap dependencies, ensuring instant zero-latency rendering and untainted high-DPI Canvas/SVG exports.

## Shapes
- Border radius: Crisp printmaker corners: 10px for major floating cards and cartouche panels, 8px for tile stamp buttons and palette swatch cards, 999px for segmented tool pills and district switcher chips, paired with 1.5px #1E2530 ink outlines and 2px 2px 0 offset tactile shadows. (token: `full`)

## Components
- Top Editorial Studio Header (Fixed 56px full-width top bar on Drafting Sheet Cream (#FFFBF3) with 1.5px bottom ink border (#1E2530). Flex row with space-between alignment on desktop; collapses smoothly on 390px mobile to brand monogram + compact District dropdown + Export button, moving tools and palettes into the mobile bottom dock.)
- Left Architectural Stamp Palette Rail (256px fixed-width left panel on desktop with 1.5px right ink border, soft warm paper tint, scrollable card grid with 8px gap; on mobile (<768px) presented inside a clean bottom-sheet drawer triggered by the 'Tiles' bottom tab.)
- Center Interactive Isometric Drafting Canvas (Flex-1 full-height relative viewport stage with overflow-hidden, pointer pan/zoom support (wheel zoom + Space-drag or middle-drag + touch pinch/drag), centered SVG viewBox generously framing the entire 12x12 diamond island with comfortable margin above and below so nothing clips at 1440x900 or 390x844.)
- Right Print Palette & Map Inspector Panel (276px fixed-width right panel on desktop with 1.5px left ink border on Drafting Sheet Cream (#FFFBF3); on mobile (<768px) split neatly across bottom dock sheets ('Palettes', 'Pins & Edit', 'Options') with >=44px touch targets and zero horizontal overflow.)
- Offline SVG & 2x/4K PNG Export Modal (Centered modal overlay (`max-w-2xl`) with subtle darkened drafting backdrop, 2-column layout on desktop (preview left, format controls right), stacked single column on mobile, close button and Escape key support.)

## Do's and Don'ts
- Don't: Do not include any calendar years (no 2024, 2025, 2026, 2027), dates, or timestamps anywhere in the UI, map cartouche, filenames, or code.
- Don't: Do not use real-world city names, recognizable real landmarks, or commercial coffee/retail brand names — keep all districts, street names, and callout pins 100% fictional.
- Don't: Do not leave the canvas blank on initial load; always open directly onto the richly populated default preloaded district ([DEFAULT_DISTRICT_NAME]) with buildings, canals, bridges, parks, tram streets, and 5 callout pins.
- Don't: Do not call any backend APIs, external map tile servers, Mapbox/Leaflet CDNs, or external image URLs; everything must run 100% offline in the browser.
- Don't: Do not load fonts or scripts from Google Fonts, unpkg, jsDelivr, or any CDN; bundle all fonts locally via @fontsource packages.
- Don't: Do not produce source maps in dist/ (set build.sourcemap: false in vite.config.ts) and always use base: './' for relative asset paths.
- Don't: Do not taint the export Canvas with cross-origin assets or external stylesheets; serialize inline SVG attributes cleanly so both SVG download and 2x/4K PNG downloads succeed reliably offline.
- Don't: Do not wrap the workspace in a fake browser frame or generic marketing hero section; launch straight into the crisp full-viewport interactive isometric drafting studio.
- Don't: Do not cause horizontal overflow or unreadable clipped sidebars at 390x844 mobile or 1440x900 desktop; fold mobile panels cleanly into bottom dock sheets.
- Don't: Do not hide content with clip-path or opacity:0 waiting for scroll triggers; everything on the drafting studio must render crisp and visible immediately.
- Don't: Do not mention VibeFather or any competitor product anywhere inside the app copy (except the optional [CREDIT] slot).
- Don't: Do not scatter editable sample data across multiple components; keep all brand copy, district maps, tile definitions, and print palettes inside src/content.ts.

## Motion
- Tactile tile placement spring pop: newly stamped isometric structures settle downward by 10px with a crisp 220ms cubic-bezier(0.22, 1, 0.36, 1) ease-out bounce and brief marigold ground pulse.
- Live hover ghost tile preview: hovering any diamond grid cell floats a translucent axonometric outline of the currently selected building or canal at 65% opacity with live grid coordinates.
- Ambient vector micro-life: subtle sinusoidal shimmer strokes drifting gently along canal water tiles and a slow breathing glow on hovered callout pins, fully paused under prefers-reduced-motion.
- Instant palette crossfade: switching among the 5 editorial print palettes smoothly transitions canvas backdrop, roof fills, facade shades, canal water, and UI accent tokens in 240ms.
- Smooth pan/zoom damping and crisp press detents (translateY(1px) shadow compression) on studio buttons and stamp cards.

## Imagery
100% custom code-drawn crisp vector SVG isometric architecture, procedural paper-grain SVG filter, miniature palette-reactive stamp thumbnails, compass rose, scale bar, and Lucide interface icons. Zero external images or bitmap dependencies, ensuring instant zero-latency rendering and untainted high-DPI Canvas/SVG exports.

## Tone
Tactile, architectural, editorial, playful, and precision-crafted like an independent risograph cartography studio.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-isometric-city-map-illustrator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
