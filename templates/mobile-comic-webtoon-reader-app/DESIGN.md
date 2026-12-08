---
name: "Mobile Comic Webtoon Reader App"
colors:
  ink_black: "#0E1014"
  surface_panel: "#171A21"
  newsprint_warm: "#F4EFE6"
  paper_text: "#F3F4F6"
  vermilion_accent: "#EF5B3C"
  cyan_rim: "#38BDF8"
typography:
  series_titles_chapter_headers_dramatic_comic_display: { family: "Space Grotesk", weights: [600, 700] }
  speech_bubbles_synopses_reader_comments: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  episode_numbers_ep_01_scroll_auto_scroll_speed: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Zero-bezel mobile-first PWA filling 390x844 edge-to-edge and centered at max-w-[440px] on 1440x900 desktop (NO fake iPhone frame/notch), with clean 60px bottom navigation in Discover/Library and full-screen tap-to-toggle chrome inside Episode Reader."
radius: "10px on series thumbnails and comment drawers, crisp 2px-4px comic panel frames."
---

# Mobile Comic Webtoon Reader App — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **ink-black** `#0E1014` — Default Midnight Ink immersive comic canvas
- **surface-panel** `#171A21` — Elevated series cards, bottom nav & HUD sheets
- **newsprint-warm** `#F4EFE6` — Optional Warm Newsprint light reading mode
- **paper-text** `#F3F4F6` — Primary high-contrast dark-mode typography
- **vermilion-accent** `#EF5B3C` — Active episode badges, Like hearts & reading progress bar
- **cyan-rim** `#38BDF8` — Sci-fi atmospheric highlights inside SVG comic art

## Typography
- **Series titles, chapter headers & dramatic comic display** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Speech bubbles, synopses & reader comments** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Episode numbers (EP.01), scroll % & auto-scroll speed** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Zero-bezel mobile-first PWA filling 390x844 edge-to-edge and centered at max-w-[440px] on 1440x900 desktop (NO fake iPhone frame/notch), with clean 60px bottom navigation in Discover/Library and full-screen tap-to-toggle chrome inside Episode Reader.
- Radius: 10px on series thumbnails and comment drawers, crisp 2px-4px comic panel frames.

## Motion
- Smooth tap-to-hide/reveal translucent top & bottom reader HUD
- Optional requestAnimationFrame Auto-Scroll Cruise mode (Off / 0.5x / 1x / 2x) with instant manual pause
- Subtle heart pop & progress bar tracking as the vertical comic strip scrolls

## Imagery
Rich, stylized original multi-panel SVG graphic-novel artwork (layered twilight skylines, rain streaks, glowing train windows, character silhouettes, speech bubbles, kinetic speed lines, and bespoke graphic cover art for all 4 catalog series). Zero external image URLs.

## Tone
Cinematic indie-comic editorial—crisp ink contrast, generous gutter pacing, and zero generic wireframe placeholders.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-comic-webtoon-reader-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
