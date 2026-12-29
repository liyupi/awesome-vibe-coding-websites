---
name: "3D Paris-Eiffel Sparkle New Year Cinema"
rounded: "full"
colors:
  warm_obsidian_night: "#08090F"
  seine_velvet_indigo: "#101624"
  champagne_gold: "#E8C57B"
  festive_vermilion: "#D84339"
  amber_promenade_glow: "#F4AE52"
  warm_ivory_sparkle: "#F8F2E4"
  muted_champagne: "#ACA18F"
typography:
  display_ceremonial_headlines: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_editorial_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_camera_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL Parisian riverfront viewport with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass docks, keeping the central 70% skyline panorama (sparkling iron lattice tower, sweeping twin searchlights, aerial fireworks, stone bridge, and mirrored Seine river) completely unobstructed."
radius: "Refined Parisian architectural glass geometry: 14px for floating Director HUD docks and Sky Wish Studio panels, 10px for choreography suites and camera buttons, 999px for countdown capsules and status badges, edged with delicate 1px borders in rgba(232, 197, 123, 0.24)."
---

# 3D Paris-Eiffel Sparkle New Year Cinema — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D Parisian iron lattice tower champagne-sparkle and Seine midnight fireworks symphony featuring thousands of strobing golden lattice bulbs, rotating twin volumetric summit searchlights, synchronized riverfront pyrotechnics mirrored on custom GLSL Seine waves, illuminated stone bridge arches and gliding riverboats, four director camera perspectives, live dynamic midnight countdown with one-click 10-second rehearsal finale, customizable #wish= sky greeting banner, layered procedural Web Audio orchestral chimes and champagne fizz, and offline 60fps WebM plus 2x PNG poster export.

- Audience: Luxury hospitality houses, event directors, creative studios, and individuals sending interactive Parisian midnight sparkle greeting links or projecting an atmospheric New Year countdown centerpiece.
- Tone: Nocturnal Parisian haute cinema, warm champagne elegance, luminous architectural grandeur — never garish, cartoonish, or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Night** `#08090F` — Primary nocturnal sky canvas, atmospheric distance mist base, and midnight river depth.
- **Seine Velvet Indigo** `#101624` — Upper zenith dome gradient tint, frosted Director HUD glass surfaces, and dark reflective wave troughs.
- **Champagne Gold** `#E8C57B` — Iconic lattice tower floodlights, thousands of strobing champagne sparkle bulbs, active choreography accents, and 1px architectural HUD hairlines.
- **Festive Vermilion** `#D84339` — Crimson peony fireworks, Rehearse Midnight CTA highlight, live recording pulse badge, and warm Haussmann salon glints.
- **Amber Promenade Glow** `#F4AE52` — Stone river bridge globe lamps, tower interior deck uplighting, cruise boat deck lanterns, and descending willow spark trails.
- **Warm Ivory Sparkle** `#F8F2E4` — High-intensity diamond strobe bulb cores, crisp WCAG AA HUD typography, summit beacon flare, and sky greeting lettering.
- **Muted Champagne** `#ACA18F` — Secondary console micro-labels, camera focal telemetry, and restrained colophon metadata.

## Typography
- **Display & Ceremonial Headlines** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Director Console & Editorial Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown & Camera Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL Parisian riverfront viewport with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass docks, keeping the central 70% skyline panorama (sparkling iron lattice tower, sweeping twin searchlights, aerial fireworks, stone bridge, and mirrored Seine river) completely unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL Parisian nocturnal architecture (procedural wrought-iron parabolic lattice tower with X-bracing, filigree arches, three observation decks, and 3,600+ GLSL champagne sparkle bulbs; twin volumetric Fresnel searchlights; multi-arch illuminated stone Seine bridge; Haussmannian riverside silhouettes with lit windows; manicured promenade lanterns; gliding glass riverboats), custom GLSL mirror Seine water shader with live firework reflection uniforms, multi-stage GPU particle pyrotechnics, and floating drone-light sky greeting projection.

## Shapes
- Border radius: Refined Parisian architectural glass geometry: 14px for floating Director HUD docks and Sky Wish Studio panels, 10px for choreography suites and camera buttons, 999px for countdown capsules and status badges, edged with delicate 1px borders in rgba(232, 197, 123, 0.24). (token: `full`)

## Components
- 3D Procedural Parisian Iron Lattice Tower & Champagne Sparkle System (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) behind lightweight pointer-events-none HUD layers. Default Seine Cruise Boat camera frames the full tower slightly right-of-center above the illuminated stone bridge and mirror river, leaving expansive dark night sky on left and upper crown for fireworks and the floating sky greeting across both 1440x900 desktop and 390x844 mobile.)
- Twin Volumetric Summit Searchlights & Illuminated Seine Riverfront (Lower 40% waterfront foreground and left-to-right bridge embankment establishing cinematic depth and mirror symmetry beneath the towering vertical spire.)
- Synchronized Riverfront Fireworks Symphony & Floating Sky Greeting (Expansive upper 60% night-sky canvas framing the luminous fireworks canopy cleanly around the iron lattice tower and summit searchlights.)
- Top Cinema Header & Live Dynamic Midnight Countdown Bar (Centered floating frosted glass bar at top (max-width 1360px, 16px inset desktop; streamlined 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Sparkle Choreography, 4-Camera Director & Export Console (Desktop: centered horizontal frosted glass dock (bottom 20px, max-width 1240px, 1px Champagne Gold hairline border). Mobile (<768px): sleek bottom pill bar + frosted drawer max-height 74dvh with zero horizontal scroll.)
- Sky Wish Studio, Procedural Orchestral Web Audio & Colophon (Non-blocking floating glass sheet above the right edge of the desktop console; quiet colophon pinned cleanly at bottom-left on desktop and inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, UI, sky greetings, presets, posters, code comments, or copy; always compute the next New Year midnight dynamically from new Date().
- Don't: Never include any real commercial brands, tourism board trademarks, sponsor logos, or trademarked venue names anywhere in the scene or HUD.
- Don't: Never use flat primitive cones or cheap garish neon colors for the tower or fireworks; craft authentic tapered parabolic iron lattice geometry and uphold the Warm Obsidian (#08090F), Seine Velvet Indigo (#101624), Champagne Gold (#E8C57B), Festive Vermilion (#D84339), and Amber Promenade (#F4AE52) luxury Parisian cinema aesthetic.
- Don't: Never load external CDN scripts, Google Fonts links, third-party MP3/WAV audio files, or make any backend/API network requests.
- Don't: Never ship source maps, copy src/ into dist/, exceed 20 MB in dist/, or emit console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open to a dark empty scene waiting for fireworks or block frame one with a splash modal — frame one must immediately shine with the sparkling golden lattice tower, sweeping twin summit searchlights, two active fireworks bursts, and live Seine water reflections.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across components — centralize all HUD labels, sparkle suites, camera labels, wish presets, and variable defaults in a single src/content.ts.

## Motion
- Continuous 60fps Three.js render loop opening immediately on frame one into an active midnight spectacle: 3,600+ warm-gold champagne bulbs actively strobing across the parabolic iron lattice tower, twin volumetric apex searchlights sweeping across the starfield, two pre-bloomed fireworks bursting above the riverfront, animated GLSL Seine waves mirroring every flash, and illuminated cruise boats gliding smoothly along the embankment.
- Interactive Sparkle & Pyrotechnics Choreography: switching across Champagne Shimmer, Golden Wave Ascent, Velvet Rose Gala, and Midnight Diamond Finale immediately shifts the tower's GPU sparkle shader wave pattern, warm lattice uplight mood, and upcoming riverfront firework palettes; clicking or tapping anywhere in the open sky launches a live ascending mortar comet that detonates at that 3D sky point and flashes across the Seine.
- One-click Rehearse Midnight (10s) crescendo: conducts a dramatic ten-second ascending countdown cadence where golden light rings sweep faster up the four iron legs each second and twin searchlights accelerate; at 00:00 triggers full-tower Midnight Diamond Overdrive strobing, launches a 14-second synchronized symmetric riverfront and flank firework barrage, and illuminates the custom Sky Greeting Banner in radiant Champagne Gold.
- Four director cameras (Seine Cruise Boat, Promenade Lawn, Aerial Orbit, Spire Sparkle) transition smoothly via 950ms damped cubic-bezier interpolation with subtle waterborne buoyancy on Seine Cruise Boat and graceful high-altitude circling on Aerial Orbit; honors prefers-reduced-motion by moderating camera sway and strobe contrast while keeping the full interactive 3D cinema alive.

## Imagery
100% code-drawn Three.js WebGL Parisian nocturnal architecture (procedural wrought-iron parabolic lattice tower with X-bracing, filigree arches, three observation decks, and 3,600+ GLSL champagne sparkle bulbs; twin volumetric Fresnel searchlights; multi-arch illuminated stone Seine bridge; Haussmannian riverside silhouettes with lit windows; manicured promenade lanterns; gliding glass riverboats), custom GLSL mirror Seine water shader with live firework reflection uniforms, multi-stage GPU particle pyrotechnics, and floating drone-light sky greeting projection.

## Tone
Nocturnal Parisian haute cinema, warm champagne elegance, luminous architectural grandeur — never garish, cartoonish, or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-paris-eiffel-sparkle-new-year-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
