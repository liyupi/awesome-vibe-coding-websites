---
name: "3D Sydney Harbour Fireworks Cinema"
rounded: "full"
colors:
  obsidian_harbour: "#090A10"
  deep_cove_indigo: "#0E1525"
  champagne_gold: "#E6C27A"
  festive_vermilion: "#D94136"
  amber_candlelight: "#F3A953"
  warm_ivory: "#F7F1E3"
  muted_champagne: "#A99F8D"
typography:
  display_ceremonial_headlines: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  choreography_console_editorial_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_camera_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL harbour viewport with 20px desktop / 12px mobile safe-area inset margins for floating glass controls, leaving the central 68% panoramic horizon (bridge arch, golden waterfall, sail-shell pavilion, aerial fireworks, and shimmering water reflection) completely unobstructed."
radius: "Refined maritime glass geometry: 14px for floating Director HUD docks and Wish Studio sheets, 10px for choreography palette buttons and camera tabs, 999px for countdown capsules and status pills, accented by 1px borders in rgba(230, 194, 122, 0.24)."
---

# 3D Sydney Harbour Fireworks Cinema — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D harbour fireworks symphony staged across an illuminated parabolic steel-arch bridge with an iconic cascading golden spark-curtain waterfall, a sculptural multi-shell waterfront performing pavilion, glowing harbour spectator yachts, and real-time shimmering water mirror reflections. Includes an interactive fireworks palette and tempo choreography board, tap-to-launch aerial mortars, three cinematic camera angles, live dynamic midnight countdown with a one-click 10-second rehearsal trigger, customizable #wish= sky-message greeting banner, layered procedural Web Audio synthesis, and offline 60fps WebM plus 2x PNG poster export.

- Audience: Event producers, luxury hospitality teams, creative agencies, and individuals sharing interactive New Year fireworks greeting links or presenting a live harbour midnight countdown display.
- Tone: Grand waterfront cinema, warm nocturnal luxury, symphonic midnight spectacle — never cartoonish, cluttered, or harsh.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Harbour** `#090A10` — Primary nocturnal sky canvas, marine atmospheric fog base, and deep water horizon.
- **Deep Cove Indigo** `#0E1525` — Upper zenith sky gradient tint, frosted Director HUD glass panels, and dark reflective harbour trough tones.
- **Champagne Gold** `#E6C27A` — Iconic bridge golden curtain waterfall, willow firework crowns, active choreography pills, and 1px architectural HUD hairlines.
- **Festive Vermilion** `#D94136` — Vermilion peony aerial shells, Rehearse Midnight CTA highlight, live recording indicator, and warm pavilion accent wash.
- **Amber Candlelight** `#F3A953` — Bridge deck roadway lamps, sculptural sail-shell architectural uplighting, skyline window grids, and firework ember trails.
- **Warm Ivory** `#F7F1E3` — Starlight chrysanthemum sparks, high-contrast WCAG AA HUD text, pearl-glazed sail shell highlights, and sky greeting lettering.
- **Muted Champagne** `#A99F8D` — Secondary choreography labels, focal-length telemetry, and quiet footer metadata.

## Typography
- **Display & Ceremonial Headlines** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Choreography Console & Editorial Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown & Camera Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL harbour viewport with 20px desktop / 12px mobile safe-area inset margins for floating glass controls, leaving the central 68% panoramic horizon (bridge arch, golden waterfall, sail-shell pavilion, aerial fireworks, and shimmering water reflection) completely unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL coastal architecture (parabolic steel-arch bridge lattice and stone pylons, interlocking vaulted sail-shell waterfront pavilion, skyline silhouette towers, illuminated harbour yachts), custom GLSL rippling mirror water reflection shader, multi-stage GPU particle fireworks with trails and crackles, cascading golden curtain spark emitters, and floating drone-light sky greeting projection.

## Shapes
- Border radius: Refined maritime glass geometry: 14px for floating Director HUD docks and Wish Studio sheets, 10px for choreography palette buttons and camera tabs, 999px for countdown capsules and status pills, accented by 1px borders in rgba(230, 194, 122, 0.24). (token: `full`)

## Components
- 3D Harbour Steel-Arch Bridge & Golden Curtain Waterfall (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) behind lightweight pointer-events-none HUD layers. Default Yacht Deck camera frames the sweeping bridge arch on center-left, golden waterfall pouring into the mirrored harbour center, sculptural sail-shell pavilion glowing on the right headland, and wide aerial fireworks canopy across both 1440x900 desktop and 390x844 mobile.)
- Sculptural Sail-Shell Waterfront Pavilion & Mirror Harbour Water (Foreground-to-midground waterfront horizon occupying the lower 42% of the viewport with crisp mirror symmetry against the upper pyrotechnic sky.)
- Interactive Multi-Stage Fireworks Symphony & Floating Sky Greeting (Upper 55% night-sky amphitheater keeping the Sky Message Banner cleanly framed above the bridge crest without colliding with top HUD chrome.)
- Top Cinema Header & Live Dynamic Midnight Countdown Bar (Centered floating glass bar at top (max-width 1360px, 16px inset on desktop; clean compact 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Fireworks Choreography, Camera & Export Console (Desktop / Mobile Drawer) (Desktop: centered horizontal frosted glass dock (bottom 20px, max-width 1180px, 1px Champagne Gold hairline border). Mobile (<768px): compact bottom bar + smooth bottom drawer max-height 74dvh with zero horizontal scroll.)
- Sky Wish Studio, Layered Web Audio Engine & Colophon (Non-blocking right-aligned floating glass sheet above the dock on desktop; quiet colophon pinned cleanly at bottom-left on desktop and inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, UI, sky messages, presets, posters, code comments, or copy; always compute the next New Year midnight dynamically from new Date().
- Don't: Never include any real commercial brands, tourism board trademarks, sponsor logos, or trademarked venue names anywhere in the scene or HUD.
- Don't: Never use cheap oversaturated cartoon red/yellow fireworks or flat unlit untextured primitives; uphold the Obsidian (#090A10), Deep Cove Indigo (#0E1525), Champagne Gold (#E6C27A), Festive Vermilion (#D94136), and Amber Candlelight (#F3A953) luxury waterfront cinema aesthetic.
- Don't: Never use external CDN scripts, Google Fonts links, third-party audio MP3/WAV files, or any backend/API network calls.
- Don't: Never ship source maps, copy src/ into dist/, exceed 20 MB in dist/, or emit console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never present a dark empty opening frame waiting for the first firework or block load with a splash modal — frame one must immediately glow with the golden curtain bridge waterfall, active aerial fireworks bursts, illuminated sail shells, and live water reflections.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across components — keep all labels, fireworks suite copy, wish presets, camera names, and default variable values centralized in src/content.ts.

## Motion
- Continuous 60fps Three.js render loop opening immediately into an active harbour symphony: uninterrupted golden spark-curtain waterfall streaming off the bridge deck, staggered initial aerial fireworks already blooming on frame one, animated GLSL water wave normals reflecting every burst and arch light in real time, and softly bobbing illuminated harbour yachts.
- Interactive Choreography & Tap-to-Launch: switching between Champagne Gold, Vermilion Peony, Starlight Willow, and Grand Finale Barrage shifts upcoming mortar volleys, bridge arch lighting mood, and waterfall intensity seamlessly; clicking or tapping anywhere in the sky fires a live ascending mortar trail that bursts at the pointer coordinate with dynamic water reflection.
- One-click Rehearse Midnight (10s) finale: orchestrates a ten-second rising countdown cadence with synchronized bridge pylon strobe pulses and sequential arch ignition; at 00:00 unleashes an intensified double-density Golden Curtain Waterfall across the entire span, launches a 14-second Grand Finale Barrage from the bridge deck and harbour barges, and illuminates the custom Sky Message Banner in radiant warm gold.
- Three cinema cameras (Yacht Deck, Helicopter Aerial, Waterfront Promenade) glide cleanly via damped 950ms cubic interpolation with gentle maritime motion on Yacht Deck and sweeping drone curve on Helicopter Aerial; honors prefers-reduced-motion by softening camera motion and burst flash intensity while keeping full interactive WebGL rendering.

## Imagery
100% code-drawn Three.js WebGL coastal architecture (parabolic steel-arch bridge lattice and stone pylons, interlocking vaulted sail-shell waterfront pavilion, skyline silhouette towers, illuminated harbour yachts), custom GLSL rippling mirror water reflection shader, multi-stage GPU particle fireworks with trails and crackles, cascading golden curtain spark emitters, and floating drone-light sky greeting projection.

## Tone
Grand waterfront cinema, warm nocturnal luxury, symphonic midnight spectacle — never cartoonish, cluttered, or harsh.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-sydney-harbour-fireworks-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
