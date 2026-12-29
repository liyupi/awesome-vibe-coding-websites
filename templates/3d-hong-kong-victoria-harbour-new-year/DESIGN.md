---
name: "3D Hong Kong Victoria Harbour New Year"
rounded: "full"
colors:
  warm_obsidian_night: "#08090F"
  harbour_midnight_slate: "#101522"
  champagne_firework_gold: "#E8C47B"
  festive_vermilion: "#DC4238"
  amber_harbour_glow: "#F4A94F"
  jade_ferry_lantern: "#2AA882"
  warm_alabaster_ivory: "#F8F2E4"
  muted_mist_silver: "#A7A298"
typography:
  cinematic_masthead_wish_headlines_2x_poster_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_console_controls_wish_studio_inputs_mobile_drawer: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dynamic_midnight_countdown_skyscraper_led_numerals_lens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL harbour panorama with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass controls, keeping at least 68% of the central frame completely unobstructed so the twin skylines, giant LED countdown towers, gliding double-decker ferry, tiered golden waterfalls, and harbour reflections command full theatrical presence."
radius: "Architectural dark-luxury glass framing: 14px for floating Director Console docks and Skyline Wish Studio cards, 10px for pyromusical suite buttons and 4 camera mode selectors, 999px for countdown capsules and action pills, finished with crisp 1px rgba(232, 196, 123, 0.25) Champagne Gold hairlines."
---

# 3D Hong Kong Victoria Harbour New Year — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D Victoria Harbour twin-skyline New Year pyromusical light and fireworks showcase uniting thirty-two illuminated waterfront skyscrapers backed by a twinkling mountain ridge, synchronized giant skyscraper LED countdown facade walls accepting custom personal or corporate wishes, an animated heritage double-decker harbour ferry with an interactive bow-deck perspective, three-tier golden waterfall fireworks cascading over custom GLSL shimmering harbour wave reflections, sweeping rooftop searchlight beams, and interactive barge mortar bursts. Built as a modular Vite + React + TypeScript + Tailwind CSS + Three.js studio with single-file editable content in src/content.ts, four director camera modes (Kowloon Pier, Ferry Bow, Peak Overlook, Harbour Aerial), dynamic evergreen midnight countdown with 1-click Rehearse Midnight ten-second skyscraper-wall finale, #wish= URL sharing, zero-file procedural Web Audio pyromusical synth and firework crackles, real 60fps MediaRecorder WebM capture, 2x PNG keepsake poster export, and a crisp 390px mobile drawer.

- Audience: Luxury hospitality venues, waterfront event directors, creative agencies, corporate teams, and individuals sharing bespoke Victoria Harbour New Year greeting links or running a full-screen midnight countdown cinema.
- Tone: Cinematic Hong Kong harbourfront majesty, warm nocturnal obsidian and champagne-gold luxury, architectural precision, and grand pyromusical drama—refined, luminous, and atmospheric, never cartoonish or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Night** `#08090F` — Primary nocturnal harbour night sky, silhouetted mountain backdrop ridge, and deep cinematic outer vignette.
- **Harbour Midnight Slate** `#101522` — Frosted Director HUD glass surfaces, deep harbour water troughs, dark skyscraper structural mullions, and granite piers.
- **Champagne Firework Gold** `#E8C47B` — Tiered golden waterfall fireworks, skyscraper architectural crown lighting, LED facade numerals, active HUD pills, and 1px hairline borders.
- **Festive Vermilion** `#DC4238` — Celebratory chrysanthemum & peony shell bursts, skyscraper curtain-wall festive sweeps, Rehearse Midnight primary button accent, and live REC indicator.
- **Amber Harbour Glow** `#F4A94F` — Illuminated skyscraper window grids, heritage ferry deck cabin windows, promenade lantern globes, and trailing willow sparks.
- **Jade Ferry Lantern** `#2AA882` — Classic heritage double-decker harbour ferry lower-hull livery accent, subtle nautical channel buoy reflections, and jade harmonic suite accents.
- **Warm Alabaster Ivory** `#F8F2E4` — High-contrast WCAG AA HUD typography, crisp LED dot-matrix wish lettering, starlight willow tips, and ferry upper-deck trim.
- **Muted Mist Silver** `#A7A298` — Secondary focal-length telemetry, camera mode hints, audio status captions, and understated colophon typography.

## Typography
- **Cinematic Masthead, Wish Headlines & 2x Poster Display** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Director Console Controls, Wish Studio Inputs & Mobile Drawer** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Dynamic Midnight Countdown, Skyscraper LED Numerals & Lens Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL harbour panorama with 20px desktop / 12px mobile safe-area inset margins for floating frosted glass controls, keeping at least 68% of the central frame completely unobstructed so the twin skylines, giant LED countdown towers, gliding double-decker ferry, tiered golden waterfalls, and harbour reflections command full theatrical presence.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL Victoria Harbour nocturnal cinema: 32+ architectural skyscrapers across both shores with faceted diagonals, tiered setback spires, procedural Canvas2D glowing window grids, and synchronized dynamic Canvas2D LED countdown & wish facade walls; terraced twinkling mountain backdrop with summit pavilion silhouette; detailed heritage double-decker harbour ferry with Jade Green lower hull, Alabaster upper deck, glowing amber cabin windows, brass bow railing, and animated wake; 7 floating firework barges; custom GLSL multi-octave shimmering harbour wave & dynamic flash reflection shader; volumetric rooftop searchlight beams; and GPU-accelerated three-tier golden waterfall & multi-shell aerial pyrotechnics.

## Shapes
- Border radius: Architectural dark-luxury glass framing: 14px for floating Director Console docks and Skyline Wish Studio cards, 10px for pyromusical suite buttons and 4 camera mode selectors, 999px for countdown capsules and action pills, finished with crisp 1px rgba(232, 196, 123, 0.25) Champagne Gold hairlines. (token: `full`)

## Components
- 3D Victoria Harbour Twin-Skyline & Synchronized LED Countdown Facade Walls (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) framed so the twin waterfront skylines span horizontally across the mid-horizon, crowned by towering aerial fireworks above and mirrored cleanly across the lower 42% shimmering harbour waters on both 1440x900 desktop and 390x844 mobile.)
- Heritage Double-Decker Harbour Ferry, Tiered Golden Waterfalls & Pyromusical Fireworks (Mid-foreground harbour channel hosting the gliding double-decker ferry and tiered waterfall curtains between the Kowloon pier foreground and the towering island skyline behind.)
- Custom GLSL Shimmering Harbour Waves & Four Director Camera Modes (Expansive mirrored harbour foreground framing the twin skylines from shore, sea, mountain peak, and sky perspectives with clean negative space for floating HUD elements.)
- Top Cinema Header, Dynamic Midnight Countdown & Rehearse Midnight Trigger (Centered floating frosted glass bar at top (16px inset desktop, max-width 1380px; compact single-row 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Pyromusical Director Console, 4 Camera Switcher & Offline Export Dock (Desktop: centered horizontal glass dock (bottom 20px, max-width 1280px, 1px Champagne Gold border). Mobile (<768px): compact floating bottom bar + smooth bottom drawer capped at 74dvh.)
- Skyline LED Wish Studio, Procedural Web Audio Pyromusical & Colophon (Non-blocking right-aligned glass panel resting above the bottom dock on desktop; quiet colophon fixed bottom-left on desktop and inside the mobile drawer footer.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded four-digit calendar years or specific calendar month/day strings anywhere in titles, skyscraper LED facades, UI labels, wish presets, countdown badges, or exported 2x PNG posters; always compute the next midnight New Year dynamically via new Date().
- Don't: Never include any real commercial bank names, corporate tower trademarks, trademarked ferry company names, tourism board marks, or real brand logos anywhere in the 3D skyline, ferry hull, or HUD.
- Don't: Never use flat untextured primitive boxes or garish neon-rainbow cartoon fireworks; uphold the Warm Obsidian (#08090F), Harbour Midnight Slate (#101522), Champagne Firework Gold (#E8C47B), Festive Vermilion (#DC4238), Amber Harbour Glow (#F4A94F), Jade Ferry Lantern (#2AA882), and Warm Alabaster Ivory (#F8F2E4) nocturnal luxury cinema palette.
- Don't: Never load external CDN scripts, Google Fonts links, external MP3/WAV audio files, stock photos, or any backend/API network calls.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, set failIfMajorPerformanceCaveat: true, or leave any console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open on a dark empty viewport waiting for user clicks or cover the opening frame with a modal or open drawer — frame one must immediately gleam with illuminated twin skylines, active LED countdown/wish facades, sweeping rooftop lasers, the gliding double-decker ferry, three-tier golden waterfalls, active aerial fireworks, and shimmering harbour wave reflections.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable copy across UI or 3D scene components — centralize all HUD strings, pyromusical suite metadata, camera names, wish presets, and variable defaults in a single src/content.ts file.

## Motion
- Luminous Frame-One Opening: on the very first frame (zero splash screen or dark wait), thirty-two twin-shore skyscrapers glow with warm procedural window grids and crisp synchronized LED wish/countdown facades, rooftop laser cones sweep gently through warm obsidian mist, the heritage double-decker ferry glides smoothly across shimmering harbour waves, three-tier golden waterfalls pour luminous sparks toward the tide, and aerial Champagne Gold & Festive Vermilion fireworks are already mid-bloom.
- Synchronized 10-Second Rehearse Midnight Climax: pressing 'Rehearse Midnight' locks the giant waterfront skyscraper LED facades onto bold synchronized numerals counting down from 10 to 1 in lockstep with converging rooftop searchlights and rising Web Audio harmonic pulses, detonating at zero into a dazzling full-skyline 'HAPPY NEW YEAR' facade illumination, double-density three-tier Golden Waterfall cascade, and synchronized seven-barge brocade crown & chrysanthemum barrage.
- Interactive Pyromusical Choreography & Tap-to-Launch: switching between four pyromusical suites ('Harbour Champagne', 'Vermilion Symphony', 'Jade & Gold Tide', 'Midnight Grand Finale'), cycling tempo ('Stately' / 'Pyromusical' / 'Crescendo'), firing an instant 'Waterfall & Volley' burst, or clicking/tapping anywhere in the open harbour sky launches live mortar shells from the floating harbour barges that burst at the tapped 3D sky point and flash dynamically across the GLSL harbour waves.
- Four Director Camera Modes (Kowloon Pier, Ferry Bow, Peak Overlook, Harbour Aerial; keys 1–4) transition smoothly via 950ms damped cubic interpolation; Ferry Bow attaches seamlessly to the upper bow deck of the gliding double-decker ferry with gentle nautical wave bobbing, while drag-orbit allows subtle cinematic framing adjustments; gracefully honors prefers-reduced-motion.

## Imagery
100% code-drawn Three.js WebGL Victoria Harbour nocturnal cinema: 32+ architectural skyscrapers across both shores with faceted diagonals, tiered setback spires, procedural Canvas2D glowing window grids, and synchronized dynamic Canvas2D LED countdown & wish facade walls; terraced twinkling mountain backdrop with summit pavilion silhouette; detailed heritage double-decker harbour ferry with Jade Green lower hull, Alabaster upper deck, glowing amber cabin windows, brass bow railing, and animated wake; 7 floating firework barges; custom GLSL multi-octave shimmering harbour wave & dynamic flash reflection shader; volumetric rooftop searchlight beams; and GPU-accelerated three-tier golden waterfall & multi-shell aerial pyrotechnics.

## Tone
Cinematic Hong Kong harbourfront majesty, warm nocturnal obsidian and champagne-gold luxury, architectural precision, and grand pyromusical drama—refined, luminous, and atmospheric, never cartoonish or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-hong-kong-victoria-harbour-new-year · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
