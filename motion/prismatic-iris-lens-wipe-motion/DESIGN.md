---
name: "Prismatic Iris Lens Wipe Motion"
rounded: "full"
colors:
  midnight_void: "#070812"
  optic_slate: "#111322"
  glass_hairline: "#232742"
  spectral_cyan: "#00E5FF"
  ultraviolet_magenta: "#FF2E93"
  amber_caustic: "#FFB830"
  lumen_ink: "#F4F6FF"
  dim_telemetry: "#949CB8"
typography:
  cinema_display: { family: "Outfit", weights: [600, 700, 800] }
  studio_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  optical_telemetry_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Balanced darkroom cinema layout: 56px top instrument bar, spacious centered optical preview stage framed by 16px studio padding (12px on mobile), compact docked transport bar underneath, and a tidy 364px right parameter/code inspector."
radius: "Precision glass radii: 12px for cinema bezel and floating panels, 8px for segmented switchers and buttons, 999px for f-stop/telemetry badges and slider thumbs."
---

# Prismatic Iris Lens Wipe Motion — Design System

## Overview
A standalone atomic 60fps optical motion studio for [BRAND] dedicated to a chromatic diagonal iris lens wipe transitioning cleanly between two live customizable scenes. Users edit Scene A and Scene B copy, refraction angle, RGB dispersion spread, iris blade geometry, spectrum presets, and stage aspect/alpha modes, scrub the deterministic timeline, export real 60fps WebM video or 2x transparent PNG keyframes offline, and copy ready-to-use HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Video editors, motion artists, creative developers, and launch teams needing a reusable optical scene transition with real video/PNG export and clean code.
- Tone: Precision cinema optics, luminous midnight studio glass, sculptural geometric clarity, concise instrument labeling.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Void** `#070812` — Main studio surround background and Scene A obsidian atmosphere
- **Optic Slate** `#111322` — Header bar, control deck, transport console, and code panel surface
- **Glass Hairline** `#232742` — Crisp 1px studio borders, aperture tick marks, and slider tracks
- **Spectral Cyan** `#00E5FF` — Primary chromatic dispersion channel, active aspect pills, and refraction core
- **Ultraviolet Magenta** `#FF2E93` — Secondary prismatic fringe, Scene B luminous rim light, and active playhead marker
- **Amber Caustic** `#FFB830` — Warm specular flare edge along the diagonal refraction blade and bokeh sparks
- **Lumen Ink** `#F4F6FF` — Primary high-contrast UI text and Scene A/B display typography
- **Dim Telemetry** `#949CB8` — Secondary labels, lens focal/aperture readouts, and shortcut keys

## Typography
- **Cinema Display** — Outfit (OFL), weights 600/700/800. Self-host the font files.
- **Studio UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Optical Telemetry & Code** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced darkroom cinema layout: 56px top instrument bar, spacious centered optical preview stage framed by 16px studio padding (12px on mobile), compact docked transport bar underneath, and a tidy 364px right parameter/code inspector.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D offscreen scene synthesis, optical radial gradients, polygonal aperture blade geometry, chromatic RGB edge dispersion, anamorphic specular light flares, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Shapes
- Border radius: Precision glass radii: 12px for cinema bezel and floating panels, 8px for segmented switchers and buttons, 999px for f-stop/telemetry badges and slider thumbs. (token: `full`)

## Components
- Top Optical Instrument Bar (Sticky 56px bar on #111322 with 1px #232742 bottom hairline and subtle translucent glass sheen. Single crisp row on 1440px desktop; wraps gracefully into a compact 2-tier header (brand + export actions on top, scrollable aspect pills beneath) on 390px mobile with zero horizontal overflow.)
- Centered 60fps Cinema Stage (Occupies the main center-left stage well (~68% width on 1440px desktop, full width on 390px mobile) on #070812 with fine darkroom vignette framing. Preserves exact 16:9, 9:16, or 1:1 proportions inside the viewport without clipping. Clicking the stage toggles playback.)
- Playhead Transport & Optical Phase Bar (Clean #111322 control strip anchored directly below the Cinema Stage with 1px #232742 border and >= 44px touch target controls on mobile.)
- Optical Parameter & Scene Deck (364px scrollable right inspector on desktop (>= 1024px) styled on #111322 with crisp grouped collapsible/clean fieldsets; stacks smoothly below the transport bar on 390px mobile via the 'Controls' / 'Code' segmented switcher.)
- Multi-Engine Copyable Code Drawer (Deep #070812 monospace code surface in IBM Plex Mono with engine selector pills at top, line numbering, overflow-x safety, and sticky copy action.)
- Offline Video/PNG Exporter & Studio Footer (Non-blocking floating status toast bottom-left above a 36px #070812 footer separated by a 1px #232742 hairline.)

## Do's and Don'ts
- Don't: Do not add any backend, server endpoints, analytics, external API calls, or remote media URLs.
- Don't: Do not include any external CDN URL strings (including cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript files, or inside the copyable HTML+GSAP / Remotion / React Motion code snippet strings.
- Don't: Do not use href='./' or bare directory links anywhere; use href='#' for in-page actions or explicit file names for links.
- Don't: Do not emit source maps in production (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Do not include calendar years, dates, real brand names, camera manufacturer silhouettes, trademarked lens graphics, or third-party watermarks.
- Don't: Do not mention VibeFather inside the studio UI, canvas artwork, or copied code snippets (except the optional [CREDIT] footer link), and never use the phrase 'Vibe Motion' or reference competing tools.
- Don't: Do not auto-play Web Audio on page load; synthesize optical SFX purely via the Web Audio API only after explicit user click/unmute, with zero external audio files.
- Don't: Do not hide elements with clip-path: inset(...) behind an IntersectionObserver; the cinema stage must appear immediately on load at full visibility.
- Don't: Do not allow horizontal overflow or console errors at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic normalized clock t in [0, 1] over configurable duration (default 3.2s at 60fps = 192 frames) looping smoothly.
- Phase 1 (t 0.00 to 0.16): Scene A ([SCENE_A_TITLE] / [SCENE_A_SUBTITLE]) holds cleanly with subtle deep-midnight radial aura drift and fine viewfinder calibration arcs.
- Phase 2 (t 0.16 to 0.50): Forward Prismatic Iris Wipe — a rotatable polygonal iris aperture opens from the optical center while a tilted diagonal refraction light blade sweeps across the viewport. Three offset RGB spectral bands (Spectral Cyan, Amber Caustic, Ultraviolet Magenta) disperse along the blade edge with anamorphic light streaks and soft bokeh glints, revealing Scene B ([SCENE_B_TITLE] / [SCENE_B_SUBTITLE]).
- Phase 3 (t 0.50 to 0.68): Scene B peak hold with subtle prism shimmer across the optical frame and gentle depth parallax.
- Phase 4 (t 0.68 to 0.96): Reverse Optical Return — the iris contracts and the chromatic blade sweeps across the opposing vector back to Scene A, settling seamlessly by t = 1.00.
- Prefers-reduced-motion: automatically pauses at dramatic mid-wipe frame t = 0.34 on initial load so both scenes and the glowing prismatic refraction blade are clearly showcased without motion discomfort, while full manual scrubbing and play remain available.

## Imagery
100% procedural Canvas 2D offscreen scene synthesis, optical radial gradients, polygonal aperture blade geometry, chromatic RGB edge dispersion, anamorphic specular light flares, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Tone
Precision cinema optics, luminous midnight studio glass, sculptural geometric clarity, concise instrument labeling.

---
— Prompt by VibeFather · https://vibefather.ai/t/prismatic-iris-lens-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
