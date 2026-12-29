---
name: "3D Shanghai-Bund New Year Drone Cinema"
rounded: "full"
colors:
  warm_obsidian_sky: "#070911"
  twilight_slate_glass: "#111626"
  champagne_gold: "#F2CF7E"
  festive_vermilion: "#D9383A"
  amber_candlelight: "#F5A142"
  silk_ivory: "#F6EFE2"
  river_mist_silver: "#A9B4C7"
  hairline_gilt_border: "#2A3248"
typography:
  display_serif_for_brand_masthead_celebration_toast_titles_and_keepsake_poster_headline: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_sans_for_controls_studio_drawer_forms_pills_and_keepsake_wish_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_midnight_countdown_drone_telemetry_count_and_export_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh 3D viewport canvas with 16px outer HUD margin on desktop (12px on 390px mobile), 52px top bar height, 360px collapsible right studio drawer, and minimum 44px touch targets on mobile controls."
radius: "12px subtle architectural rounding on HUD glass cards and drawer containers, 9999px refined capsules on formation/camera selector pills, and 8px on text inputs and export action buttons."
---

# 3D Shanghai-Bund New Year Drone Cinema — Design System

## Overview
Build a cinema-grade, luxury editorial Three.js 3D riverfront twin-skyline 500-drone New Year light show cinema and keepsake studio ('[BRAND]') set along '[RIVER_DISTRICT]', displaying custom glowing 3D drone sky text '[SKY_GREETING]' dedicated by '[SENDER_NAME]' with keepsake wish '[WISH_NOTE]'. Designed in a Warm Obsidian night sky, Champagne Gold architectural uplighting, Festive Vermilion silk glow, and Amber Candlelight palette (zero cheap cartoon visuals), architect a clean multi-module TypeScript project with 18+ focused source files and centralized copy in `src/content.ts`: (1) **Twin Illuminated Riverfront Skylines & Shimmering River** — on the historic west bank, neoclassical granite-and-limestone facades with arched warm-lit window rows, Corinthian pilasters, Mansard cupolas, a heritage gilt-dial clock tower (timeless face, zero calendar year), stepped granite embankment, and glowing brass globe streetlamps; across the dark shimmering river channel (custom GLSL animated water wave reflection shader), an original futuristic east-bank skyline of sculptural stepped lantern-ribbed spires, twisting luminous ribbon towers with flowing golden-crimson facade light waves, and twin sky-bridge towers (zero real corporate logos or trademarks), joined by 5 gliding illuminated river cruise boats leaving golden water wakes; (2) **500-Drone Instanced 3D Luminous Swarm & Dynamic 3D Voxel Text** — 500 individually illuminated instanced 3D drones with additive optical halos, phase-staggered swarm swirls, and critically-damped spring morphing across 5 iconic New Year formations: `Countdown` (live dynamic digits or 10-second Rehearse Midnight sequence), `Phoenix` (sweeping 3D soaring phoenix with animated wingbeat and amber tail feathers), `Lantern` (rotating volumetric palace lantern with crimson core and swaying gold tassel), `Blossom` (radial 3D golden-vermilion peony firework burst), and `Sky Text` (procedural bitmap-to-3D-voxel sampler spelling any user-typed message up to 16 characters live across the night sky); (3) **Timeless Dynamic Midnight Countdown & One-Click Rehearse Midnight Climax** — computes remaining `DD : HH : MM : SS` dynamically via `new Date()` to the upcoming local midnight New Year transition without ever printing any calendar year or specific date; pressing `Rehearse Midnight` runs an exhilarating 10-second 3D sky countdown (`10` down to `00`) erupting at zero into sweeping sky searchlights, willow spark cascades, tower light surges, custom `[SKY_GREETING]` formation reveal, and a deep resonant bronze gong; (4) **4 Director Camera Rigs, Automated Showreel & 3 Lighting Moods** — `Promenade Hero` (default unobstructed establishing vista), `River Cruise POV`, `Drone Flock Orbit`, and `Skyline Aerial`, plus orbit drag/zoom override, 20-second automated cinema reel, and 3 atmosphere presets (`Imperial Gold`, `Crimson Lantern`, `Moonlit Jade`); (5) **Procedural Web Audio Synthesizer, `#wish=` URL Hash Sharing & Offline 60fps WebM + 2x PNG Poster Export** — zero external audio files (synthesizes pentatonic orchestral pad swell, crystalline morph chimes, gentle river ambience, countdown timpani pulse, and layered midnight bronze gong with instant mute toggle), compact `#wish=` hash serialization that restores a friend's custom sky message and dedication ribbon on load, crisp 2x high-DPI framed PNG keepsake poster download, and real offline 60fps `MediaRecorder` `.webm` cinema recording.

- Audience: Creative directors, holiday event hosts, digital storytellers, hospitality brands, and friends sending memorable interactive 3D New Year greetings.
- Tone: Architectural nocturnal luxury: poised, luminous, ceremonial, and cinematic — obsidian twilight stillness warmed by champagne gold, vermilion silk, and resonant bronze chimes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Sky** `#070911` — Primary nocturnal sky canvas, deep river background, and base viewport ground.
- **Twilight Slate Glass** `#111626` — Translucent frosted HUD panels, studio drawer surface, and bottom dock pill backdrop.
- **Champagne Gold** `#F2CF7E` — Primary luminous brand accent, drone core brilliance, architectural uplighting, and active states.
- **Festive Vermilion** `#D9383A` — Secondary celebratory highlight for lantern silk glow, phoenix plumage, and Rehearse Midnight CTA glow.
- **Amber Candlelight** `#F5A142` — Warm promenade streetlamps, historic window glow, riverboat reflections, and firework embers.
- **Silk Ivory** `#F6EFE2` — Primary high-contrast readable typography for headings, countdown digits, and active controls.
- **River Mist Silver** `#A9B4C7` — Secondary labels, camera telemetry metadata, and inactive HUD controls at WCAG AA contrast.
- **Hairline Gilt Border** `#2A3248` — Crisp 1px borders framing HUD glass controls, studio drawer sections, and input fields.

## Typography
- **Display serif for brand masthead, celebration toast titles, and keepsake poster headline** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Interface sans for controls, studio drawer forms, pills, and keepsake wish notes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular monospace for dynamic midnight countdown, drone telemetry count, and export timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh 3D viewport canvas with 16px outer HUD margin on desktop (12px on 390px mobile), 52px top bar height, 360px collapsible right studio drawer, and minimum 44px touch targets on mobile controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js architectural geometry, custom GLSL river & skyscraper light shaders, procedural canvas radial glow sprites, instanced 500-drone swarm optics, and SVG icons — zero external images or video files.

## Shapes
- Border radius: 12px subtle architectural rounding on HUD glass cards and drawer containers, 9999px refined capsules on formation/camera selector pills, and 8px on text inputs and export action buttons. (token: `full`)

## Components
- Cinema Masthead & Live Countdown Bar (Fixed 52px translucent Warm Obsidian glass bar (`rgba(17, 22, 38, 0.72)` with `backdrop-filter: blur(14px)` and 1px hairline gilt border) floating 12px–16px inset from top edges without blocking the upper sky formation.)
- Full-Bleed 3D Twin-Skyline & 500-Drone Riverfront Stage (Edge-to-edge full viewport canvas occupying 100% of screen area with unobtrusive subtle bottom-left telemetry pill (`500 DRONES · 4K OPTICS` and current active formation name) kept clear of focal architecture.)
- Formation Choreography & Rehearse Midnight Dock (Centered floating translucent glass capsule anchored 16px above the bottom edge on desktop; adapts on 390px mobile into a clean full-width docked control tray with horizontal scrollable pills and prominent `Rehearse Midnight` CTA without overflow.)
- Wish Customization, Share Link & Export Studio Drawer (360px floating frosted Warm Obsidian panel on desktop right edge (`top: 76px; bottom: 84px`), scrollable interior with clear uppercase section labels and hairline dividers; transitions to a 72dvh swipe-friendly bottom sheet drawer on viewports under 768px.)
- Shared Wish Dedication Ribbon Overlay (Centered max-w-md frosted Warm Obsidian card with thin `#F2CF7E` top accent hairline and dismiss close button, never obstructing the central drone constellation.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year or specific calendar month/day date stamps anywhere in the UI, 3D clock tower, skyscraper facades, drone formations, default copy, share ribbons, or exported PNG/WebM outputs; compute the live countdown dynamically via new Date() to the next midnight New Year transition.
- Don't: Never place real commercial bank, hotel, skyscraper, or corporate logos, rooftop brand signs, or recognizable trademarked building branding anywhere on either riverfront skyline.
- Don't: Never use external CDN URLs for fonts, scripts, icons, shaders, audio files, or textures; bundle every dependency locally in dist/ and synthesize all sound effects purely with the Web Audio API.
- Don't: Never start Web Audio playback before an explicit user gesture; provide an immediately visible mute/unmute toggle in the top bar.
- Don't: Never use <a href='./'> or <a href='.'> for brand reset or navigation buttons; use <button type='button'> or href='#top' so static object-storage hosting never triggers bare-directory 404 errors.
- Don't: Never open the Studio Drawer by default on initial load; keep the first impression full-bleed, unobstructed, and cinema-framed across both 1440x900 desktop and 390x844 mobile with zero horizontal overflow.
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer, cap renderer pixelRatio to Math.min(window.devicePixelRatio, 1.5), and keep glow/shader passes lightweight so both live interaction and headless screenshot capture stay crisp and fast.
- Don't: Never ship source maps, backend endpoints, external analytics, or cartoon clip-art fireworks; maintain Warm Obsidian, Champagne Gold, and Festive Vermilion luxury architectural taste throughout.
- Don't: Never mention VibeFather anywhere in the UI copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Critically-damped 3D spring morphing (1.8s–2.4s choreographed swirl with phase stagger) whenever the 500 drones transition between Countdown, Phoenix, Lantern, Blossom, and custom 3D Sky Text formations.
- Smooth cubic-bezier camera transitions (1.4s duration) across the 4 Director Camera Rigs with gentle cinema handheld drift and user OrbitControls override.
- Animated GLSL water ripple reflection shader with dynamic Fresnel sky reflection and warm riverboat wakes cruising continuously along spline channels.
- 10-second Rehearse Midnight sequence synchronized to 3D drone numerals, pulsing countdown ring, sweeping golden searchlights, cascading spark emitters, and tower light-wave ripples.
- Honor prefers-reduced-motion by damping camera drift, reducing particle swirl velocity, and switching UI panels with crisp opacity fades.

## Imagery
100% procedural WebGL Three.js architectural geometry, custom GLSL river & skyscraper light shaders, procedural canvas radial glow sprites, instanced 500-drone swarm optics, and SVG icons — zero external images or video files.

## Tone
Architectural nocturnal luxury: poised, luminous, ceremonial, and cinematic — obsidian twilight stillness warmed by champagne gold, vermilion silk, and resonant bronze chimes.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-shanghai-bund-new-year-drone-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
