---
name: "3D Brass New Year Countdown Bell-Tower"
rounded: "full"
colors:
  foundry_obsidian: "#08090D"
  forged_gunmetal_slate: "#14171F"
  brushed_champagne_brass: "#D9B36C"
  hammered_cathedral_bronze: "#9C6B3B"
  belfry_amber_lantern: "#F2A84B"
  signal_vermilion_copper: "#CF4A38"
  warm_parchment_ivory: "#F6EFE0"
  weathered_pewter: "#9E978B"
typography:
  monumental_display_foundry_branding_poster_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  console_ui_wish_studio_editorial_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  mechanical_split_flap_numerals_marquee_cells_strike_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL architectural stage with 20px desktop / 12px mobile safe-area inset margins for floating glass chrome, framing the monumental brushed-brass bell tower cleanly above the horizon while keeping the precision Split-Flap countdown board legible and balanced without obscuring the swinging bronze bell or backlit clock dial."
radius: "Industrial horological precision: 12px for riveted brushed-brass split-flap chassis and floating console docks; 8px for individual split-flap cell housings, camera buttons, and finish mood swatches; 999px for stroke counter badges and audio toggles, framed by 1px rgba(217, 179, 108, 0.28) brushed-brass hairlines."
---

# 3D Brass New Year Countdown Bell-Tower — Design System

## Overview
A sculptural, architectural Three.js 3D brushed-brass New Year clock-and-bell tower paired with a precision mechanical Split-Flap midnight countdown board for [BRAND]. Computes the live countdown dynamically via new Date() to the next midnight New Year (plus an instant 'Rehearse Midnight (10s)' finale trigger and manual 'Ring Bell' striker), showcasing a swinging hammered-bronze bell pendulum, visible rotating brass escapement gears, backlit Roman-numeral clock dial, authentic procedural Web Audio mechanical split-flap clacks and resonant inharmonic bronze bell strikes (zero external audio files, mute toggle), drifting 3D gold-leaf confetti shower at zero, customizable mechanical split-flap celebration marquee, stateful #wish= shareable URL links, 4 director camera perspectives, offline 60fps WebM cinema recording, crisp 2x PNG keepsake poster export, clean 390px mobile drawer layout, and centralized copy in src/content.ts.

- Audience: Event producers, luxury hospitality lounges, design studios, watchmaking and architecture enthusiasts, and individuals hosting a live New Year midnight countdown screen or sending bespoke #wish= countdown links.
- Tone: Monumental architectural horology, brushed-brass industrial luxury, warm obsidian cathedral dusk — tactile, weighted, mechanical, and ceremonial without cartoonish gloss or neon clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Foundry Obsidian** `#08090D` — Primary nocturnal sky backdrop, deep architectural shadow voids, and poster frame base.
- **Forged Gunmetal Slate** `#14171F` — Cast-iron bell tower base piers, split-flap mechanical flap plates, and frosted glass HUD panel fill.
- **Brushed Champagne Brass** `#D9B36C` — Sculpted architectural tower pilasters, belfry arches, rotating escapement gears, riveted split-flap frame, active pills, and 1px hairline borders.
- **Hammered Cathedral Bronze** `#9C6B3B` — Monumental swinging belfry bell body, oxidized copper patina recesses, and structural cross-bracing.
- **Belfry Amber Lantern** `#F2A84B` — Backlit Roman-numeral clock dial glow, interior belfry floodlight flare on bell strikes, and rising golden dust motes.
- **Signal Vermilion Copper** `#CF4A38` — Signature 'Rehearse Midnight (10s)' CTA highlight, final 10-second flap pulse indicator, and live WebM REC badge.
- **Warm Parchment Ivory** `#F6EFE0` — WCAG AA high-contrast split-flap numerals and marquee letters, display titles, and clock dial highlights.
- **Weathered Pewter** `#9E978B` — Secondary unit captions (DAYS/HRS/MIN/SEC), horological telemetry, and understated colophon copy.

## Typography
- **Monumental Display, Foundry Branding & Poster Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Console UI, Wish Studio & Editorial Captions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Mechanical Split-Flap Numerals, Marquee Cells & Strike Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL architectural stage with 20px desktop / 12px mobile safe-area inset margins for floating glass chrome, framing the monumental brushed-brass bell tower cleanly above the horizon while keeping the precision Split-Flap countdown board legible and balanced without obscuring the swinging bronze bell or backlit clock dial.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL brushed-brass architectural bell tower (forged gunmetal plinth, chamfered brass columns, procedural metallic brushed/hammered PBR roughness & bump textures, PMREM warm foundry reflections, animated meshing brass spur gears and escapement wheel, procedural 1024x1024 Canvas2D backlit Roman-numeral clock dial with animated hands, lathed hammered-bronze swinging pendulum bell with articulated inner clapper, gilded crown finial, volumetric-style warm spotlight cones), 600+ instanced 3D fluttering gold-leaf confetti particles, precision mechanical CSS-3D Split-Flap countdown & marquee board, bespoke inline SVG foundry bell crest, and offline 2x HTML Canvas keepsake poster rendering — zero external images.

## Shapes
- Border radius: Industrial horological precision: 12px for riveted brushed-brass split-flap chassis and floating console docks; 8px for individual split-flap cell housings, camera buttons, and finish mood swatches; 999px for stroke counter badges and audio toggles, framed by 1px rgba(217, 179, 108, 0.28) brushed-brass hairlines. (token: `full`)

## Components
- 3D Brushed-Brass Architectural Bell Tower, Clockwork Gears & Backlit Roman Dial (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) positioning the full bell tower cleanly in the upper-center 70% of the viewport so the mechanical Split-Flap countdown board sits harmoniously below the plinth without blocking the clock dial or swinging bell across both 1440x900 desktop and 390x844 mobile.)
- Swinging Hammered-Bronze Bell Pendulum & 3D Gold-Leaf Confetti Shower (Focal centerpiece inside the upper-middle belfry arches (highlighted up close in the 'Belfry Pendulum' camera mode), with 3D gold-leaf particles drifting across the full depth of the scene.)
- Precision Mechanical Split-Flap Midnight Countdown & Customizable Brass Marquee (Desktop: centered architectural instrument cluster above the bottom console (`bottom: 92px`, max-width 780px, slender height ~138px so the entire brass tower rises cleanly above it). Mobile (`390x844`): compact full-width 4-pair split-flap countdown strip + marquee pill cleanly tucked above the bottom bar with zero horizontal overflow.)
- Top Foundry Header, Rehearse Midnight (10s) Trigger & Procedural Web Audio Controls (Centered floating frosted glass bar at top (16px inset desktop, max-width 1380px; streamlined 12px inset bar on 390px mobile displaying brand, Rehearse Midnight, and Sound toggle with zero horizontal overflow).)
- Bottom Director Cameras, Lighting Moods, Gold Shower & WebM / 2x PNG Export Dock (Desktop: centered horizontal glass dock (`bottom: 20px`, max-width 1260px, 1px brushed-brass hairline border). Mobile (<768px): compact action bar + smooth tabbed bottom drawer with zero horizontal scroll.)
- Marquee & Wish Studio, Authentic Split-Flap & Bronze Bell Web Audio & Colophon (Non-blocking right-aligned floating glass card above the bottom console on desktop (`right: 20px, bottom: 92px`, width 364px); discreet colophon fixed at bottom-left on desktop and inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (zero four-digit year numbers anywhere) or specific calendar month/day strings in titles, split-flap countdown displays, brass tower engravings, marquee presets, #wish= links, posters, or copy; always calculate the next midnight New Year dynamically via new Date().
- Don't: Never include any real commercial watchmakers, luxury clock brands, trademarked landmark names, or corporate sponsors anywhere in the 3D architecture, presets, or HUD.
- Don't: Never use flat untextured yellow primitives or rainbow cartoon confetti; preserve the Foundry Obsidian (#08090D), Forged Gunmetal Slate (#14171F), Brushed Champagne Brass (#D9B36C), Hammered Cathedral Bronze (#9C6B3B), Belfry Amber Lantern (#F2A84B), Signal Vermilion Copper (#CF4A38), and Warm Parchment Ivory (#F6EFE0) architectural horology palette with realistic PMREM metallic reflections.
- Don't: Never load external CDN scripts, Google Fonts links, external MP3/WAV audio files, stock photos, or any backend/API network calls.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, or leave any console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open on a dark empty viewport or block frame one with a modal — frame one must immediately display the illuminated brushed-brass bell tower, rotating escapement gears, backlit Roman dial, swinging bronze bell, and live ticking mechanical Split-Flap countdown board.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across UI or 3D components — centralize all HUD labels, marquee wish presets, lighting mood descriptions, camera names, and default variable values in src/content.ts.

## Motion
- Immediate luminous frame-one architectural presence: the brushed-brass bell tower rises majestically against obsidian night mist under warm directional foundry rim lights, interlocking brass escapement gears mesh and turn steadily, backlit Roman-numeral clock hands tick live, the hammered-bronze bell sways with subtle weighted momentum, golden dust motes drift upward, and the mechanical Split-Flap board ticks cleanly every second toward the dynamically computed next midnight New Year.
- Signature 'Rehearse Midnight (10s)' climax choreography: clicking Rehearse Midnight snaps the Split-Flap board through a crisp mechanical clack cascade to 00:00:00:10 while sweeping the 3D tower clock hands smoothly toward twelve; each second flips down with mechanical flap clacks and soft horological escapement ticks; at 00:00:00:00 the massive hammered-bronze bell accelerates into dramatic swinging arcs, striking 12 synchronized resonant bronze tolls with golden shockwave rings and surging amber belfry floodlights, the split-flap celebration marquee cascades flap-by-flap to spell [MARQUEE_HEADLINE], and 600+ tumbling 3D brushed-gold-leaf confetti flakes shower down through warm architectural spotlights.
- Four Director Camera perspectives (Monumental Front, Belfry Pendulum, Clockwork Gears, Midnight Crown; shortcuts 1–4) glide via 900ms damped cubic interpolation alongside responsive pointer orbit drag and scroll zoom.
- Respects prefers-reduced-motion by disabling continuous confetti wind turbulence and rapid pendulum swings, stepping split-flap digits instantaneously without 3D flip flicker, and holding steady architectural lighting.

## Imagery
100% code-drawn Three.js WebGL brushed-brass architectural bell tower (forged gunmetal plinth, chamfered brass columns, procedural metallic brushed/hammered PBR roughness & bump textures, PMREM warm foundry reflections, animated meshing brass spur gears and escapement wheel, procedural 1024x1024 Canvas2D backlit Roman-numeral clock dial with animated hands, lathed hammered-bronze swinging pendulum bell with articulated inner clapper, gilded crown finial, volumetric-style warm spotlight cones), 600+ instanced 3D fluttering gold-leaf confetti particles, precision mechanical CSS-3D Split-Flap countdown & marquee board, bespoke inline SVG foundry bell crest, and offline 2x HTML Canvas keepsake poster rendering — zero external images.

## Tone
Monumental architectural horology, brushed-brass industrial luxury, warm obsidian cathedral dusk — tactile, weighted, mechanical, and ceremonial without cartoonish gloss or neon clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-brass-new-year-countdown-bell-tower · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
