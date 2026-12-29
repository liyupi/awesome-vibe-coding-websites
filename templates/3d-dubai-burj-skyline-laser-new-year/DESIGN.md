---
name: "3D Dubai-Skyline Laser New Year Show"
rounded: "none"
colors:
  warm_obsidian_desert: "#07080E"
  mirage_night_indigo: "#101726"
  champagne_gold: "#E8C478"
  festive_vermilion: "#D94236"
  amber_desert_glow: "#F4A94E"
  warm_ivory_laser: "#F8F2E4"
  muted_sand_champagne: "#A89E8C"
typography:
  display_ceremonial_headlines: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  choreography_console_editorial_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_laser_telemetry_facade_clock: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL desert-metropolis viewport with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass docks, keeping the central 72% vertical spire axis, sweeping sky laser canopy, and foreground dancing golden fountain lagoon completely unobstructed."
radius: "Precision architectural glass geometry: 14px for floating Director HUD docks and Facade Wish Studio cards, 10px for choreography suites and camera controls, 999px for countdown capsules and status pills, framed with sharp 1px borders in rgba(232, 196, 120, 0.25)."
---

# 3D Dubai-Skyline Laser New Year Show — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D supertall desert-metropolis glass spire New Year LED facade, volumetric sky laser, wrap-around radial pyrotechnics, and choreographed dancing golden water-fountain extravaganza. Features an interactive high-resolution LED pixel curtain rendering visitor wishes and dynamic countdown choreography right up the towering stepped spire, multi-tier radial fireworks bursting outward from setback terraces, sweeping volumetric sky lasers, thousands of golden dancing fountain arcs mirrored on a custom GLSL crescent lagoon, four director cameras, live dynamic midnight countdown with a one-click 10-second rehearsal trigger, #wish= share links, procedural Web Audio synth bass plus laser sweeps and fireworks, and offline 60fps WebM plus 2x PNG poster export.

- Audience: Luxury hospitality destinations, flagship event producers, futuristic brand studios, and individuals sending personalized interactive skyscraper LED wish links or running an ultra-wide midnight countdown display.
- Tone: Monumental futuristic luxury cinema, architectural precision, warm gold-and-obsidian nocturnal grandeur — never cluttered, cartoonish, or jarring neon slop.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Desert** `#07080E` — Primary nocturnal desert sky canvas, horizon atmospheric mist, and deep lagoon water base.
- **Mirage Night Indigo** `#101726` — Upper zenith sky gradient tint, dark reflective architectural glass tiers, and frosted Director HUD surfaces.
- **Champagne Gold** `#E8C478` — Primary spire LED facade pixel curtain glow, golden dancing water-fountain jets, active suite highlights, and 1px architectural HUD borders.
- **Festive Vermilion** `#D94236` — Radial spire vermilion pyrotechnic crowns, Rehearse Midnight trigger highlight, recording pulse dot, and kinetic facade wave sweeps.
- **Amber Desert Glow** `#F4A94E` — Setback terrace architectural floodlights, submerged fountain uplights, surrounding metropolis skyline windows, and molten spark ribbons.
- **Warm Ivory Laser** `#F8F2E4` — High-luminance LED facade typography, volumetric sky laser cores, WCAG AA HUD text, and cresting fountain mist highlights.
- **Muted Sand Champagne** `#A89E8C` — Secondary console telemetry, camera focal readouts, and restrained colophon metadata.

## Typography
- **Display & Ceremonial Headlines** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Choreography Console & Editorial Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown, Laser Telemetry & Facade Clock** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL desert-metropolis viewport with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass docks, keeping the central 72% vertical spire axis, sweeping sky laser canopy, and foreground dancing golden fountain lagoon completely unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL supertall desert-metropolis architecture (original 7-tier stepped tri-lobed glass spire with custom GLSL high-resolution LED pixel-curtain shader; surrounding illuminated skyline silhouette towers; palm-lined crescent promenade; 6,000+ GPU-animated golden dancing water-fountain arcs), custom additive volumetric Fresnel sky laser arrays, custom GLSL mirror lagoon shader with live firework and facade reflection uniforms, multi-tier wrap-around radial spire pyrotechnics, and 2x HTML Canvas keepsake poster export.

## Shapes
- Border radius: Precision architectural glass geometry: 14px for floating Director HUD docks and Facade Wish Studio cards, 10px for choreography suites and camera controls, 999px for countdown capsules and status pills, framed with sharp 1px borders in rgba(232, 196, 120, 0.25). (token: `none`)

## Components
- 3D Supertall Glass Spire & Customizable LED Facade Pixel Curtain (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) behind lightweight pointer-events-none HUD overlays. Default Fountain Promenade camera frames the full monumental spire vertically centered above the golden dancing fountain lagoon with dramatic symmetrical sky space for lasers and radial fireworks at both 1440x900 desktop and 390x844 mobile.)
- Multi-Tier Wrap-Around Radial Spire Pyrotechnics & Volumetric Sky Lasers (Full vertical and lateral sky amphitheater flanking both sides of the supertall spire so radial bursts and geometric laser fans fill the widescreen horizon symmetrically.)
- Choreographed Golden Dancing Water-Fountain Lagoon & Metropolis Skyline (Lower 38% foreground lagoon and flanking boulevard skyline grounding the supertall spire in grand urban scale and rich water reflections.)
- Top Cinema Header & Live Dynamic Midnight Countdown Bar (Centered floating frosted glass bar at top (max-width 1360px, 16px inset desktop; clean compact 12px inset layout on 390px mobile with zero horizontal overflow).)
- Bottom Show Choreography, 4-Camera Director & Export Console (Desktop: centered horizontal frosted glass dock (bottom 20px, max-width 1260px, 1px Champagne Gold hairline border). Mobile (<768px): compact bottom action bar + smooth frosted drawer max-height 74dvh with zero horizontal scroll.)
- Facade Wish Studio, Procedural Epic Bass & Laser Web Audio & Colophon (Non-blocking floating glass sheet above the right edge of the desktop dock; restrained colophon pinned at bottom-left on desktop and inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, UI, spire LED curtain, presets, posters, code comments, or copy; always compute the next New Year midnight dynamically from new Date().
- Don't: Never include any real commercial brands, real skyscraper trademark names, real estate developers, sponsor logos, or trademarked hotel/mall names anywhere in the scene, UI copy, or code; refer to the original tower only by invented names such as [BRAND] or Meridian Desert Spire.
- Don't: Never use cheap neon cyber-slop clashing cyan/magenta primaries or flat untextured boxes; uphold the Warm Obsidian Desert (#07080E), Mirage Night Indigo (#101726), Champagne Gold (#E8C478), Festive Vermilion (#D94236), Amber Desert Glow (#F4A94E), and Warm Ivory Laser (#F8F2E4) luxury architectural cinema palette.
- Don't: Never load external CDN scripts, Google Fonts links, third-party MP3/WAV audio files, or make any backend/API network requests.
- Don't: Never ship source maps, copy src/ into dist/, exceed 20 MB in dist/, or emit console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open to a dark empty scene or block frame one with a splash modal — frame one must immediately blaze with the illuminated LED pixel-curtain spire, sweeping volumetric sky lasers, active golden dancing fountain arcs, radial spire bursts, and shimmering lagoon reflections.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across components — centralize all HUD labels, show suite names, camera descriptions, wish presets, and variable defaults in a single src/content.ts.

## Motion
- Continuous 60fps Three.js render loop opening immediately on frame one into an active midnight extravaganza: the towering Meridian Desert Spire LED pixel curtain streaming animated Champagne Gold geometric waves and crisp greeting lettering, sweeping volumetric sky lasers fanning across the starfield, radial terrace pyrotechnics blooming symmetrically off the stepped setbacks, thousands of golden fountain water jets arcing over the GLSL mirror lagoon, and surrounding skyline towers glowing softly.
- Interactive Show Choreography & Tap-to-Launch: switching between Imperial Gold Curtain, Desert Laser Prism, Crimson Spire Burst, and Midnight Horizon Finale instantly transforms the spire LED facade shader patterns, volumetric laser sweep geometry, fountain jet heights, and radial firework palettes; clicking or tapping anywhere in the open sky launches a live pyrotechnic burst right at that 3D sky point with synchronized lagoon mirror flash.
- One-click Rehearse Midnight (10s) finale: orchestrates a thrilling ten-second ascending vertical light-chase up the stepped glass spire while projecting bold countdown numerals across the LED pixel curtain, tightening laser fans inward, and pulsing rising fountain jets; at 00:00 erupts into a 14-second full-height spiral wrap-around radial pyrotechnic barrage, maximum-height golden fountain geyser chorus, converging sky laser crown, and radiant facade celebration displaying the visitor's custom greeting.
- Four director cameras (Fountain Promenade, Lagoon Overlook, Aerial Spire Orbit, Summit Laser Crown) glide seamlessly via 950ms damped cubic-bezier interpolation with smooth helicopter circling on Aerial Spire Orbit and architectural ascent on Summit Laser Crown; honors prefers-reduced-motion by moderating camera travel and strobe pulse speed while preserving full 3D interactivity.

## Imagery
100% code-drawn Three.js WebGL supertall desert-metropolis architecture (original 7-tier stepped tri-lobed glass spire with custom GLSL high-resolution LED pixel-curtain shader; surrounding illuminated skyline silhouette towers; palm-lined crescent promenade; 6,000+ GPU-animated golden dancing water-fountain arcs), custom additive volumetric Fresnel sky laser arrays, custom GLSL mirror lagoon shader with live firework and facade reflection uniforms, multi-tier wrap-around radial spire pyrotechnics, and 2x HTML Canvas keepsake poster export.

## Tone
Monumental futuristic luxury cinema, architectural precision, warm gold-and-obsidian nocturnal grandeur — never cluttered, cartoonish, or jarring neon slop.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-dubai-burj-skyline-laser-new-year · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
