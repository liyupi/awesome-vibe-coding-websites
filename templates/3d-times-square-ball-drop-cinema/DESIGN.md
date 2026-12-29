---
name: "3D Times Square Ball Drop Cinema"
rounded: "full"
colors:
  obsidian_night: "#090A10"
  midnight_slate: "#121520"
  champagne_gold: "#E6C27A"
  festive_vermilion: "#D94136"
  amber_candlelight: "#F3A953"
  warm_ivory: "#F7F1E3"
  muted_champagne: "#A99F8D"
typography:
  display_ceremonial_headlines: { family: "Cinzel", weights: [500, 600, 700] }
  ui_controls_editorial_wishes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_camera_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL cinema viewport with 20px desktop / 12px mobile safe-area inset margins for floating glass HUD elements, keeping the central 65% of the viewport completely unobstructed so the glowing crystal ball, spire, and skyscraper canyon command the composition."
radius: "Refined architectural glass geometry: 14px for floating Director HUD docks and Wish Studio drawers, 10px for camera preset buttons and input fields, 999px for status pills and live rehearsal indicators, framed by 1px hairline borders in rgba(230, 194, 122, 0.24)."
---

# 3D Times Square Ball Drop Cinema — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D metropolitan midtown skyscraper canyon staging an interactive crystal ball drop New Year countdown. The scene centers on a faceted glowing geodesic crystal ball descending an illuminated broadcast spire surrounded by towering dynamic LED billboards that display customizable personal confessions or company greetings, 3D aerodynamic confetti snowfall, volumetric searchlights, rooftop fireworks, four smooth director camera perspectives, URL hash wish sharing, procedural Web Audio synthesis, and offline 60fps WebM plus 2x PNG commemorative poster export.

- Audience: Creative studios, brand marketers, event producers, and individuals sending bespoke interactive New Year greeting links or displaying a full-screen midnight countdown centerpiece.
- Tone: Opulent metropolitan cinema, warm midnight ceremony, tactile luxury hospitality — never cartoonish, cluttered, or cheap.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Night** `#090A10` — Primary nocturnal sky canvas, atmospheric exponential fog base, and cinema letterbox frame.
- **Midnight Slate** `#121520` — Translucent frosted Director HUD glass panels, mobile bottom sheet surfaces, and glass-curtain skyscraper facades.
- **Champagne Gold** `#E6C27A` — Crystal ball specular glow, spire crown lighting, primary countdown numerals, luxury hairline borders, and active camera indicators.
- **Festive Vermilion** `#D94136` — Celebratory Rehearse Midnight CTA accent, marquee ticker ribbons, lacquer confetti foil, and midnight climax accents.
- **Amber Candlelight** `#F3A953` — Volumetric streetlamp pools, warm lit skyscraper window matrices, sweeping rooftop spotlights, and ember bloom.
- **Warm Ivory** `#F7F1E3` — High-contrast WCAG AA primary HUD text, crystal core incandescence, and hero billboard display lettering.
- **Muted Champagne** `#A99F8D` — Secondary telemetry captions, focal-length readouts, keyboard shortcut hints, and quiet colophon metadata.

## Typography
- **Display & Ceremonial Headlines** — Cinzel (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Editorial Wishes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown & Camera Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL cinema viewport with 20px desktop / 12px mobile safe-area inset margins for floating glass HUD elements, keeping the central 65% of the viewport completely unobstructed so the glowing crystal ball, spire, and skyscraper canyon command the composition.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL architectural geometry, custom procedural Canvas2D high-DPI skyscraper window matrices and live animated LED billboard textures (with realistic fine LED pixel-dot grids and gold hairline frames), additive volumetric light cones, instanced 3D fluttering foil confetti, and layered particle fireworks over a dark rain-sheen asphalt plaza floor.

## Shapes
- Border radius: Refined architectural glass geometry: 14px for floating Director HUD docks and Wish Studio drawers, 10px for camera preset buttons and input fields, 999px for status pills and live rehearsal indicators, framed by 1px hairline borders in rgba(230, 194, 122, 0.24). (token: `full`)

## Components
- 3D Midtown Skyscraper Canyon & Geodesic Crystal Ball Stage (Fixed full-bleed 100vw x 100dvh canvas (z-index 0) behind floating pointer-events-none HUD overlays (with pointer-events-auto only on interactive controls). Default initial camera opens in Plaza Low-Angle so the towering billboard canyon, illuminated spire, glowing geodesic ball, searchlights, and drifting golden confetti fill the viewport dramatically at both 1440x900 desktop and 390x844 mobile.)
- Dynamic Multi-Tier Skyscraper LED Billboard Wall (Integrated architecturally into the left, center, and right skyscraper facades of the 3D canyon at varied elevations so every camera angle — especially Plaza Low-Angle and Billboard Hero — presents crisp, legible glowing signage with realistic bloom spill onto surrounding glass towers.)
- Top Cinema Header & Live Dynamic Countdown Bar (Single-row floating glass bar at top (max-width 1360px centered, 16px top inset on desktop; compact stacked-safe 12px inset bar on 390px mobile keeping the countdown and Rehearse button immediately reachable with zero overflow).)
- Bottom Director Camera & Export Dock (Desktop) / Mobile Drawer (Desktop: centered horizontal glass dock (bottom 20px, max-width 1060px) with crisp 1px Champagne Gold hairline borders. Mobile (<768px): compact bottom floating pill bar + swipe-friendly bottom drawer max-height 72dvh with generous padding and zero horizontal scrollbar.)
- Wish Studio Overlay & Shareable #wish= Link Composer (Non-blocking floating glass panel anchored to bottom-right above the dock on desktop so users watch their message illuminate the 3D skyscrapers in real time while typing.)
- Procedural Web Audio Soundscape & Footer Colophon (Audio controls integrated cleanly in the top HUD bar; micro-colophon anchored cleanly at bottom-left on desktop and inside the mobile drawer footer with zero visual clutter.)

## Do's and Don'ts
- Don't: Never write or render any hardcoded calendar years (no four-digit years whatsoever) or specific calendar month/day strings anywhere in titles, UI, billboards, presets, posters, code comments, or copy; always compute the next New Year midnight dynamically from new Date().
- Don't: Never include any real commercial brands, corporate logos, broadcast networks, real-world hotel/ad trademarks, or recognizable commercial signage on any skyscraper billboard.
- Don't: Never use cheap oversaturated cartoon red/yellow palettes or flat unlit box primitives; maintain the Obsidian (#090A10), Champagne Gold (#E6C27A), Festive Vermilion (#D94136), and Amber Candlelight (#F3A953) luxury cinema look.
- Don't: Never use external CDN URLs, Google Fonts links, third-party audio MP3/WAV files, or any backend/API network calls.
- Don't: Never ship source maps, copy src/ into dist/, exceed 20 MB in dist/, or leave console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never block the initial render with a dark loading overlay, modal gate, or click-to-enter splash screen — frame one must immediately display the lit 3D skyscraper canyon, glowing geodesic crystal ball, active LED billboards, and gentle ambient confetti.
- Don't: Never auto-start Web Audio before a user gesture or throw an unhandled AudioContext error in headless browsers.
- Don't: Never duplicate copy across components — keep all editable labels, presets, camera captions, and default variable values centralized in src/content.ts.

## Motion
- Continuous 60fps Three.js render loop with smooth geodesic crystal ball rotation (0.28 rad/s ambient, accelerating to 1.4 rad/s during the final 10-second rehearsal), shimmering crystal facet pulse waves, slow sweeping volumetric sky searchlights, and gently drifting ambient gold/vermilion confetti from frame one.
- One-click Rehearse Midnight (10s) choreography: smoothly lowers the glowing geodesic crystal ball down the full spire track over 10.0 seconds with synchronized LED chase rings and pulsing tension glow; at 00:00 triggers a dramatic Champagne Gold + Warm Ivory radial flash, switches the central spire marquee and skyscrapers to celebratory burst animation, unleashes a dense 2,400-ribbon 3D confetti blizzard, and launches staggered high-altitude rooftop fireworks bursts for 14 seconds before settling gracefully.
- Four director camera presets transition smoothly using damped cubic easing (900ms interpolation) with gentle cinema handheld breathing and subtle pointer parallax; dragging across the canvas allows smooth horizontal/vertical look-around without breaking preset return.
- HUD panels and mobile drawer animate with crisp 240ms cubic-bezier(0.22, 1, 0.36, 1) glass fades; honors prefers-reduced-motion by reducing camera drift, searchlight speed, and bloom flash intensity while preserving full 3D rendering and interactive countdown.

## Imagery
100% code-drawn Three.js WebGL architectural geometry, custom procedural Canvas2D high-DPI skyscraper window matrices and live animated LED billboard textures (with realistic fine LED pixel-dot grids and gold hairline frames), additive volumetric light cones, instanced 3D fluttering foil confetti, and layered particle fireworks over a dark rain-sheen asphalt plaza floor.

## Tone
Opulent metropolitan cinema, warm midnight ceremony, tactile luxury hospitality — never cartoonish, cluttered, or cheap.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-times-square-ball-drop-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
