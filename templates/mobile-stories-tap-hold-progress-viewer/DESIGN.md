---
name: "Mobile Stories Tap Hold Progress Viewer"
rounded: "full"
colors:
  studio_obsidian: "#090A0D"
  vessel_glass: "#14161D"
  pure_specular: "#FFFFFF"
  twilight_indigo: "#4338CA"
  solar_amber: "#F97316"
  caustic_teal: "#0D9488"
  electric_sky: "#38BDF8"
  velvet_crimson: "#E11D48"
  muted_frost: "#A1A7B8"
typography:
  editorial_slide_headlines_channel_name: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  slide_captions_reaction_bar_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  chapter_indices_optical_tags_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport centered dark studio stage (min-h-screen w-full bg-[#090A0D] flex items-center justify-center p-4 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone vertical 9:16 story card measures w-full max-w-[366px] sm:max-w-[386px] and h-[min(680px,calc(100vh-48px))] (fitting cleanly inside both 1440x900 desktop and 390x844 mobile with 0px horizontal overflow and balanced vertical studio margins)."
radius: "Vertical story card outer shell 28px with 1px rgba(255,255,255,0.14) glass rim, segmented progress tracks 9999px, publisher avatar orb 9999px, frosted detail chips and bottom reaction bar 9999px, bottom-right Controls & Code pills 9999px, Code modal 18px."
---

# Mobile Stories Tap Hold Progress Viewer — Design System

## Overview
Build a standalone, zero-chrome Mobile Stories Tap Hold Progress Viewer UI component for [BRAND] centered on a deep solid dark studio canvas (#090A0D). The centerpiece is a luminous 9:16 vertical story card for [CHANNEL_NAME] with 4 buttery 60fps segmented top progress bars, left/right edge tap navigation, press-and-hold anywhere to freeze playback and smoothly fade overlay HUD chrome, 4 bespoke code-drawn tonal gradient and geometric SVG slides ([STORY_ONE_TITLE], [STORY_TWO_TITLE], [STORY_THREE_TITLE], and a closing chapter), plus a frosted bottom reaction bar launching physics-driven floating emoji bursts. Includes a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Interaction designers, creative frontend engineers, and mobile web teams building vertical story viewers, editorial onboarding reels, or rich media cards without third-party video dependencies.
- Tone: Luminous editorial glass on deep obsidian — vibrant multi-stop tonal artwork suspended inside a whisper-thin dark glass vessel.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#090A0D` — Pure solid full-viewport zero-chrome dark studio canvas backdrop
- **Vessel Glass** `#14161D` — Story card shadow container, dark frosted control pills, and popover surfaces
- **Pure Specular** `#FFFFFF` — Active segmented progress fills, crisp editorial headlines, and specular glass rims
- **Twilight Indigo** `#4338CA` — Slide 1 tonal aurora gradient core and atmospheric ambient halo
- **Solar Amber** `#F97316` — Slide 1 and Slide 4 warm luminous gradient accent and flame reaction burst
- **Caustic Teal** `#0D9488` — Slide 2 refracted prism mesh gradient and cyan caustic glow
- **Electric Sky** `#38BDF8` — Slide 2 specular highlights and applause reaction particle accents
- **Velvet Crimson** `#E11D48` — Slide 3 nocturnal orbital glow and heart reaction burst tint
- **Muted Frost** `#A1A7B8` — Relative elapsed timestamp, secondary metadata, and inactive control labels

## Typography
- **Editorial slide headlines & channel name** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Slide captions, reaction bar & controls popover** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Chapter indices, optical tags & TSX code drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered dark studio stage (min-h-screen w-full bg-[#090A0D] flex items-center justify-center p-4 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone vertical 9:16 story card measures w-full max-w-[366px] sm:max-w-[386px] and h-[min(680px,calc(100vh-48px))] (fitting cleanly inside both 1440x900 desktop and 390x844 mobile with 0px horizontal overflow and balanced vertical studio margins).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn multi-stop mesh gradients, precision geometric SVG visual art compositions, optical glass specular rims, subtle SVG noise grain, and Lucide vector icons—zero external images, videos, or CDN requests.

## Shapes
- Border radius: Vertical story card outer shell 28px with 1px rgba(255,255,255,0.14) glass rim, segmented progress tracks 9999px, publisher avatar orb 9999px, frosted detail chips and bottom reaction bar 9999px, bottom-right Controls & Code pills 9999px, Code modal 18px. (token: `full`)

## Components
- Zero-Chrome Deep Obsidian Studio Stage (Full-viewport centered flex container (min-h-screen w-full bg-[#090A0D] flex items-center justify-center px-3 py-5 sm:p-6 overflow-x-hidden) cleanly accommodating 1440x900 desktop and 390x844 mobile with 0px horizontal overflow.)
- Standalone 9:16 Interactive Story Card (Centered relative overflow-hidden rounded-[28px] card with user-select-none and touch-manipulation so press-and-hold never triggers text selection or browser context menus.)
- Frosted Bottom Reaction Bar & Floating Particle Bursts (Absolute bottom-4 inset-x-4 z-20 flex items-center gap-2 frosted glass bar (bg-black/30 backdrop-blur-xl border border-white/15 rounded-full p-1.5) plus pointer-events-none particle overlay layer clipped inside the card.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 container tagged with data-vf-stage-chrome; popover and modal clamp cleanly within 390px mobile viewport width.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, hero title, marketing text, sidebar, navigation bar, or visible page footer outside the vertical story card—keep the #090A0D studio backdrop 100% zero-chrome.
- Don't: Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code pill wrapper, and keep the optional [CREDIT] link inside the Controls popover rather than floating on the stage.
- Don't: Do NOT draw fake phone hardware bezels, top notches, dynamic cutouts, battery icons, or mobile OS status bars around the story card.
- Don't: Do NOT include any real social network names, commercial messaging brands, or mobile OS trademarks anywhere in copy, code comments, or labels.
- Don't: Do NOT display any calendar dates, month/day labels, or years anywhere in the UI—use only relative elapsed durations like 4m ago or chapter counters.
- Don't: Do NOT allow tapping the bottom reaction bar or top Pause/Mute buttons to accidentally trigger left/right story skip—call stopPropagation cleanly on interactive HUD buttons.
- Don't: Do NOT cause horizontal overflow or vertical clipping on 390x844 mobile viewports; clamp card height cleanly with min(680px, calc(100vh - 48px)) and keep user-select disabled on press-and-hold surfaces.
- Don't: Do NOT load external images, video files, CDN fonts, or audio assets; render all 4 visual slides purely in code with gradients and SVG geometry, synthesize optional sound via Web Audio API, set base: './' and sourcemap: false in vite.config.ts, and list dependencies in ASSETS.md.

## Motion
- 60fps requestAnimationFrame delta loop smoothly fills the active top progress segment from 0% to 100% over the configured duration (default 5.0s) and automatically advances across all 4 chapters.
- Press-and-hold gesture (> 170ms): immediately freezes the active progress bar at its exact sub-pixel fraction, fades all top and bottom HUD overlays to opacity 0 over 220ms, and subtly expands the underlying visual artwork (scale 1.0 -> 1.022) until released.
- Left-30% and Right-70% tap zones trigger instant previous/next chapter transitions with crisp 240ms directional cross-fade, subtle inner scale settle, and brief edge ripple highlight.
- Bespoke code-drawn geometric SVG motifs on each slide exhibit slow, hypnotic continuous breathing/orbital motion while playing and pause gracefully in sync during press-and-hold.
- Clicking any bottom reaction button spawns 5 physics-animated floating reaction glyphs rising along randomized sine-wave trajectories with scale overshoot and fade-out over 1050ms; all motion respects prefers-reduced-motion.

## Imagery
100% code-drawn multi-stop mesh gradients, precision geometric SVG visual art compositions, optical glass specular rims, subtle SVG noise grain, and Lucide vector icons—zero external images, videos, or CDN requests.

## Tone
Luminous editorial glass on deep obsidian — vibrant multi-stop tonal artwork suspended inside a whisper-thin dark glass vessel.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-stories-tap-hold-progress-viewer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
