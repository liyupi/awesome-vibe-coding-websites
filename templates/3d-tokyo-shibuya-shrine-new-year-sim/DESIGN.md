---
name: "3D Tokyo Shibuya Shrine New-Year Sim"
rounded: "full"
colors:
  warm_obsidian: "#0A090E"
  lacquer_shadow: "#14111A"
  champagne_firework_gold: "#E6C27A"
  festive_vermilion: "#D94136"
  amber_lanternlight: "#F3A953"
  warm_washi_ivory: "#F7F1E3"
  muted_stone_ash: "#A89F91"
typography:
  ceremonial_display_billboard_headlines: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  director_hud_fortunes_editorial_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_108_chime_counter_lens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL canvas with 20px desktop / 12px mobile safe-area inset margins for floating frosted lacquer HUD docks, keeping the central 68% viewport horizon (torii gate, bronze bell pavilion, amber lanterns, or curved neon crossing billboards) completely open and unobstructed."
radius: "Disciplined architectural glass geometry: 14px for floating Director Console docks, Wish Studio panels, and Omikuji drawers; 10px for world switcher, camera tabs, and ritual buttons; 999px for countdown capsules and 108-chime badges; accented with crisp 1px rgba(230, 194, 122, 0.24) borders."
---

# 3D Tokyo Shibuya Shrine New-Year Sim — Design System

## Overview
A cinema-grade, full-viewport Three.js 3D dual-world Tokyo New Year celebration combining two seamlessly connected nocturnal worlds: (1) an amber-lantern vermilion torii hillside shrine courtyard featuring a patinated cast-bronze temple bell struck by a physics-driven swinging wooden beam counting up to 108 midnight chimes plus an interactive wooden fortune-stick shaker drawing illustrated washi paper blessing slips, and (2) a one-click torii portal transition into a bustling rain-slick neon Tokyo crossing plaza with curved skyscraper LED billboards displaying live customizable personal or company greetings, crossing pedestrian light trails, and midnight aerial fireworks. Includes 4 director camera modes, dynamic next-midnight countdown computed from the local clock with 1-click Rehearse Midnight, procedural Web Audio harmonics, #wish= URL sharing, offline 60fps WebM recording, crisp 2x PNG keepsake posters, and clean 390px mobile drawer controls.

- Audience: Creative studios, hospitality and cultural brands, event directors, and individuals sharing personalized interactive Tokyo New Year greeting links or running a live midnight countdown display.
- Tone: Atmospheric Tokyo cinema, reverent warm amber serenity paired with electric nocturnal crossing splendor — refined, tactile, and evocative, never cartoonish or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian** `#0A090E` — Primary nocturnal sky canvas, silhouetted cedar horizon, and deep atmospheric depth fog.
- **Lacquer Shadow** `#14111A` — Frosted Director HUD panels, shrine timber eaves shadow, and rain-slick crossing asphalt base.
- **Champagne Firework Gold** `#E6C27A` — Midnight aerial willow bursts, cast-bronze bell rim sheen, fortune-slip gold leaf crest, active control indicators, and 1px hairline HUD borders.
- **Festive Vermilion** `#D94136` — Monumental shrine torii gates, lacquer pavilion columns, Rehearse Midnight button, omikuji wax seal stamp, and signature vertical neon banners.
- **Amber Lanternlight** `#F3A953` — Glowing chochin paper lanterns swaying along stone steps, glowing incense cauldron embers, stone lantern chambers, and warm crossing streetlamp reflections.
- **Warm Washi Ivory** `#F7F1E3` — High-contrast WCAG AA HUD typography, illustrated fortune-slip paper, drifting winter snowflakes, and skyscraper LED wish headlines.
- **Muted Stone Ash** `#A89F91` — Secondary camera focal telemetry, chime progress captions, and quiet footer metadata.

## Typography
- **Ceremonial Display & Billboard Headlines** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Director HUD, Fortunes & Editorial Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown, 108 Chime Counter & Lens Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL canvas with 20px desktop / 12px mobile safe-area inset margins for floating frosted lacquer HUD docks, keeping the central 68% viewport horizon (torii gate, bronze bell pavilion, amber lanterns, or curved neon crossing billboards) completely open and unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL architecture and procedural visuals: curved vermilion torii archways with shimenawa rope, tiled timber bell pavilion, cast-bronze temple bell with ornamental bosses and swinging wooden beam, swaying glowing chochin paper lanterns, mossy stone ishidoro lamps, silhouetted cedar pines, custom GLSL wet stone and rain-slick neon asphalt reflection shaders, curved multi-tower glass skyscrapers with live Canvas2D LED greeting billboards, animated pedestrian light-ribbon streams, volumetric fireworks and snow particles, and code-illustrated washi paper omikuji fortune slips.

## Shapes
- Border radius: Disciplined architectural glass geometry: 14px for floating Director Console docks, Wish Studio panels, and Omikuji drawers; 10px for world switcher, camera tabs, and ritual buttons; 999px for countdown capsules and 108-chime badges; accented with crisp 1px rgba(230, 194, 122, 0.24) borders. (token: `full`)

## Components
- World 1 — Nocturnal Vermilion Torii Shrine & 108-Chime Bronze Bell Pavilion (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) behind lightweight pointer-events-none HUD layers. Default framing balances the monumental vermilion Torii gate on the left-foreground leading the eye straight to the glowing amber Bell Pavilion at center-right, framed by silhouetted winter cedars and falling luminous snow across both 1440x900 desktop and 390x844 mobile.)
- World 2 — One-Click Portal to Rain-Slick Shibuya Neon Countdown Crossing (Full-bleed 3D urban amphitheater placing the hero curved skyscraper LED billboard cleanly in the upper-center golden zone above the shimmering diagonal crosswalk, unobstructed by top or bottom HUD glass bars on desktop and mobile.)
- Interactive Wooden Omikuji Fortune-Stick Shaker & Illustrated Blessing Slips (Centered non-cramped floating frosted lacquer sheet (max-width 460px desktop, responsive sheet on 390px mobile) with generous breathing room, crisp close button, and >=44px tap targets.)
- Top Cinema Header, Dual-World Portal Switch & Live Dynamic Countdown (Centered floating frosted glass bar at top (16px inset desktop, max-width 1380px; streamlined compact 12px inset bar on 390px mobile with zero horizontal overflow).)
- Bottom Director Console, 4 Camera Modes & Export Dock (Desktop / Mobile Drawer) (Desktop: centered horizontal glass dock (bottom 20px, max-width 1220px, 1px Champagne Gold hairline border). Mobile (<768px): compact floating bottom bar + smooth bottom drawer capped at 74dvh with zero horizontal scroll.)
- Wish Studio, Layered Procedural Web Audio & Colophon (Non-blocking floating right-aligned glass card above the bottom console on desktop; subtle bottom-left colophon on desktop and inside the mobile drawer footer.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, UI, skyscraper billboards, shrine plaques, fortune slips, wish presets, posters, or copy; always calculate the next midnight New Year dynamically via new Date().
- Don't: Never place any real commercial brands, corporate logos, real Shibuya storefronts, real station trademarks, or recognizable product billboards anywhere in the crossing skyline or HUD; use only 100% fictional invented names from src/content.ts.
- Don't: Never rely on flat unlit cartoon boxes or oversaturated garish neon clutter; preserve the cinematic Warm Obsidian (#0A090E), Lacquer Shadow (#14111A), Champagne Firework Gold (#E6C27A), Festive Vermilion (#D94136), Amber Lanternlight (#F3A953), and Warm Washi Ivory (#F7F1E3) palette with rich wet-surface reflections and controlled bloom.
- Don't: Never load external CDN scripts, Google Fonts links, external MP3/WAV audio files, stock photos, or any network/backend API requests.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, or leave any console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open on a dark empty screen or block the initial viewport with a splash modal — frame one must immediately render the warmly lit amber-lantern shrine courtyard, vermilion torii gate, drifting winter snow, and patinated bronze temple bell ready to strike.
- Don't: Never autoplay Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable text across UI or scene components — centralize all HUD copy, wish presets, fictional crossing billboard venues, camera labels, and all 8 illustrated omikuji fortune texts in src/content.ts.

## Motion
- Immediate luminous frame-one launch inside the Tokyo Shrine Courtyard: swaying amber chochin paper lanterns suspended on spring pendulums, softly curling golden incense smoke ribbons, gently drifting snowflakes illuminated by warm lantern point lights, shimmering wet stone flagstone reflections via custom GLSL shader, and the cast-bronze temple bell gently settling from a welcoming chime.
- Physical Temple Bell Pendulum Strike: clicking the bronze bell in 3D, clicking 'Strike Bell', or pressing Space pulls the suspended cedar striking beam back and releases it under damped pendulum physics; on impact the bronze bell shivers subtly, radiates an expanding volumetric Champagne Gold acoustic shockwave ring across the courtyard, lifts warm embers from the incense brazier, triggers layered Web Audio bronze bell harmonics, and increments the ceremonial chime counter toward 108 / 108.
- Seamless 1-Click Torii Portal Transition: clicking 'Enter Shibuya Crossing' (or 'Return to Shrine', shortcut P) glides the camera dynamically forward through the glowing vermilion Torii archway while warm golden ember warp streaks and controlled luminous bloom transition seamlessly in 1.1 seconds into the rain-slick nocturnal Tokyo neon crossing plaza with zero page reload or dark cut.
- Four Director Camera Modes (keys 1–4) smoothly interpolate over 950ms cubic easing with subtle pointer parallax and full drag-orbit freedom; Rehearse Midnight (10s) triggers either the final ceremonial bell strikes reaching 108 / 108 with distant skyline fireworks behind the shrine cedars or a synchronized skyscraper LED countdown eruption with Champagne Gold and Festive Vermilion aerial shells over the neon crossing; honors prefers-reduced-motion gracefully.

## Imagery
100% code-drawn Three.js WebGL architecture and procedural visuals: curved vermilion torii archways with shimenawa rope, tiled timber bell pavilion, cast-bronze temple bell with ornamental bosses and swinging wooden beam, swaying glowing chochin paper lanterns, mossy stone ishidoro lamps, silhouetted cedar pines, custom GLSL wet stone and rain-slick neon asphalt reflection shaders, curved multi-tower glass skyscrapers with live Canvas2D LED greeting billboards, animated pedestrian light-ribbon streams, volumetric fireworks and snow particles, and code-illustrated washi paper omikuji fortune slips.

## Tone
Atmospheric Tokyo cinema, reverent warm amber serenity paired with electric nocturnal crossing splendor — refined, tactile, and evocative, never cartoonish or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-tokyo-shibuya-shrine-new-year-sim · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
