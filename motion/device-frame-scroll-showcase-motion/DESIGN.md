---
name: "Device Frame Scroll Showcase Motion"
rounded: "full"
colors:
  pitch_obsidian: "#040507"
  smoked_optical_glass: "#0C1018"
  elevated_card_slate: "#131926"
  chamfered_glass_rim: "#273247"
  crisp_titanium: "#F8FAFC"
  steel_mist: "#8A98B0"
  electric_cyan: "#38BDF8"
  spectral_indigo: "#818CF8"
typography:
  viewport_feature_headings_stage_title: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  card_body_floating_glass_ui: { family: "Inter", weights: [400, 500, 600] }
  live_telemetry_values_timecode_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh obsidian stage with zero permanent chrome. The centered frameless optical-glass viewport slab and subtle ambient halo command 75% to 86% of the stage area with balanced obsidian perimeter breathing room; inner highlight cards use 18px internal padding and 14px vertical rhythm. Floating translucent control pill anchored 16px from bottom-right viewport edges."
radius: "30px continuous rounded optical-glass slab corners (strictly frameless — no thick hardware bezel or screen cutout), 18px inner highlight card radius, 9999px pill radius on the collapsed bottom-right floating control bar, 20px outer radius on the floating dark-glass Controls/Export popover, and 16px left-edge radius on the slide-over Code drawer."
---

# Device Frame Scroll Showcase Motion — Design System

## Overview
A pure-stage minimalist 60fps motion block for [BRAND] on a deep pitch obsidian (#040507) 100dvh full-bleed canvas. Dead-center floats a sleek, abstract frameless rounded optical-glass mobile or tablet card viewport (strictly zero commercial phone notches, Dynamic Island pills, camera bumps, or hardware silhouettes) executing a buttery deterministic 60fps spring scroll through invented product highlight cards ([CARD_1_TITLE], [CARD_2_TITLE], [CARD_3_TITLE]) paired with micro-parallax inner layer motion, focal card elevation zoom, and a passing diagonal specular glass sweep beneath a crisp floating stage headline ([STAGE_TITLE]). Powered by a pure deterministic t in [0, 1] HTML5 Canvas 2D renderer with a single compact bottom-right floating translucent pill (collapsed by default) that reveals a floating glass Controls/Export popover (16:9, 9:16, 1:1, Alpha, editable copy/palette/speed/viewport form factor, gesture-gated Web Audio SFX, offline 60fps WebM and 2x PNG export) and a slide-over Code drawer with zero-CDN 1-click copy tabs for HTML+GSAP (HyperFrames), Remotion TSX, and React Motion.

- Audience: Product designers, indie software founders, developer-tool marketers, and video producers crafting dark-mode feature launch clips and polished UI highlight motion overlays.
- Tone: Precision obsidian optics, sculptural glass luxury, tactile spring choreography, zero interface clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian** `#040507` — Full-bleed 100dvh motion stage void backdrop with deep zero-glare contrast.
- **Smoked Optical Glass** `#0C1018` — Frameless rounded viewport slab interior surface with subtle inner luminance gradient.
- **Elevated Card Slate** `#131926` — Product highlight card surface inside the scrolling viewport with crisp specular top edge.
- **Chamfered Glass Rim** `#273247` — Precision 1px optical edge bevel around the frameless glass slab and inner highlight cards.
- **Crisp Titanium** `#F8FAFC` — Primary card headings, metric readouts, and high-contrast stage typography.
- **Steel Mist** `#8A98B0` — Secondary card descriptions, axis ticks, and restrained control pill labels.
- **Electric Cyan** `#38BDF8` — Primary optical accent illuminating active focal card borders, live sparklines, and rim specular catches.
- **Spectral Indigo** `#818CF8` — Secondary ambient volumetric backlight and dual-tone gradient harmonic behind the floating glass viewport.

## Typography
- **Viewport Feature Headings & Stage Title** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Card Body & Floating Glass UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live Telemetry Values, Timecode & Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh obsidian stage with zero permanent chrome. The centered frameless optical-glass viewport slab and subtle ambient halo command 75% to 86% of the stage area with balanced obsidian perimeter breathing room; inner highlight cards use 18px internal padding and 14px vertical rhythm. Floating translucent control pill anchored 16px from bottom-right viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector optical graphics in HTML5 Canvas 2D: an abstract frameless smoked-glass viewport slab with precision gradient rim lighting, subtle recessed aurora backlight (#38BDF8 / #818CF8), and procedural product highlight cards featuring real-time animated Bezier signal curves, layered concentric depth rings, and harmonic pulse bars. Strictly zero commercial phone hardware silhouettes, zero notches, zero OS chrome, and zero external raster images.

## Shapes
- Border radius: 30px continuous rounded optical-glass slab corners (strictly frameless — no thick hardware bezel or screen cutout), 18px inner highlight card radius, 9999px pill radius on the collapsed bottom-right floating control bar, 20px outer radius on the floating dark-glass Controls/Export popover, and 16px left-edge radius on the slide-over Code drawer. (token: `full`)

## Components
- Pure Obsidian 60fps Motion Stage (Fixed 100dvh full-viewport obsidian stage flex-centered with zero scrollbars and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile. Automatically fits 16:9 (1280x720), 9:16 (720x1280), 1:1 (1080x1080), and Alpha aspect frames cleanly inside the viewport at full devicePixelRatio.)
- Floating Bottom-Right Control Pill (Fixed bottom-4 right-4 z-30, height strictly 38px (<= 40px), smoked translucent glass rgba(12,16,24,0.78) with backdrop-blur-md, 1px rgba(255,255,255,0.12) border, crisp #F8FAFC icons and labels fitting cleanly on 390px mobile without colliding with the glass viewport.)
- Floating Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40, width 340px on desktop and calc(100vw - 32px) max-w-[340px] on 390px mobile, max-height 72dvh with subtle internal scrollbar if needed, dark smoked glass rgba(12,16,24,0.92) + backdrop-blur-xl + 1px rgba(255,255,255,0.12) border.)
- Slide-Over Multi-Engine Code Drawer (Fixed inset-y-3 right-3 z-50, width 460px on desktop and calc(100vw - 24px) on 390px mobile, dark obsidian glass sheet rgba(10,14,22,0.96) with 1px #273247 border, crisp JetBrains Mono code viewport on #040507 surface, dimmed backdrop click-to-close.)

## Do's and Don'ts
- Don't: Strictly NEVER draw commercial phone or tablet hardware silhouettes: no screen notch, no Dynamic Island pill, no front camera punch-hole, no speaker grille, no rear camera bump, no metallic side buttons, no recognizable mobile OS status bar (signal bars, battery icons, clock), and no Apple or Android home indicator bar. The viewport must be a pure abstract frameless rounded optical-glass card.
- Don't: Never render a permanent top toolbar, permanent right inspector sidebar, permanent heavy bottom timeline deck, or page footer on load; the initial viewport must open as a pure pitch-obsidian (#040507) 100dvh full-bleed motion stage with only one collapsed <= 40px translucent floating pill in the bottom-right corner.
- Don't: Never include VibeFather or 'Template by VibeFather' strings anywhere in the rendered UI, canvas artwork, page footer, or copyable code snippets (omit any footer and do not render [CREDIT] inside the stage).
- Don't: Never use the phrase 'Vibe Motion' anywhere in UI text, code comments, titles, or exported snippets; use 'Motion Block' or '60fps Motion'.
- Don't: Never include external CDN URLs (no fonts.googleapis.com, unpkg.com, cdn.jsdelivr.net, cdnjs.cloudflare.com) in index.html, TypeScript source, or generated HTML+GSAP / Remotion / React Motion code snippets.
- Don't: Never use href='./' or bare directory links anywhere; use href='#' only when an anchor is needed, and button elements for interactive controls.
- Don't: Never include calendar dates, calendar years, real company names, or real app screenshots anywhere in the UI or glass viewport cards.
- Don't: Never autoplay Web Audio on page load; synthesize subtle tactile scroll detents purely via the Web Audio API strictly after an explicit user click on the SFX unmute toggle, with zero external audio files.
- Don't: Never ship source maps (set build.sourcemap: false), keep dist/ under 20 MB, and never hide sections with clip-path + IntersectionObserver.
- Don't: Zero backend, zero external API calls, zero horizontal overflow, and zero console errors at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps 7.5-second cyclic loop driven strictly by normalized phase t in [0, 1] (adjustable via 0.5x, 1x, 1.5x, and 2x speed multipliers), wrapping smoothly through 3 distinct highlight stop plateaus so t = 1.0 seamlessly returns to t = 0.0 without visual jump.
- Buttery piecewise spring-damped scroll curve: each 1/3 cycle executes an underdamped critically tuned analytical spring transition (zeta = 0.78, omega = 13.5) to glide cleanly from one highlight card to the next, settling with a silky micro-overshoot and calm dwell window.
- Micro-parallax depth & focal card zoom: as a highlight card approaches the viewport sweet-spot, it smoothly scales from 0.94 to 1.035, illuminates its 1px rim in #38BDF8, and shifts its internal procedural vector chart and metric chip at 1.28x parallax offset relative to the card body while outgoing cards dim gracefully to 0.56 opacity.
- Continuous optical glass specular sweep: a tilted luminous glare band sweeps across the chamfered glass surface along a gentle Lissajous curve while subtle floating perspective tilt shifts the slab rim highlight by +-1.2deg in sync with scroll velocity.
- Respect prefers-reduced-motion: opens paused on the dramatic focal frame (t = 0.36) with the central card zoomed and specular glass rim catching #38BDF8 light, while still permitting manual play, scrubbing, and instant WebM/PNG export.

## Imagery
100% code-drawn vector optical graphics in HTML5 Canvas 2D: an abstract frameless smoked-glass viewport slab with precision gradient rim lighting, subtle recessed aurora backlight (#38BDF8 / #818CF8), and procedural product highlight cards featuring real-time animated Bezier signal curves, layered concentric depth rings, and harmonic pulse bars. Strictly zero commercial phone hardware silhouettes, zero notches, zero OS chrome, and zero external raster images.

## Tone
Precision obsidian optics, sculptural glass luxury, tactile spring choreography, zero interface clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/device-frame-scroll-showcase-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
