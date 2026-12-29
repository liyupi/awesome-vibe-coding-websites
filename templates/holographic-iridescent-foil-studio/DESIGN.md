---
name: "Holographic Iridescent Foil Studio"
rounded: "full"
colors:
  pearl_alabaster: "#F8F9FC"
  obsidian_diffraction: "#0C0E16"
  cool_quartz_tray: "#ECEFF6"
  spectral_cyan: "#38BDF8"
  iridescent_magenta: "#F472B6"
  chromatic_gold: "#FACC15"
  interference_violet: "#A855F7"
  ink_carbon: "#0F172A"
  optical_slate: "#475569"
typography:
  sculptural_optical_display: { family: "Syne", weights: [600, 700, 800] }
  clean_studio_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  wavelength_angle_micron_telemetry: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "Gallery-proportioned 12-column grid inside max-w-[1320px] with 24px–32px padding inside obsidian specimen plates, hairline prismatic section dividers, and 72px–96px desktop section rhythm (48px on 390px mobile)."
radius: "Precision die-cut geometry: 20px–24px beveled obsidian specimen frames (rounded-[22px]), 12px inner optical aperture wells, and crisp 9999px pill controls."
---

# Holographic Iridescent Foil Studio — Design System

## Overview
A museum-grade holographic optical foil and diffraction packaging studio website for [BRAND] in [ATELIER_CITY]. Built around stark contrast between luminous pearl-alabaster studio surfaces (#F8F9FC) and deep obsidian diffraction specimen plates (#0C0E16), the site showcases live pointer-reactive iridescent rainbow caustic foil sheen, precision geometric SVG diffraction gratings, an interactive holographic collector-seal and foil-packaging customizer (switching Prism, Oil Slick, Opal, and Chromatic hologram patterns with live light-angle tilt, embossed copy editing, persistent proof tray, and offline 2x PNG export), a four-substrate optical foil library, and a clickable spectral token rail.

- Audience: Brand packaging directors, specialty print finishers, digital product designers, and creative front-end engineers seeking an authentic, luminous holographic foil design system rather than generic dark neon gradients.
- Tone: Optical, precise, gallery-clean, and tactile—measured in nanometers, foil micron gauges, grating pitch, and incident reflection angles, with zero hype filler and zero calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pearl Alabaster** `#F8F9FC` — Luminous clean studio gallery floor giving sharp breathing room around dark diffraction plates
- **Obsidian Diffraction** `#0C0E16` — High-contrast specimen cards, optical tilt chamber, and closing colophon plate where iridescent spectra glow
- **Cool Quartz Tray** `#ECEFF6` — Secondary recessed studio framing, hairline rule tracks, and tactile control wells on light ground
- **Spectral Cyan** `#38BDF8` — Primary short-wavelength holographic caustic band and active angle telemetry accent
- **Iridescent Magenta** `#F472B6` — Mid-spectrum diffraction flare across Prism and Oil Slick tilted foil planes
- **Chromatic Gold** `#FACC15` — Warm specular catchlight ribbon and embossed collector-seal crest sheen
- **Interference Violet** `#A855F7` — Deep oblique-angle refraction edge inside obsidian holographic gratings
- **Ink Carbon** `#0F172A` — Primary display typography, specimen indices, and strong headings on #F8F9FC (WCAG AAA)
- **Optical Slate** `#475569` — Readable secondary paragraphs, micron ratings, and form labels on #F8F9FC (WCAG AA)

## Typography
- **Sculptural Optical Display** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Clean Studio UI & Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Wavelength, Angle & Micron Telemetry** — JetBrains Mono (OFL), weights 400/500/700. Self-host the font files.

## Layout
- Spacing system: Gallery-proportioned 12-column grid inside max-w-[1320px] with 24px–32px padding inside obsidian specimen plates, hairline prismatic section dividers, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted holographic optics: live HTML5 Canvas rainbow caustic interference shaders, crisp inline SVG geometric diffraction gratings (concentric micro-rings, hexagonal lens arrays, diagonal prism lines, starburst guilloche seals), obsidian specular plates, and pixel-accurate local Canvas 2x PNG export—zero external images or paid raster generation.

## Shapes
- Border radius: Precision die-cut geometry: 20px–24px beveled obsidian specimen frames (rounded-[22px]), 12px inner optical aperture wells, and crisp 9999px pill controls. (token: `full`)

## Components
- Diffraction Spectrum Header (Sticky 72px full-bleed header constrained to max-w-[1320px]; cleanly collapses into a crisp pearl-and-obsidian mobile drawer at 390px with zero horizontal overflow.)
- Hero & Live Pointer-Reactive Obsidian Diffraction Stage (12-column asymmetric split (5 cols crisp editorial type / 7 cols elevated obsidian diffraction chamber) inside max-w-[1320px]; stacks cleanly at 390px mobile with full-width interactive foil stage and touch-friendly formula pills.)
- Interactive Holographic Collector-Seal & Packaging Customizer (12-column interactive studio workbench (5 cols tactile customizer controls / 7 cols obsidian live Canvas preview + pre-populated proof tray) inside max-w-[1320px]; stacks vertically on 390px mobile with zero horizontal clipping.)
- Obsidian Foil Substrate Library (2×2 responsive grid (4-col optional on ultra-wide, 2-col crisp showcase on 1440px desktop, 1-col stacked on 390px mobile) with 24px gutters inside max-w-[1320px].)
- Optical Grammar & Spectral Swatch Bar (3-column architectural notes row above a horizontal 6-chip interactive color token rail inside max-w-[1320px]; collapses to 1-column cards and 2-column swatch grid on 390px mobile.)
- Obsidian Press Colophon & Footer (3-column balanced footer inside max-w-[1320px] on #0C0E16 with crisp #F8F9FC and #94A3B8 text contrast; stacks neatly on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026) or copyright dates anywhere on the front end.
- Don't: No external font CDNs, third-party APIs, stock photo hotlinks, or paid raster image generation.
- Don't: No real print-house, packaging, luxury fragrance, trading-card, or competitor names anywhere in code or copy.
- Don't: No muddy all-dark neon SaaS cliché backgrounds; preserve the luminous pearl-alabaster (#F8F9FC) studio ground contrasted sharply against obsidian (#0C0E16) diffraction plates.
- Don't: No low-contrast pastel text on #F8F9FC; enforce crisp #0F172A and #475569 text on light surfaces and #F8F9FC on obsidian surfaces.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all optical presets, substrates, proof defaults, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Pointer-reactive 3D optical tilt and rainbow caustic sheen: moving the cursor across the hero specimen card or gallery plates updates --foil-x, --foil-y, and --foil-angle via requestAnimationFrame for silky iridescent dispersion.
- Interactive light-angle tilt slider (-45° to +45°) and direct drag-to-tilt on the customizer canvas continuously sweep spectral interference bands across the embossed foil surface.
- Crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) button detents and hologram pattern cross-dissolves with zero layout shift.
- Every section renders visibly on initial paint (never hidden with opacity: 0 or clip-path reveal traps), and prefers-reduced-motion disables continuous tilt/sweep motion while preserving full rich iridescent static optics.

## Imagery
100% bespoke code-crafted holographic optics: live HTML5 Canvas rainbow caustic interference shaders, crisp inline SVG geometric diffraction gratings (concentric micro-rings, hexagonal lens arrays, diagonal prism lines, starburst guilloche seals), obsidian specular plates, and pixel-accurate local Canvas 2x PNG export—zero external images or paid raster generation.

## Tone
Optical, precise, gallery-clean, and tactile—measured in nanometers, foil micron gauges, grating pitch, and incident reflection angles, with zero hype filler and zero calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/holographic-iridescent-foil-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
