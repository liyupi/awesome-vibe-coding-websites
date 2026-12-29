---
name: "Vertical 9x16 Podcast Audiogram Wave FX"
rounded: "full"
colors:
  warm_charcoal_stage: "#141210"
  obsidian_card_surface: "#1E1A17"
  terracotta_signal: "#D96846"
  champagne_amber: "#E8B86D"
  warm_alabaster_ink: "#F5EFE6"
  warm_paper_canvas: "#F4EFE6"
  espresso_ink: "#1D1916"
  muted_stone: "#9A8F84"
typography:
  editorial_quote_display: { family: "Fraunces", weights: [500, 600, 700] }
  show_ui_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timecode_code_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 100vw x 100dvh studio canvas with zero page scroll; audiogram composition occupies 85%+ of viewport height on 9:16 (with >= 28px safe margin on desktop and >= 16px on 390px mobile) and scales proportionally to fill width cleanly on 16:9. Bottom-right corner chrome pill sits 16px inset on desktop (12px on mobile)."
radius: "24px outer audiogram frame corners, 14px procedural cover emblem badge, 10px active word highlight pill, 9999px waveform bars and floating studio control pill, 16px collapsible studio drawer."
---

# Vertical 9x16 Podcast Audiogram Wave FX — Design System

## Overview
A pure studio-stage 60fps podcast audiogram and word-by-word highlighted quote caption motion generator supporting 9:16 vertical and 16:9 widescreen aspect ratios, Warm Charcoal Dark, Warm Cream Paper, and Transparent Alpha backdrops, Web Audio voice-rhythm pulse synthesis, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Podcasters, independent media producers, social video editors, and creators publishing short-form audio clips.
- Tone: Warm, editorial, tactile, broadcast-studio precision with refined literary typography and restrained acoustic motion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Charcoal Stage** `#141210` — Default full-viewport studio canvas background in Dark Editorial mode
- **Obsidian Card Surface** `#1E1A17` — Inner audiogram frame surface in Dark Editorial mode with 1px warm hairline border
- **Terracotta Signal** `#D96846` — Primary accent for active spoken word highlight pill, harmonic waveform energy core, and live indicator
- **Champagne Amber** `#E8B86D` — Secondary warm accent for waveform spring peak caps, acoustic gauge ticks, and cover emblem rings
- **Warm Alabaster Ink** `#F5EFE6` — High-contrast primary headline and spoken transcript ink on dark surfaces
- **Warm Paper Canvas** `#F4EFE6` — Alternate editorial warm-paper preset stage background
- **Espresso Ink** `#1D1916` — High-contrast serif transcript ink and border accents in Warm Paper preset
- **Muted Stone** `#9A8F84` — Unspoken upcoming caption ink, timecode numerals, and secondary metadata

## Typography
- **Editorial Quote Display** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Show & UI Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Timecode & Code Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh studio canvas with zero page scroll; audiogram composition occupies 85%+ of viewport height on 9:16 (with >= 28px safe margin on desktop and >= 16px on 390px mobile) and scales proportionally to fill width cleanly on 16:9. Bottom-right corner chrome pill sits 16px inset on desktop (12px on mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn high-DPI HTML5 Canvas editorial graphic with fine procedural warm paper/film grain texture overlay, geometric vinyl-wave episode emblem, calibrated acoustic scale ticks, and vector monogram speaker badge. Zero external images or photographs.

## Shapes
- Border radius: 24px outer audiogram frame corners, 14px procedural cover emblem badge, 10px active word highlight pill, 9999px waveform bars and floating studio control pill, 16px collapsible studio drawer. (token: `full`)

## Components
- Full-Viewport Deterministic Audiogram Canvas Stage (Fixed full-viewport centered flex stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 sm:p-7`). Canvas container dynamically computes exact responsive CSS display dimensions matching 9:16 or 16:9 while keeping DPR-scaled crisp backing resolution so nothing ever clips or overflows at 1440x900 or 390x844.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on narrow 390px screens so the pill and drawer stay compact, legible, and inside safe bounds with zero clipping.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image URLs.
- Don't: Do not include any real podcast or audio streaming platform names, logos, player marks, or trademarked palettes.
- Don't: Do not draw a fake smartphone hardware bezel or commercial device frame around the 9:16 audiogram.
- Don't: Do not display any calendar dates, publication years, or release dates anywhere in the UI or default data.
- Don't: Do not surround the canvas stage with permanent sidebars, marketing headers, hero paragraphs, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cropped canvas edges, or clipped controls on 390x844 mobile or 1440x900 desktop.
- Don't: Do not start Web Audio automatically before a user click gesture; keep sound muted by default with a clear one-click toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline over a 12.0s seamless loop with automatic playback on load (paused cleanly into an iconic mid-quote active frame when prefers-reduced-motion is enabled).
- Word-by-word kinetic highlighting: upcoming words sit at 42% opacity, active word springs smoothly to 1.03x scale with a sliding warm terracotta highlight capsule (#D96846) and subtle lift (-2px), spoken words settle to crisp 100% ink.
- 56-bar symmetric multi-band harmonic waveform driven by deterministic syllable emphasis envelopes synced to each word's active interval, topped with spring-damped falling peak-hold dots in #E8B86D.
- Procedural cover emblem features gently breathing concentric acoustic resonance arcs rotating slowly at 6 deg/sec in sync with t.
- Compact drawer opens with crisp 220ms cubic-bezier(0.22, 1, 0.36, 1) scale-and-fade anchored from bottom-right.

## Imagery
100% code-drawn high-DPI HTML5 Canvas editorial graphic with fine procedural warm paper/film grain texture overlay, geometric vinyl-wave episode emblem, calibrated acoustic scale ticks, and vector monogram speaker badge. Zero external images or photographs.

## Tone
Warm, editorial, tactile, broadcast-studio precision with refined literary typography and restrained acoustic motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/vertical-9x16-podcast-audiogram-wave-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
