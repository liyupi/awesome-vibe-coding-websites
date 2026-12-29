---
name: "3D Taipei Skyline Tower Fireworks Show"
rounded: "full"
colors:
  ink_obsidian_sky: "#07090F"
  celadon_night_glass: "#0E1A22"
  champagne_pyrotechnic_gold: "#E8C374"
  festive_lacquer_vermilion: "#D93D32"
  warm_cornice_amber: "#F2A84B"
  jade_lantern_accent: "#3E9A84"
  warm_silk_ivory: "#F7F1E5"
  muted_mist_pewter: "#A4A096"
typography:
  monumental_display_ceremonial_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_wish_studio_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_clock_tier_telemetry_focal_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL skyline viewport with 20px desktop / 12px mobile safe-area inset margins for floating frosted lacquer HUD docks, leaving the central 70% vertical tower axis, lateral 360-degree wing-burst firework envelope, and foreground glowing avenue traffic light-trails unobstructed."
radius: "Neo-Chinese architectural glass geometry: 14px for floating Director Console docks and Spire Wish Studio sheets, 10px for show suites and camera controls, 999px for countdown capsules and status badges, framed by crisp 1px rgba(232, 195, 116, 0.26) borders."
---

# 3D Taipei Skyline Tower Fireworks Show — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D nocturnal East-Asian architectural fireworks extravaganza anchored by an original eight-tier upward-flaring pagoda-inspired supertall glass tower. Synchronized 360-degree four-facade wing-burst pyrotechnics fire cascading champagne-gold, festive vermilion, and jade-amber plumes from all eight structural levels above glowing urban avenue traffic light-trails and a mountain-ringed night skyline. Includes an interactive illuminated LED spire crown greeting marquee, four dramatic director camera angles, a live dynamic midnight countdown computed from the local clock with one-click 10-second Rehearse Midnight finale, #wish= share URLs, procedural Web Audio rhythmic ceremonial percussion plus pyrotechnic bursts, offline 60fps WebM video recording, crisp 2x PNG keepsake poster export, and a clean 390px mobile drawer.

- Audience: Cultural destinations, architectural landmark teams, event producers, creative studios, and individuals sending personalized interactive 3D skyline fireworks greeting links or running a widescreen midnight countdown showcase.
- Tone: Monumental neo-Chinese architectural cinema, disciplined obsidian-and-celadon night luxury illuminated by warm champagne gold and festive lacquer vermilion — dramatic, intricate, and stately, never cartoonish or garish neon clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Ink Obsidian Sky** `#07090F` — Primary nocturnal mountain-basin sky backdrop, atmospheric horizon haze, and deep wet boulevard shadow.
- **Celadon Night Glass** `#0E1A22` — Eight-tier pagoda curtain-wall reflective glass, distant basin mountain silhouettes, and translucent Director HUD surfaces.
- **Champagne Pyrotechnic Gold** `#E8C374` — Primary 360-degree wing-burst firework plumes, antique-bronze pagoda corner ribs, active suite highlights, and 1px architectural HUD hairline borders.
- **Festive Lacquer Vermilion** `#D93D32` — Synchronized tier-wing vermilion bursts, boulevard ruby vehicle taillights, Rehearse Midnight trigger button, and pulsing recording indicator.
- **Warm Cornice Amber** `#F2A84B` — Under-eave pagoda cornice uplights, oncoming avenue headlight trails, surrounding skyline window glow, and molten spark cores.
- **Jade Lantern Accent** `#3E9A84` — Subtle architectural glass rim highlight, Jade Lantern Bloom firework rings, and neo-Chinese auspicious medallion trim.
- **Warm Silk Ivory** `#F7F1E5` — High-luminance crown LED marquee typography, WCAG AA primary HUD text, and peak firework flash highlights.
- **Muted Mist Pewter** `#A4A096` — Secondary lens focal-length telemetry, subtle cadence metadata, and restrained colophon copy.

## Typography
- **Monumental Display & Ceremonial Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Director Console, Wish Studio & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown Clock, Tier Telemetry & Focal Readouts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL skyline viewport with 20px desktop / 12px mobile safe-area inset margins for floating frosted lacquer HUD docks, leaving the central 70% vertical tower axis, lateral 360-degree wing-burst firework envelope, and foreground glowing avenue traffic light-trails unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL architecture and procedural visuals: original eight-tier upward-flaring pagoda-inspired supertall glass tower with celadon-obsidian GLSL curtain-wall reflections, antique-bronze corner ribs, sculpted geometric lattice medallions, glowing under-eave amber cornices, and 360-degree Canvas2D micro-LED crown wish marquee; 32 four-facade synchronized tier firework wing-burst banks + volumetric lit smoke halos; custom GLSL wet-asphalt urban grid with hundreds of GPU-animated golden and crimson traffic light-trails; 28+ articulated surrounding metropolis towers with procedural windows; distant moonlit mountain basin ridges; and 2x HTML Canvas keepsake poster renderer.

## Shapes
- Border radius: Neo-Chinese architectural glass geometry: 14px for floating Director Console docks and Spire Wish Studio sheets, 10px for show suites and camera controls, 999px for countdown capsules and status badges, framed by crisp 1px rgba(232, 195, 116, 0.26) borders. (token: `full`)

## Components
- 3D Eight-Tier Pagoda-Inspired Supertall Tower & Illuminated Crown Wish Marquee (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) beneath lightweight pointer-events-none glass HUD layers. Default Boulevard Hero camera positions the full eight-tier spire vertically centered with generous left and right sky expanse so horizontal four-facade wing-burst plumes spread cleanly without clipping at both 1440x900 desktop and 390x844 mobile.)
- 360-Degree Four-Facade Wing-Burst Pyrotechnics & Interactive Sky Launch (Full 360-degree lateral and vertical aerial theatre surrounding all eight tiers of the spire so wide feathered firework wings frame the architecture dramatically from every camera angle.)
- Glowing Urban Boulevard Traffic Light-Trails & Mountain-Ringed Night Metropolis (Lower 34% foreground urban boulevard grid and surrounding mid-ground skyline grounding the monumental supertall tower in rich architectural scale.)
- Top Cinema Header & Live Dynamic Midnight Countdown Capsule (Centered floating frosted glass bar at top (max-width 1360px, 16px inset desktop; streamlined compact 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Show Choreography, 4-Camera Director & Export Dock (Desktop / Mobile Drawer) (Desktop: centered horizontal glass dock (bottom 20px, max-width 1280px, 1px Champagne Gold hairline border). Mobile (<768px): compact floating bottom bar + smooth bottom drawer capped at 74dvh with zero horizontal overflow.)
- Spire Wish Studio, Procedural Ceremonial Percussion Web Audio & Colophon (Non-blocking floating right-aligned glass card above the desktop dock; restrained colophon pinned at bottom-left on desktop and inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, UI, spire LED marquee, wish presets, posters, code comments, or copy; always calculate the next New Year midnight dynamically from new Date().
- Don't: Never include any real commercial brands, real skyscraper numbers or trademark names, real mall names, corporate sponsor logos, or real developer names anywhere in the scene, UI copy, or code; refer to the original landmark solely as [BRAND] or Celestial Pagoda Spire.
- Don't: Never fall back to flat untextured primitive boxes or garish neon cyan/magenta cyber-slop; uphold the Ink Obsidian Sky (#07090F), Celadon Night Glass (#0E1A22), Champagne Pyrotechnic Gold (#E8C374), Festive Lacquer Vermilion (#D93D32), Warm Cornice Amber (#F2A84B), Jade Lantern Accent (#3E9A84), and Warm Silk Ivory (#F7F1E5) neo-Chinese architectural cinema palette.
- Don't: Never load external CDN scripts, Google Fonts links, third-party MP3/WAV audio files, stock photos, or make any backend/API network requests.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, or produce console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open to a dark empty screen or block frame one with a splash modal — frame one must immediately blaze with the illuminated eight-tier pagoda spire, live crown LED marquee, active four-facade wing-burst fireworks, and flowing boulevard traffic light-trails.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across React or Three.js modules — centralize all HUD labels, show suite names, camera labels, wish presets, and variable defaults in a single src/content.ts.

## Motion
- Continuous 60fps Three.js spectacle active on frame one: the towering eight-tier Celestial Pagoda Spire rises with glowing under-eave amber cornices and live LED crown marquee while synchronized champagne-gold and vermilion wing-burst plumes fan simultaneously off all four facades of multiple tiers, illuminating drifting smoke halos and reflecting off wet urban boulevards threaded with streaming headlight and taillight light-trails.
- Interactive Choreography & Tap-to-Launch: switching between Golden Pagoda Wings, Vermilion Dragon Ascent, Jade Lantern Bloom, and Midnight Grand Finale immediately transforms the 8-tier ignition wave patterns, plume geometry (feathered horizontal wings, spiraling double helices, willow curtains, full-height salvos), spire cornice uplight hue, and acoustic rhythm; clicking or tapping open night sky launches an immediate aerial shell right at that 3D sky point.
- One-click Rehearse Midnight (10s) finale: orchestrates a dramatic ten-second ascending pagoda illumination chase climbing sequentially from Tier 1 through Tier 8 while flashing bold luminous numerals (10 to 1) across the spire crown marquee and facade lighting bands, synced to accelerating ceremonial drum hits; at 00:00 erupts into a 14-second full 8-tier 360-degree wing-burst avalanche, spiraling golden dragon ribbons, booming gong and bell harmonic resonance, and glowing custom crown greeting.
- Four director cameras (Boulevard Hero, Hillside Overlook, Aerial Wing Orbit, Crown Spire Ascent) glide seamlessly with 950ms damped cubic easing plus full pointer drag-orbit and scroll-zoom freedom; Aerial Wing Orbit sweeps continuously 360 degrees around the firing tiers; honors prefers-reduced-motion by calming camera sweep speed and particle flash intensity while preserving full 3D interactivity.

## Imagery
100% code-drawn Three.js WebGL architecture and procedural visuals: original eight-tier upward-flaring pagoda-inspired supertall glass tower with celadon-obsidian GLSL curtain-wall reflections, antique-bronze corner ribs, sculpted geometric lattice medallions, glowing under-eave amber cornices, and 360-degree Canvas2D micro-LED crown wish marquee; 32 four-facade synchronized tier firework wing-burst banks + volumetric lit smoke halos; custom GLSL wet-asphalt urban grid with hundreds of GPU-animated golden and crimson traffic light-trails; 28+ articulated surrounding metropolis towers with procedural windows; distant moonlit mountain basin ridges; and 2x HTML Canvas keepsake poster renderer.

## Tone
Monumental neo-Chinese architectural cinema, disciplined obsidian-and-celadon night luxury illuminated by warm champagne gold and festive lacquer vermilion — dramatic, intricate, and stately, never cartoonish or garish neon clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-taipei-skyline-tower-fireworks-show · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
