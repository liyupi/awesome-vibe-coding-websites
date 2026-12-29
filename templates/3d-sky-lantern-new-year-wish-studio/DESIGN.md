---
name: "3D Sky-Lantern New Year Wish Studio"
rounded: "full"
colors:
  warm_obsidian_valley: "#090C14"
  ink_wash_mist_slate: "#151B29"
  mulberry_paper_ivory: "#F4E6CC"
  amber_candlelight: "#F6A442"
  champagne_gold: "#ECC878"
  festive_vermilion_seal: "#C93B36"
  parchment_silk_text: "#F7F0E4"
  moonlit_silver_mist: "#A8B3C5"
typography:
  display_serif_for_brand_masthead_poetic_overlay_titles_and_2x_keepsake_poster_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  expressive_handwritten_script_rendered_onto_the_glowing_translucent_mulberry_paper_lantern_facets: { family: "Caveat", weights: [500, 600, 700] }
  clean_ui_sans_for_studio_controls_wish_editor_fields_breeze_sliders_and_mobile_sheet_actions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_live_midnight_countdown_released_lantern_counter_and_export_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh 3D moonlit valley canvas with 16px outer HUD margin on desktop (12px on 390px mobile), 52px top bar height, 372px collapsible warm-obsidian & mulberry-paper studio drawer, and >= 44px touch targets on mobile."
radius: "14px soft organic rounding on frosted HUD panels and mulberry-paper sketch pad card, 9999px refined capsules on camera/action pills, and 8px on text inputs and paper swatch chips."
---

# 3D Sky-Lantern New Year Wish Studio — Design System

## Overview
Build a poetic, museum-grade Three.js 3D glowing sky-lantern New Year wish-release studio ('[BRAND]') set above '[VALLEY_NAME]', where visitors craft a luminous mulberry-paper lantern addressed to '[RECIPIENT_NAME]' from '[SENDER_NAME]' bearing the glowing wish '[WISH_TEXT]' and release it into a moonlit mountain-river valley filled with hundreds of floating lanterns. Styled in Warm Obsidian night indigo, tactile Mulberry Paper Ivory, flickering Amber Candlelight, Champagne Gold trim, and Festive Vermilion seal ink (zero cheap cartoon visuals), architect a rich multi-module TypeScript project with 18+ focused source files and centralized copy in `src/content.ts`: (1) **Moonlit Ink-Wash Mountain-River Valley & Timber Pier** — layered procedural 3D mountain ridges receding into luminous silver-indigo mist, a glowing crescent moon above a multi-scale twinkling starfield, a broad mirror-calm valley river rendered with a custom animated GLSL water reflection shader catching golden lantern glints and moonlit ripples, and a lakeside stone-and-timber pier accented by a sculpted neo-Chinese pavilion eave silhouette, stone pier lanterns, and gently drifting golden fireflies; (2) **Tactile Hero 3D Translucent Mulberry-Paper Sky Lantern & Live Brush Sketching** — sculpted organic 4-panel tapered Kongming sky lantern with dark rattan rim, fine wire cross-braces, glowing ember fuel block, and custom GLSL flickering teardrop candle flame lighting the paper from within via a subsurface translucent fiber shader; a real-time offscreen Canvas2D texture projects the visitor's typed wish, recipient/sender calligraphy, decorative vermilion chop seal (`Fortune`, `Peace`, `Joy`, `Harmony`), AND optional freehand brush sketch drawn on an interactive mulberry-paper pad directly through the glowing lantern panels across 4 paper finishes (`Warm Mulberry`, `Vermilion Silk`, `Moonlit Celadon`, `Imperial Gold`); (3) **Ignite & Release Buoyancy Physics, 300+ Drifting Lantern Sea & Interactive Breeze** — the hero lantern hovers warmly at eye level over the pier on load against 300+ instanced softly swaying lanterns already drifting up the canyon; clicking `Ignite & Release` ignites an amber flame surge and releases the lantern smoothly along realistic thermal lift and curl-noise breeze currents while keeping every released user lantern visible in the valley sky; visitors can sculpt breeze strength/direction, craft additional lanterns, and switch 4 poetic cameras (`Pier Hero`, `Follow Lantern`, `Valley Overlook`, `River Mirror`); (4) **Timeless Dynamic Midnight Countdown & One-Click Rehearse Midnight Mass Release** — computes remaining `DD : HH : MM : SS` dynamically via `new Date()` to the upcoming local midnight New Year without ever displaying any calendar year or specific date; pressing `Rehearse Midnight` runs a serene 10-second chime countdown before releasing a breathtaking synchronized golden wave of 60+ lanterns ascending together across the glowing river; (5) **Procedural Web Audio Soundscape, `#wish=` Share Link & Offline 60fps WebM + 2x PNG Keepsake Poster Export** — zero external audio files (synthesizes pentatonic bamboo/glass wind-chimes, gentle warm candle flame crackle, soft valley night breeze, ignition whoosh, and temple midnight bell with instant top-bar mute toggle), compact `#wish=` URL hash that recreates the sender's lit lantern (including wish, paper finish, seal, and simplified brush strokes) with a warm-paper dedication ribbon, crisp 2x high-DPI gallery keepsake PNG poster export, and real offline 60fps `MediaRecorder` `.webm` video capture.

- Audience: Gift senders, poetic storytellers, boutique hospitality and cultural brands, creative studios, and anyone sharing a heartfelt interactive New Year wish.
- Tone: Poetic oriental nocturnal calm: warm handmade mulberry paper, soft flickering candle glow, misty ink-wash serenity, and unhurried ceremonial craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Valley** `#090C14` — Primary moonlit nocturnal sky canvas, valley horizon shadows, and deep viewport ground.
- **Ink-Wash Mist Slate** `#151B29` — Translucent frosted HUD capsules, studio drawer surface, and distant mountain ridge tone.
- **Mulberry Paper Ivory** `#F4E6CC` — Tactile warm-paper sketch canvas surface, luminous lantern parchment highlight, and primary readable display ink.
- **Amber Candlelight** `#F6A442` — Flickering internal lantern flame core, subsurface paper glow, fireflies, and water reflection glints.
- **Champagne Gold** `#ECC878` — Refined hairline accents, active camera/paper pill borders, moonlit edge rim, and calligraphic sparkle.
- **Festive Vermilion Seal** `#C93B36` — Traditional cinnabar chop stamp accent, silk-red lantern finish, and Ignite & Release focal button warmth.
- **Parchment Silk Text** `#F7F0E4` — High-contrast readable HUD body typography, countdown numerals, and form labels.
- **Moonlit Silver Mist** `#A8B3C5` — Secondary telemetry captions, breeze indicators, and subtle inactive labels at WCAG AA contrast.

## Typography
- **Display serif for brand masthead, poetic overlay titles, and 2x keepsake poster headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Expressive handwritten script rendered onto the glowing translucent mulberry-paper lantern facets** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Clean UI sans for studio controls, wish editor fields, breeze sliders, and mobile sheet actions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular monospace for dynamic live midnight countdown, released lantern counter, and export timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh 3D moonlit valley canvas with 16px outer HUD margin on desktop (12px on 390px mobile), 52px top bar height, 372px collapsible warm-obsidian & mulberry-paper studio drawer, and >= 44px touch targets on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js mountain valley terrain, custom GLSL water reflection & translucent mulberry-paper subsurface shaders, interactive Canvas2D brush sketch textures, instanced 300+ lantern swarm, and crisp Lucide/SVG seal glyphs — zero external media URLs.

## Shapes
- Border radius: 14px soft organic rounding on frosted HUD panels and mulberry-paper sketch pad card, 9999px refined capsules on camera/action pills, and 8px on text inputs and paper swatch chips. (token: `full`)

## Components
- Moonlit Valley Header & Dynamic Countdown Bar (Fixed 52px translucent Ink-Wash Slate glass bar (`rgba(21, 27, 41, 0.72)` with `backdrop-filter: blur(14px)` and 1px subtle champagne hairline) inset 12px–16px from the top edge without eclipsing the moon or rising lantern stream.)
- Full-Bleed 3D Moonlit Mountain-River Lantern Stage (Unobstructed full-viewport 3D canvas with a delicate bottom-left valley telemetry badge showing the live released lantern count (`318 LANTERNS ALOFT`) and active breeze direction arrow.)
- Lantern Release Ritual & Rehearse Midnight Dock (Centered floating translucent glass capsule 16px from desktop bottom edge; collapses cleanly on 390px mobile into a full-width, thumb-friendly bottom ritual bar with >= 44px button targets and zero horizontal overflow.)
- Mulberry-Paper Wish Composer, Brush Sketch Pad & Export Drawer (372px floating frosted slate panel on desktop right edge (`top: 76px; bottom: 84px`) with tactile mulberry-paper preview card accent (`#F4E6CC` pad surface with dark ink `#1C1917`); becomes a 76dvh scrollable bottom sheet drawer below 768px.)
- Shared Lantern Dedication Ribbon (Compact max-w-md frosted dark-slate card with subtle `#F4E6CC` warm-paper hairline border and vermilion seal accent positioned cleanly without hiding the hovering hero lantern.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year or specific calendar month/day date stamps anywhere in the UI, lantern paper panels, mountain valley, share ribbons, or exported PNG/WebM files; calculate the live countdown dynamically via new Date() to the next local midnight New Year.
- Don't: Never use real commercial brands, movie castles, trademarked characters, or external third-party artwork anywhere in the scene or copy.
- Don't: Never load fonts, scripts, icons, textures, or audio files from external CDNs; bundle every dependency locally in dist/ and synthesize wind-chimes, flame crackle, night breeze, and midnight bells purely with the Web Audio API.
- Don't: Never play Web Audio prior to a user interaction gesture; always display an instant mute/unmute button in the top header bar.
- Don't: Never use <a href='./'> or <a href='.'> for brand reset or navigation buttons; use <button type='button'> or href='#top' so static object-storage hosting never hits bare-directory 404 errors.
- Don't: Never open the Wish Studio Drawer by default on page load; keep the initial desktop (1440x900) and mobile (390x844) framing serene, full-bleed, and unobstructed with zero horizontal overflow.
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer, cap renderer pixelRatio to Math.min(window.devicePixelRatio, 1.5), and keep shaders lightweight so live interaction and headless screenshot capture stay crisp and fast.
- Don't: Never ship source maps, backend APIs, external analytics, or flat cartoonish lanterns; preserve Warm Obsidian, Mulberry Paper Ivory, Amber Candlelight, and Festive Vermilion poetic craft throughout.
- Don't: Never mention VibeFather in the UI copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Realistic organic thermal buoyancy ascent and curl-noise wind sway physics carrying newly ignited lanterns seamlessly into the 300+ drifting valley river constellation.
- Custom GLSL candle flame flicker (multi-harmonic organic turbulence at 60fps) dynamically modulating internal lantern subsurface warmth and water reflection brightness.
- Smooth damped 1.5s camera easing between Pier Hero, Follow Lantern (dynamic tracking of the visitor's ascending lantern), Valley Overlook, and River Mirror.
- Serene 10-second Rehearse Midnight countdown blossoming into a synchronized mass release of 60+ golden lanterns ascending along curved moonlight wind streams.
- Honor prefers-reduced-motion by settling camera drift, slowing wind turbulence, and replacing drawer slides with gentle opacity transitions.

## Imagery
100% procedural Three.js mountain valley terrain, custom GLSL water reflection & translucent mulberry-paper subsurface shaders, interactive Canvas2D brush sketch textures, instanced 300+ lantern swarm, and crisp Lucide/SVG seal glyphs — zero external media URLs.

## Tone
Poetic oriental nocturnal calm: warm handmade mulberry paper, soft flickering candle glow, misty ink-wash serenity, and unhurried ceremonial craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-sky-lantern-new-year-wish-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
