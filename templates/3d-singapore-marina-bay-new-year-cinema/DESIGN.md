---
name: "3D Singapore Marina Bay New Year Cinema"
rounded: "full"
colors:
  warm_obsidian_bay_night: "#070910"
  bayfront_midnight_slate: "#0E1422"
  champagne_firework_gold: "#EBC67D"
  festive_vermilion: "#DE443B"
  holographic_aqua_laser: "#4AE3D6"
  amber_lantern_pearl: "#F5B15A"
  warm_alabaster_ivory: "#F8F3E6"
  muted_mist_silver: "#A4AAB8"
typography:
  cinematic_masthead_holographic_wish_headlines_2x_poster_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_controls_wish_sphere_studio_inputs_mobile_drawer: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dynamic_midnight_countdown_water_curtain_numerals_lens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL bayfront cinema with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass controls, keeping at least 68% of the central bay panorama open so the three-tower cantilevered sky-garden, floating luminous wish spheres, holographic water curtain, sweeping lasers, and bay reflections breathe effortlessly."
radius: "Sleek futuristic-luxury glass framing: 14px for floating Director Console docks and Wish Sphere Studio sheets, 10px for light-show suite buttons and 4 camera mode tabs, 999px for countdown capsules and release pills, finished with crisp 1px rgba(235, 198, 125, 0.25) Champagne Gold hairlines."
---

# 3D Singapore Marina Bay New Year Cinema — Design System

## Overview
A cinema-grade, futuristic-luxury full-viewport Three.js 3D Marina Bay New Year waterfront laser-fountain and pyrotechnic showcase uniting a monumental three-tower cantilevered sky-garden skyline, sculpted lotus waterfront pavilion, illuminated double-helix pedestrian bridge, twenty-eight glowing translucent floating wish spheres drifting across custom GLSL bay mirror reflections, choreographed volumetric laser cones, an animated holographic water-curtain midnight countdown rising from bay fountains, and synchronized sky-garden rooftop fireworks bursts. Built as a clean modular Vite + React + TypeScript + Tailwind CSS + Three.js studio with single-file editable copy in src/content.ts, four director camera modes (Bay Promenade, Wish-Sphere Drift, Sky-Garden Deck, Bayfront Aerial), dynamic evergreen midnight countdown with 1-click Rehearse Midnight laser-fountain crescendo, interactive custom wish-sphere release, #wish= URL sharing, procedural Web Audio ambient synth and celebratory crescendo, real 60fps MediaRecorder WebM capture, crisp 2x PNG keepsake poster export, and a streamlined 390px mobile drawer.

- Audience: Futuristic hospitality destinations, luxury event producers, creative studios, corporate hosts, and individuals sending bespoke Marina Bay floating-sphere New Year greeting links or displaying a full-screen midnight countdown cinema.
- Tone: Futuristic tropical bayfront cinema, warm obsidian and champagne-gold nocturnal luxury accented by crisp aqua holographic light—architectural, poetic, and luminous, never cartoonish or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Bay Night** `#070910` — Primary nocturnal tropical sky dome, distant skyline silhouette backdrop, and cinematic vignette.
- **Bayfront Midnight Slate** `#0E1422` — Frosted Director HUD glass surfaces, sleek architectural tower mullions, and deep mirrored bay troughs.
- **Champagne Firework Gold** `#EBC67D` — Sky-garden rooftop fireworks bursts, cantilevered sky-deck illumination, floating wish sphere halos, active HUD pills, and 1px hairline borders.
- **Festive Vermilion** `#DE443B` — Celebratory peony & crown rooftop bursts, festive laser sweeps, Rehearse Midnight button accent, and live REC indicator.
- **Holographic Aqua Laser** `#4AE3D6` — Choreographed volumetric sky-garden laser cones, holographic water-curtain countdown mist numerals, and helix bridge light ribs.
- **Amber Lantern Pearl** `#F5B15A` — Warm glowing translucent wish-sphere cores, tri-tower hotel terrace window matrices, and lotus waterfront pavilion uplights.
- **Warm Alabaster Ivory** `#F8F3E6` — High-contrast WCAG AA HUD typography, crisp floating-sphere blessing lettering, and luminous fountain mist highlights.
- **Muted Mist Silver** `#A4AAB8` — Secondary lens telemetry, floating sphere count indicators, and understated colophon copy.

## Typography
- **Cinematic Masthead, Holographic Wish Headlines & 2x Poster Display** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Director Console Controls, Wish Sphere Studio Inputs & Mobile Drawer** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Dynamic Midnight Countdown, Water-Curtain Numerals & Lens Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL bayfront cinema with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass controls, keeping at least 68% of the central bay panorama open so the three-tower cantilevered sky-garden, floating luminous wish spheres, holographic water curtain, sweeping lasers, and bay reflections breathe effortlessly.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL futuristic tropical bayfront cinema: monumental three-tower flared architectural complex crowned by a curved cantilevered sky-garden deck with glowing garden silhouettes and infinity rim; sculpted ten-petal lotus waterfront pavilion; illuminated double-helix pedestrian bridge; crescent of 18+ sleek illuminated glass bayfront skyscrapers; 28+ translucent floating wish spheres with glowing inner cores, Canvas2D visitor blessing medallions, and expanding water rings; custom GLSL animated fountain jets and holographic water-curtain mist projection; 16 additive volumetric laser cones; GPU sky-garden rooftop fireworks; and custom GLSL mirror-bay water reflections.

## Shapes
- Border radius: Sleek futuristic-luxury glass framing: 14px for floating Director Console docks and Wish Sphere Studio sheets, 10px for light-show suite buttons and 4 camera mode tabs, 999px for countdown capsules and release pills, finished with crisp 1px rgba(235, 198, 125, 0.25) Champagne Gold hairlines. (token: `full`)

## Components
- 3D Three-Tower Cantilevered Sky-Garden Skyline & Waterfront Landmarks (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) placing the iconic three-tower cantilevered sky-garden majestically across the upper-center horizon, framed by the lotus pavilion and helix bridge with sweeping mirrored bay reflections below across both 1440x900 desktop and 390x844 mobile.)
- Luminous Translucent Floating Wish Spheres Drifting Across the Bay (Lower-mid bay water channel populated with gracefully spaced drifting spheres creating rich foreground depth without ever cluttering the central skyline or HUD.)
- Choreographed Laser Cones, Holographic Water-Curtain Countdown & Rooftop Bursts (Central waterfront fountain plane uniting the foreground floating wish spheres with the towering sky-garden fireworks canopy and volumetric laser beams above.)
- Top Cinema Header, Dynamic Midnight Countdown & Rehearse Midnight Trigger (Centered floating frosted glass bar at top (16px inset desktop, max-width 1380px; sleek compact single-row 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Laser-Fountain Director Console, 4 Camera Modes & Offline Export Dock (Desktop: centered horizontal glass dock (bottom 20px, max-width 1280px, 1px Champagne Gold hairline). Mobile (<768px): compact floating action bar + smooth bottom drawer capped at 74dvh.)
- Wish Sphere Studio, Procedural Web Audio Synth & Colophon (Non-blocking right-aligned glass sheet above the bottom dock on desktop; discreet colophon fixed bottom-left on desktop and tucked cleanly into the mobile drawer footer.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded four-digit calendar years or specific calendar month/day strings anywhere in titles, holographic water curtains, floating wish spheres, UI chrome, wish presets, or exported 2x PNG posters; always calculate the next midnight New Year dynamically via new Date().
- Don't: Never include any real commercial hotel, resort, casino, museum, or tourism-board trademarks or corporate logos anywhere in the 3D skyline, promenade, or HUD.
- Don't: Never use flat untextured primitive blocks or garish neon-rainbow slop; uphold the Warm Obsidian (#070910), Bayfront Midnight Slate (#0E1422), Champagne Firework Gold (#EBC67D), Festive Vermilion (#DE443B), Holographic Aqua Laser (#4AE3D6), Amber Lantern Pearl (#F5B15A), and Warm Alabaster Ivory (#F8F3E6) futuristic-luxury cinema palette.
- Don't: Never load external CDN scripts, Google Fonts links, external MP3/WAV audio files, stock photos, or any backend/API network calls.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, set failIfMajorPerformanceCaveat: true, or leave any console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open on a dark empty viewport waiting for interaction or cover frame one with a modal or open drawer — frame one must immediately glow with the three-tower cantilevered sky-garden, sweeping laser cones, luminous holographic water-curtain countdown, drifting floating wish spheres, active rooftop fireworks, and mirror-bay reflections.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable text across UI or 3D scene components — centralize all HUD labels, light-show suites, camera names, floating sphere blessings, wish presets, and variable defaults in a single src/content.ts file.

## Motion
- Luminous Frame-One Opening: on frame one (zero loading splash or blank screen), the iconic three-tower cantilevered sky-garden glows above the bay flanked by the sculpted lotus pavilion and illuminated helix bridge, sixteen volumetric laser cones sweep gracefully through warm obsidian haze, an arched bay fountain mist curtain projects the live holographic countdown and greeting, twenty-eight translucent floating wish spheres drift gently with pulsing water rings, and synchronized Champagne Gold & Festive Vermilion fireworks bloom above the sky-garden deck.
- Synchronized 10-Second Rehearse Midnight Laser-Fountain Crescendo: pressing 'Rehearse Midnight' locks the holographic water curtain onto glowing sculpted numerals counting from 10 down to 1 while all sixteen laser cones converge into a cathedral dome above the bay and Web Audio ambient synth builds into a celebratory crescendo, culminating at zero in a sweeping full-deck sky-garden rooftop fireworks fan barrage, luminous 'HAPPY NEW YEAR' water-curtain burst, and a golden light ripple surging across every floating wish sphere on the bay.
- Interactive Wish Sphere Release & Tap-to-Launch: visitors can release new glowing custom wish spheres directly onto the bay surface (floating outward with expanding luminous water ripples and crystalline chime), switch between four choreographed suites ('Champagne Solstice', 'Aqua Laser Mirage', 'Vermilion Lotus Gala', 'Grand Sky-Garden Finale'), cycle tempo ('Serene' / 'Symphony' / 'Crescendo'), or click/tap anywhere in the night sky to launch a synchronized sky-garden rooftop firework bursting at that exact 3D sky point.
- Four Director Camera Modes (Bay Promenade, Wish-Sphere Drift, Sky-Garden Deck, Bayfront Aerial; keys 1–4) glide via 950ms damped cubic interpolation with gentle water-skimming float in Wish-Sphere Drift and graceful orbit drag across every angle; cleanly honors prefers-reduced-motion.

## Imagery
100% code-drawn Three.js WebGL futuristic tropical bayfront cinema: monumental three-tower flared architectural complex crowned by a curved cantilevered sky-garden deck with glowing garden silhouettes and infinity rim; sculpted ten-petal lotus waterfront pavilion; illuminated double-helix pedestrian bridge; crescent of 18+ sleek illuminated glass bayfront skyscrapers; 28+ translucent floating wish spheres with glowing inner cores, Canvas2D visitor blessing medallions, and expanding water rings; custom GLSL animated fountain jets and holographic water-curtain mist projection; 16 additive volumetric laser cones; GPU sky-garden rooftop fireworks; and custom GLSL mirror-bay water reflections.

## Tone
Futuristic tropical bayfront cinema, warm obsidian and champagne-gold nocturnal luxury accented by crisp aqua holographic light—architectural, poetic, and luminous, never cartoonish or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-singapore-marina-bay-new-year-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
