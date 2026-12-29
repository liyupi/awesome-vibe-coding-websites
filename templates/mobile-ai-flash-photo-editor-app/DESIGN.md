---
name: "Mobile AI Flash Photo Editor App"
rounded: "none"
colors:
  darkroom_obsidian: "#08090B"
  matte_chassis_black: "#0B0C0E"
  anodized_graphite: "#15171C"
  precision_steel: "#242830"
  tungsten_amber: "#F5A524"
  optical_white: "#F4F5F7"
  silver_ash_ink: "#8A909E"
  halation_crimson: "#E84855"
  spectral_cyan: "#38BDF8"
typography:
  app_wordmark_preset_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  tool_labels_sheet_copy: { family: "Inter", weights: [400, 500, 600] }
  ev_readouts_optical_telemetry_recipes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px precision grid inside the mobile editor (14px outer horizontal padding, 10px control rhythm, >=44px touch targets on every tab, preset chip, ruler track, and action button); desktop studio stage uses 48px gutters pairing a 360px scenario console with a centered 402x812px framed mobile viewport."
radius: "32px architectural studio shell radius on desktop (0px edge-to-edge on mobile <= 640px), 16px canvas viewport & recipe cards, 10px LUT filmstrip thumbnails and buttons, 9999px pill toggles."
---

# Mobile AI Flash Photo Editor App — Design System

## Overview
Build [BRAND], an interactive mobile-first film emulation LUT, adaptive flash-fill, and tactile darkroom photo grading studio powered by a real HTML5 Canvas procedural scene & pixel-grading engine with zero external image requests. On mobile viewports (<= 640px, verified at 390x844), render edge-to-edge as a native darkroom editor app with zero horizontal overflow, top optical telemetry bar, crisp 4:5 live Canvas viewport, precision ruler controls, and bottom mode bar. On desktop viewports (> 640px, verified at 1440x900), present a matte-black architectural darkroom stage pairing a left-side Scenario & Scene Control Console with a centered-right frameless matte-aluminum/obsidian interactive mobile viewport container (402x812px, zero commercial smartphone silhouette).

- Audience: Photographers, creative app designers, frontend engineers, and mobile product builders exploring tactile darkroom controls.
- Tone: Tactile, industrial optical instrument precision — matte darkroom restraint, crisp hairline tick marks, concise photographic terminology, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Darkroom Obsidian** `#08090B` — Outer desktop darkroom backdrop and deepest canvas bezel
- **Matte Chassis Black** `#0B0C0E` — Primary mobile app shell background and recessed control tray
- **Anodized Graphite** `#15171C` — Elevated preset chips, recipe cards, histogram housing, and bottom sheet surface
- **Precision Steel** `#242830` — 1px hairline borders, ruler tick marks, and inactive toggle tracks
- **Tungsten Amber** `#F5A524` — Active dial center needle, selected LUT border, AI Flash indicator, and primary accent
- **Optical White** `#F4F5F7` — Primary labels, active parameter values, high-contrast shutter/export button
- **Silver Ash Ink** `#8A909E` — Secondary optical telemetry, inactive ruler graduations, and muted tool labels
- **Halation Crimson** `#E84855` — Red RGB histogram trace, highlight clipping alert indicator, and halation accent
- **Spectral Cyan** `#38BDF8` — Blue RGB histogram trace and cool tungsten balance markers

## Typography
- **App Wordmark & Preset Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Tool Labels & Sheet Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **EV Readouts, Optical Telemetry & Recipes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 4px precision grid inside the mobile editor (14px outer horizontal padding, 10px control rhythm, >=44px touch targets on every tab, preset chip, ruler track, and action button); desktop studio stage uses 48px gutters pairing a 360px scenario console with a centered 402x812px framed mobile viewport.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% offline HTML5 Canvas & inline SVG rendering with zero external image files: three high-craft procedurally drawn 4:5 photographic compositions (Brutalist Atrium with sunlit concrete colonnade and glass water reflection; Nocturne Flash with rain-slicked dark arch, tungsten street lamp, and chrome specular highlights; Ceramic Still Life with ribbed amber carafe, matte stoneware vessel, and directional window light) plus dynamically generated LUT thumbnail previews and live RGB/luminance histogram visualization.

## Shapes
- Border radius: 32px architectural studio shell radius on desktop (0px edge-to-edge on mobile <= 640px), 16px canvas viewport & recipe cards, 10px LUT filmstrip thumbnails and buttons, 9999px pill toggles. (token: `none`)

## Components
- Adaptive Darkroom Shell & Desktop Scenario Console (Full-bleed 100% width flex-col on <= 640px; centered max-w-[1160px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 on desktop.)
- Top Optical Telemetry Bar (48px top bar with 1px bottom #242830 border, balanced 3-zone flex row, >=44px hit areas.)
- Live HTML5 Canvas Viewport, Histogram & Before/After Controls (Centered responsive 4:5 canvas container inside #08090B matte recess with 1px #242830 hairline border, subtle corner crop ticks, and non-overlapping floating utility pills.)
- Interactive Film LUT Preset Filmstrip (Horizontal snap-scroll filmstrip (76px × 96px cards with 10px gap) inside the lower control deck with zero page horizontal overflow.)
- Tactile Precision Ruler Sliders Bench (Lower control deck housing 6 horizontally scrollable parameter pills (>=44px tap targets) over a 64px-tall tactile tick-ruler track and quick 'Reset Tool' / 'AI Flash Auto' pills.)
- Recipes Vault & Offline PNG Export Sheet (Scrollable grouped list or slide-up bottom sheet (max-height 82% of mobile shell, rounded-t-3xl, 1px top #242830 highlight) with crisp monospace readout blocks.)

## Do's and Don'ts
- Don't: Do not include any real photography app, camera hardware, or film stock brand names (no Halide, VSCO, Lightroom, Photoshop, Kodak, Portra, Fujifilm, Ilford, Cinestill, Leica, Hasselblad, Polaroid, Apple, or Adobe).
- Don't: Do not draw a recognizable commercial smartphone hardware silhouette (no iPhone/Android bezels, Dynamic Island, notches, or side buttons) — render an edge-to-edge full-screen mobile app on <= 640px and a clean architectural matte-black viewport shell on desktop (> 640px).
- Don't: Do not display any calendar dates, EXIF timestamps, or years anywhere in the UI; show optical camera specs only (e.g. '35mm · f/2.0 · ISO 400').
- Don't: Do not make any external network requests: zero Google Fonts CDNs, zero external stock photos, zero external audio files, and zero APIs.
- Don't: Do not fake the photo filters with static CSS-only overlays while ignoring real pixel processing — compute real HTML5 Canvas grading and derive the live RGB histogram directly from the rendered Canvas pixels so PNG export matches the screen 1:1.
- Don't: Do not ship source maps or allow horizontal overflow at 390x844 mobile or 1440x900 desktop; build cleanly with npm run build and Vite base: './'.
- Don't: Do not hide elements permanently with clip-path or opacity: 0 waiting for scroll observers; respect prefers-reduced-motion everywhere.

## Motion
- Instant 60fps Canvas pixel re-grading via requestAnimationFrame coalescing on ruler slider pointer/touch drags
- Tactile ruler tick-track horizontal pan with fixed amber center indicator needle and micro-detent Web Audio clicks every integer step
- Zero-latency Press-and-Hold Before/After toggle (switches to ungraded source buffer while holding pointer/Spacebar with crisp 'ORIGINAL' optical badge)
- Draggable vertical Split-Wipe comparison handle gliding smoothly across the Canvas viewport
- Live RGB histogram path updates smoothly alongside pixel mutations without frame drops
- Slide-up Recipe & Export bottom sheet (240ms cubic-bezier(0.22, 1, 0.36, 1)) contained inside the mobile shell, honoring prefers-reduced-motion

## Imagery
100% offline HTML5 Canvas & inline SVG rendering with zero external image files: three high-craft procedurally drawn 4:5 photographic compositions (Brutalist Atrium with sunlit concrete colonnade and glass water reflection; Nocturne Flash with rain-slicked dark arch, tungsten street lamp, and chrome specular highlights; Ceramic Still Life with ribbed amber carafe, matte stoneware vessel, and directional window light) plus dynamically generated LUT thumbnail previews and live RGB/luminance histogram visualization.

## Tone
Tactile, industrial optical instrument precision — matte darkroom restraint, crisp hairline tick marks, concise photographic terminology, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-ai-flash-photo-editor-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
