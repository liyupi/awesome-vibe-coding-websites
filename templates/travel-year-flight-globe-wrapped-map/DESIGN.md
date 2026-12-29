---
name: "Travel Year Flight Globe Wrapped Map"
rounded: "full"
colors:
  deep_space_obsidian: "#07090F"
  obsidian_slate: "#101522"
  elevated_landmass_charcoal: "#1C2436"
  champagne_meridian_gold: "#E6C27A"
  amber_flight_beacon: "#F29D4B"
  horizon_sapphire_mist: "#3B6B9C"
  alabaster_ivory: "#F6F1E5"
  cartographic_pewter: "#9AA3B5"
typography:
  editorial_display_traveler_name_postcard_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  studio_ui_city_atlas_persona_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  iata_codes_lat_lon_telemetry_wrapped_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL orbital stage with 20px desktop / 12px mobile safe-area insets for frosted floating chrome, preserving at least 68% unobstructed central canvas framing the illuminated 3D Earth and its luminous champagne-gold flight arcs."
radius: "Precision instrument geometry: 14px for floating frosted glass docks, boarding-pass card, and Route Atlas drawer; 10px for continent filters, journey presets, and camera tabs; 999px for metric pills and city badges, finished with 1px rgba(230, 194, 122, 0.24) champagne-gold hairlines."
---

# Travel Year Flight Globe Wrapped Map — Design System

## Overview
An editorial, luxury-dark full-viewport Three.js 3D Travel Year flight-arc globe and footprint wrapped studio for [BRAND]. Visitors toggle or sequence visited destinations across 30 accurately georeferenced world cities spanning 6 continents to weave glowing champagne-gold geodesic flight arcs with animated aircraft beacons across an illuminated obsidian-slate Earth with atmospheric Fresnel halo and golden night-city light clusters. Automatically computes real great-circle kilometers/miles flown, Earth-circumference multiples, continents explored, longest haul leg, and a dynamic traveler persona badge, complete with stateful #wrapped= shareable links, procedural Web Audio warm aviation sonar chimes (zero external audio files, mute toggle), 4 director camera modes, offline 60fps WebM orbit video capture, crisp 2x PNG boarding-pass travel postcard export, clean 390px mobile drawer controls, and centralized single-file content in src/content.ts.

- Audience: Frequent travelers, designers, creative founders, digital nomads, and storytellers creating an interactive 3D year-in-flight recap globe, shareable travel link, or collectible boarding-pass postcard.
- Tone: Editorial nocturnal cartography, warm luxury aviation instrument craft, quiet obsidian and champagne-gold sophistication — tactile, legible, and celebratory without cartoonish clutter or generic neon glow.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Space Obsidian** `#07090F` — Primary orbital backdrop, deep cosmos canvas, and high-contrast postcard frame base.
- **Obsidian Slate** `#101522` — Earth ocean depths, frosted floating HUD glass panels, and boarding-pass card body.
- **Elevated Landmass Charcoal** `#1C2436` — Procedural continental landmasses on the 3D Earth surface providing crisp sculptural separation from dark slate oceans.
- **Champagne Meridian Gold** `#E6C27A` — Glowing geodesic flight arcs, active city beacon rings, primary CTA fills, hairline 1px glass borders, and persona crest accents.
- **Amber Flight Beacon** `#F29D4B` — Night-city golden coastal light clusters, animated aircraft beacon cores, home-hub marker pulse, and longest-haul highlight.
- **Horizon Sapphire Mist** `#3B6B9C` — Subtle twilight atmospheric Fresnel limb halo around the Earth curvature and deep bathymetric contour highlights.
- **Alabaster Ivory** `#F6F1E5` — WCAG AA primary headline and telemetry text, aircraft contrail heads, and boarding-pass IATA airport codes.
- **Cartographic Pewter** `#9AA3B5` — Secondary coordinate readouts, continent tags, distance unit captions, and subtle colophon labels.

## Typography
- **Editorial Display, Traveler Name & Postcard Titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI, City Atlas & Persona Descriptions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **IATA Codes, Lat/Lon Telemetry & Wrapped Metrics** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL orbital stage with 20px desktop / 12px mobile safe-area insets for frosted floating chrome, preserving at least 68% unobstructed central canvas framing the illuminated 3D Earth and its luminous champagne-gold flight arcs.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL illuminated Earth built from high-resolution procedural 2048x1024 Canvas2D cartographic landmass polygons across all 6 inhabited continents (with coastlines, subtle relief shading, fine latitude/longitude graticules, and luminous golden urban night-light clusters), custom GLSL Fresnel atmospheric rim-glow shader, glowing champagne-gold cubic-Bezier geodesic flight tubes with moving aircraft light beacons and contrail particles, subtle deep-space starfield, bespoke inline SVG meridian emblem and persona crests, and crisp 2x HTML Canvas boarding-pass travel postcard generation — zero external images or tile APIs.

## Shapes
- Border radius: Precision instrument geometry: 14px for floating frosted glass docks, boarding-pass card, and Route Atlas drawer; 10px for continent filters, journey presets, and camera tabs; 999px for metric pills and city badges, finished with 1px rgba(230, 194, 122, 0.24) champagne-gold hairlines. (token: `full`)

## Components
- 3D Illuminated Obsidian-Slate Earth & Atmospheric Fresnel Halo (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) framed generously across both 1440x900 desktop and 390x844 mobile so the complete illuminated planet and elevated arcs remain crisp and unobstructed.)
- Glowing Champagne-Gold Geodesic Flight Arcs, Aircraft Beacons & 3D City Raycasting (Anchored directly in 3D spherical coordinates (R=1.005 markers, R=1.02–1.46 geodesic arcs) with lightweight horizon-culled projected airport-code callouts layered cleanly above the canvas.)
- Top Wrapped Telemetry Header, Persona Badge & Audio Controls (Centered floating frosted glass bar at top (16px inset desktop, max-width 1380px; compact single-row 12px inset bar on 390px mobile displaying brand, distance KPI, and Sound toggle with zero horizontal overflow).)
- Floating Boarding-Pass Footprint Summary Card (Desktop: bottom-left floating card (`left: 20px, bottom: 92px`, width 304px) keeping the central 3D Earth completely clear. Mobile: accessible inside the 'Wrapped Pass' tab of the bottom sheet.)
- Bottom Journey Presets, 4 Director Cameras & WebM / 2x PNG Export Dock (Desktop: centered horizontal glass dock (`bottom: 20px`, max-width 1260px, 1px Champagne Gold hairline border). Mobile (<768px): compact bottom bar + smooth tabbed bottom drawer with zero horizontal scroll.)
- Route Atlas Studio Drawer, #wrapped= Share Persistence, Web Audio Sonar & Colophon (Non-blocking right-aligned frosted glass panel (`right: 20px, top: 88px, bottom: 92px`, width 368px) sliding smoothly in on demand so the default opening view showcases the full 3D planet cleanly.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (zero four-digit year numbers anywhere) or specific calendar month/day dates in titles, HUD badges, journey presets, boarding-pass stubs, #wrapped= payloads, exported 2x PNG postcards, or copy.
- Don't: Never mention or display any real commercial airlines, flight-tracking apps, aircraft manufacturers, airport authority marks, or travel brand logos anywhere in the scene, presets, or UI.
- Don't: Never load external map tile servers, external GeoJSON fetches, CDN scripts, Google Fonts links, stock photography, external MP3/WAV audio files, or any backend network calls — all 30 city coordinates, continental geometry, audio, and exports must run 100% offline.
- Don't: Never render a flat untextured monochrome sphere or garish blue-purple neon gradients; preserve the Deep Space Obsidian (#07090F), Obsidian Slate (#101522), Elevated Landmass Charcoal (#1C2436), Champagne Meridian Gold (#E6C27A), Amber Flight Beacon (#F29D4B), Horizon Sapphire Mist (#3B6B9C), and Alabaster Ivory (#F6F1E5) luxury cartographic palette.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, or leave any console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open on an empty route with zero arcs or block the opening viewport with a modal — frame one must immediately display the rotating illuminated 3D Earth woven with the pre-loaded 9-city six-continent champagne-gold flight arcs, moving aircraft beacons, and live wrapped metrics.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across UI or 3D components — centralize all HUD labels, journey presets, persona tier descriptions, camera names, and default variable values in src/content.ts.

## Motion
- Immediate luminous frame-one presentation: the sculpted obsidian-slate Earth rotates gently in space with warm golden night-city constellations, a sapphire-champagne Fresnel atmospheric limb glow, and a pre-loaded 9-city six-continent default itinerary already illuminating glowing champagne-gold geodesic arcs with gliding aircraft beacons and pulsing destination rings.
- Interactive geodesic draw-in and 3D raycast feedback: toggling any city either directly on the 3D globe or inside the Route Atlas smoothly eases the camera toward that hemisphere (optional focus glide), animates the newly forged champagne-gold great-circle arc sweeping from origin to destination over 650ms cubic-out, bursts a subtle golden beacon ripple on arrival, and increments all wrapped distance and Earth-circumference counters smoothly.
- Four Director Camera perspectives (World Orbit, Polar Meridian, Route Flythrough, and Postcard Frame; shortcuts 1–4) transition via 900ms damped spherical interpolation; Route Flythrough cinematically glides from hub to hub along the traveler's sequence while pointer drag orbits freely with smooth inertia.
- Respects prefers-reduced-motion by disabling continuous orbital auto-spin, snapping camera transitions cleanly, and holding aircraft beacons statically at arc midpoints.

## Imagery
100% code-drawn Three.js WebGL illuminated Earth built from high-resolution procedural 2048x1024 Canvas2D cartographic landmass polygons across all 6 inhabited continents (with coastlines, subtle relief shading, fine latitude/longitude graticules, and luminous golden urban night-light clusters), custom GLSL Fresnel atmospheric rim-glow shader, glowing champagne-gold cubic-Bezier geodesic flight tubes with moving aircraft light beacons and contrail particles, subtle deep-space starfield, bespoke inline SVG meridian emblem and persona crests, and crisp 2x HTML Canvas boarding-pass travel postcard generation — zero external images or tile APIs.

## Tone
Editorial nocturnal cartography, warm luxury aviation instrument craft, quiet obsidian and champagne-gold sophistication — tactile, legible, and celebratory without cartoonish clutter or generic neon glow.

---
— Prompt by VibeFather · https://vibefather.ai/t/travel-year-flight-globe-wrapped-map · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
