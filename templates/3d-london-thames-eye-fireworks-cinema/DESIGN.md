---
name: "3D London Thames Eye Fireworks Cinema"
rounded: "full"
colors:
  warm_obsidian: "#090A10"
  royal_thames_slate: "#111521"
  champagne_firework_gold: "#E6C27A"
  festive_vermilion: "#D94136"
  amber_candlelight: "#F3A953"
  warm_alabaster_ivory: "#F7F1E3"
  muted_stone_silver: "#A8A39A"
typography:
  ceremonial_display_sky_projection_headlines: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_editorial_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_chime_stroke_readout_lens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL riverfront viewport with 20px desktop / 12px mobile safe-area inset margins for floating glass controls, preserving at least 68% unobstructed central panorama framing the Gothic clocktower, arched stone bridge waterfall, giant illuminated observation wheel, aerial fireworks, and shimmering Thames reflections."
radius: "Refined architectural glass geometry: 14px for floating Director Console docks and Wish Studio sheets, 10px for choreography suite buttons and 4 camera mode tabs, 999px for countdown capsules and chime stroke pills, edged with 1px rgba(230, 194, 122, 0.24) gold hairlines."
---

# 3D London Thames Eye Fireworks Cinema — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D London riverside New Year midnight fireworks symphony uniting a giant illuminated cantilevered observation wheel with rim-mounted radial pyrotechnic launchers, an ornate Neo-Gothic clocktower with four backlit Roman-numeral faces and animated hands, an illuminated arched stone bridge streaming cascading golden waterfalls, and a custom GLSL shimmering Thames river mirroring every burst and lantern in real time. Features synchronized 12-stroke Westminster-style bronze chimes triggering radial ring-burst pyrotechnics directly off the wheel rim, 4 director camera angles (Southbank Waterfront, River Cruiser, Clocktower Aerial, Wheel Hero), live dynamic midnight countdown with 1-click Rehearse Midnight, floating sky-projection greeting with #wish= URL sharing, procedural Web Audio chimes and fireworks score, offline 60fps WebM recording, crisp 2x PNG poster export, and clean 390px mobile drawer controls.

- Audience: Event producers, luxury hospitality groups, creative studios, and individuals sending bespoke London riverside New Year greeting links or running a live midnight countdown celebration screen.
- Tone: Grand London riverside cinema, warm nocturnal luxury, symphonic midnight majesty — refined, atmospheric, and architectural, never cartoonish or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian** `#090A10` — Primary nocturnal London night sky, deep riverbank atmospheric mist, and distant skyline silhouette base.
- **Royal Thames Slate** `#111521` — Frosted Director HUD glass surfaces, arched stone bridge shadows, and dark river trough base.
- **Champagne Firework Gold** `#E6C27A` — Radial observation-wheel ring-bursts, cascading golden river waterfalls, gilded clocktower stonework, active HUD pills, and 1px hairline borders.
- **Festive Vermilion** `#D94136` — Crimson-vermilion wheel-spoke pyrotechnic volleys, Rehearse Midnight button accent, pulsing live REC badge, and royal wheel rim accent wash.
- **Amber Candlelight** `#F3A953` — Backlit Gothic Roman-numeral clock faces, belfry lantern beacon, glowing observation wheel capsules, and embankment Victorian globe lamps.
- **Warm Alabaster Ivory** `#F7F1E3` — High-contrast WCAG AA HUD text, starlight willow sparks, floating sky-projection wish typography, and crisp bridge reflection glints.
- **Muted Stone Silver** `#A8A39A` — Secondary focal-length telemetry, 12-stroke chime counter captions, and understated colophon copy.

## Typography
- **Ceremonial Display & Sky-Projection Headlines** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Director Console & Editorial Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown, Chime Stroke Readout & Lens Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL riverfront viewport with 20px desktop / 12px mobile safe-area inset margins for floating glass controls, preserving at least 68% unobstructed central panorama framing the Gothic clocktower, arched stone bridge waterfall, giant illuminated observation wheel, aerial fireworks, and shimmering Thames reflections.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL London riverfront landmarks (cantilevered observation wheel with diamond rim truss, 32 glowing glass capsules, cable spokes, and A-frame supports; Neo-Gothic sandstone clocktower with backlit Canvas2D Roman-numeral faces, animated gilded hands, spire lantern, and parapet wing; illuminated multi-arch stone river bridge; glowing sightseeing river cruisers; Victorian embankment globe lamps), custom GLSL shimmering Thames water reflection shader, wheel-rim radial pyrotechnics and golden waterfall GPU particle emitters, and floating drone-light sky-projection greeting.

## Shapes
- Border radius: Refined architectural glass geometry: 14px for floating Director Console docks and Wish Studio sheets, 10px for choreography suite buttons and 4 camera mode tabs, 999px for countdown capsules and chime stroke pills, edged with 1px rgba(230, 194, 122, 0.24) gold hairlines. (token: `full`)

## Components
- 3D Giant Illuminated Observation Wheel & Radial Rim-Burst Pyrotechnics (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) behind lightweight pointer-events-none HUD controls. Default Southbank Waterfront camera places the giant illuminated observation wheel proudly on the center-right horizon, balanced against the Gothic clocktower on the left and sweeping river reflections below across both 1440x900 desktop and 390x844 mobile.)
- Neo-Gothic Illuminated Clocktower, Multi-Arch Bridge & Golden River Waterfalls (Left-to-center architectural silhouette balancing the right-side observation wheel so the classic riverside London horizon reads unmistakably at a single glance.)
- Custom GLSL Shimmering Thames Water, River Cruisers & Floating Sky Projection (Lower 42% shimmering mirror river balanced against an expansive upper 58% pyrotechnic sky canopy with clean negative space around the floating sky-projection greeting.)
- Top Cinema Header, 12-Stroke Chime Status & Live Dynamic Countdown (Centered floating frosted glass bar at top (16px inset desktop, max-width 1380px; sleek compact 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Fireworks Choreography, 4 Director Cameras & Export Dock (Desktop / Mobile Drawer) (Desktop: centered horizontal glass dock (bottom 20px, max-width 1240px, 1px Champagne Gold hairline border). Mobile (<768px): compact bottom bar + smooth bottom drawer capped at 74dvh with zero horizontal scroll.)
- Sky Wish Studio, Layered Westminster Web Audio Score & Colophon (Non-blocking right-aligned floating glass card above the bottom console on desktop; discreet colophon fixed at bottom-left on desktop and inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, UI, sky projections, clocktower captions, wish presets, posters, or copy; always calculate the next midnight New Year dynamically via new Date().
- Don't: Never include any real commercial brands, corporate wheel sponsors, tourism board trademarks, airline logos, or trademarked venue sponsor names anywhere in the scene or HUD.
- Don't: Never use flat untextured primitive cylinders or harsh oversaturated cartoon fireworks; preserve the Warm Obsidian (#090A10), Royal Thames Slate (#111521), Champagne Firework Gold (#E6C27A), Festive Vermilion (#D94136), Amber Candlelight (#F3A953), and Warm Alabaster Ivory (#F7F1E3) luxury cinema palette with glowing reflections and controlled bloom.
- Don't: Never load external CDN scripts, Google Fonts links, external MP3/WAV audio files, stock photos, or any backend/API network calls.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, or leave any console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open on a dark empty viewport waiting for the first burst or block the opening frame with a modal — frame one must immediately glow with the illuminated observation wheel firing radial sparks, warm Gothic clocktower faces, cascading golden river waterfalls, active sky fireworks, and shimmering Thames reflections.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable text across UI or 3D components — centralize all HUD labels, fireworks suite descriptions, camera names, wish presets, and default variable values in src/content.ts.

## Motion
- Immediate luminous frame-one cinema opening: the giant cantilevered observation wheel rotates majestically with 32 amber-lit glass capsules while firing welcoming Champagne Gold radial spoke sparks, the four Gothic clocktower faces glow warmly beside the illuminated stone bridge pouring a continuous golden spark waterfall, shimmering GLSL Thames ripples reflect every hue, and aerial barge fireworks are already mid-bloom.
- Synchronized 12-Stroke Westminster Chimes & Radial Wheel Pyrotechnics: triggering 'Rehearse Midnight' sweeps the gilded clocktower hands to twelve and plays the Westminster quarter-chime motif followed by 12 timed bronze hour strokes; each stroke illuminates an additional 30-degree sector along the observation wheel rim and launches coordinated radial ring-burst pyrotechnics shooting straight outward from the wheel spokes, culminating on Stroke 12 in a full 360-degree Golden Wheel Halo, double-density Thames Bridge Waterfall, and triumphant sky-projection illumination.
- Interactive Choreography & Tap-to-Launch: switching across 4 fireworks suites (Royal Champagne, Crimson Crown, Thames Starlight, Grand 12-Stroke Finale), cycling tempo (Regal / Symphony / Crescendo), clicking 'Ring Clocktower' for an instant bronze stroke and wheel spoke ripple, or clicking/tapping anywhere in the night sky fires live ascending river-barge mortars bursting precisely at the pointer coordinate with dynamic Thames water reflections.
- Four Director Camera Modes (Southbank Waterfront, River Cruiser, Clocktower Aerial, Wheel Hero; keys 1–4) glide via 950ms damped cubic interpolation with gentle nautical sway on River Cruiser and sweeping aerial arc on Clocktower Aerial, plus pointer orbit drag; gracefully honors prefers-reduced-motion.

## Imagery
100% code-drawn Three.js WebGL London riverfront landmarks (cantilevered observation wheel with diamond rim truss, 32 glowing glass capsules, cable spokes, and A-frame supports; Neo-Gothic sandstone clocktower with backlit Canvas2D Roman-numeral faces, animated gilded hands, spire lantern, and parapet wing; illuminated multi-arch stone river bridge; glowing sightseeing river cruisers; Victorian embankment globe lamps), custom GLSL shimmering Thames water reflection shader, wheel-rim radial pyrotechnics and golden waterfall GPU particle emitters, and floating drone-light sky-projection greeting.

## Tone
Grand London riverside cinema, warm nocturnal luxury, symphonic midnight majesty — refined, atmospheric, and architectural, never cartoonish or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-london-thames-eye-fireworks-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
