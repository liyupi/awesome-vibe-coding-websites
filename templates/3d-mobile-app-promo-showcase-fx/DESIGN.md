---
name: "3D Mobile App Promo Showcase FX"
rounded: "full"
colors:
  studio_void_obsidian: "#06080E"
  anodized_monolith_body: "#111622"
  glass_screen_well: "#0B0F19"
  luminous_cyan_rim: "#38BDF8"
  electric_violet_glow: "#8B5CF6"
  signal_emerald_pulse: "#10B981"
  frosted_pill_glass: "#161C2C"
  pure_specular_white: "#F8FAFC"
  mist_slate_secondary: "#94A3B8"
typography:
  showcase_headline_floating_feature_callouts_app_ui_headers: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700, 800] }
  tabular_screen_metrics_timecode_code_export_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100vh zero-margin obsidian canvas stage occupying 85%+ of the viewport; generous safe margins around the 3D orbiting slab trio and callout pills on both 1440x900 desktop and 390x844 mobile; compact floating transport/control dock pinned at bottom-right with 16px inset (fixed bottom-4 right-4)."
radius: "Borderless geometric obsidian monolith slabs 28px rounded rectangle silhouette (pure minimalist symmetry, zero notches or camera rings), floating feature callout pills 9999px capsule, bottom-right studio chrome dock 9999px pill, collapsible Controls/Export/Code drawers 20px."
---

# 3D Mobile App Promo Showcase FX — Design System

## Overview
A pure-stage 60fps 3D multi-device mobile app launch showcase motion studio for [BRAND] occupying 85%+ of the viewport on deep obsidian (#06080E) with luminous cyan-violet rim lighting. Three generic borderless obsidian glass slabs (strictly zero commercial smartphone hardware silhouettes) orbit and tilt smoothly in deterministic 3D perspective, mapping three live animated procedural app UI screens alongside a diagonal specular glass sweep, floating feature callout pills ([CALLOUT_ONE], [CALLOUT_TWO], [CALLOUT_THREE]), and a clean studio lockup featuring [BRAND] and [TAGLINE]. Features Play/Pause + timeline scrubbing, optional procedural Web Audio synth rise, Solid Obsidian & Transparent Alpha backdrop modes, live customization, genuine client-side 60fps WebM and 2x PNG exports, and copyable Web Canvas / HyperFrames / Remotion code folded cleanly into a compact bottom-right data-vf-stage-chrome floating dock.

- Audience: Mobile product founders, launch video makers, SaaS marketing teams, and motion engineers creating crisp 3D app showcase sequences directly in the browser.
- Tone: Studio obsidian precision, luminous cyan-violet optical rim lighting, effortless 3D spatial poise, and razor-sharp legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Void Obsidian** `#06080E` — Deep matte obsidian motion stage background occupying 85%+ of the viewport in Solid mode
- **Anodized Monolith Body** `#111622` — Borderless 3D chamfered obsidian slab body and extruded side bevel fill
- **Glass Screen Well** `#0B0F19` — Deep high-contrast procedural app UI screen surface recessed softly inside each slab
- **Luminous Cyan Rim** `#38BDF8` — Primary optical rim highlight ([ACCENT_HEX]), active screen sparklines, specular edge glint, and callout anchor dots
- **Electric Violet Glow** `#8B5CF6` — Secondary studio rim backlight and ambient radial atmospheric halo behind the 3D slab trio
- **Signal Emerald Pulse** `#10B981` — Positive delta badges (+24.8%), live status pulse dots, and confirmation accent inside the procedural app screens
- **Frosted Pill Glass** `#161C2C` — Translucent dark frosted floating feature callout pills and compact bottom-right studio chrome dock
- **Pure Specular White** `#F8FAFC` — Crisp [BRAND] showcase headline, callout labels, and primary tabular metrics inside all three app screens
- **Mist Slate Secondary** `#94A3B8` — Launch [TAGLINE], subtle timecode readout, and secondary screen sub-labels

## Typography
- **Showcase Headline, Floating Feature Callouts & App UI Headers** — Plus Jakarta Sans Variable (OFL), weights 500/600/700/800. Self-host the font files.
- **Tabular Screen Metrics, Timecode & Code Export Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh zero-margin obsidian canvas stage occupying 85%+ of the viewport; generous safe margins around the 3D orbiting slab trio and callout pills on both 1440x900 desktop and 390x844 mobile; compact floating transport/control dock pinned at bottom-right with 16px inset (fixed bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D 3D projective rendering with real 3x3 rotation matrices, layered beveled slab edge extrusion, cyan-violet Fresnel rim highlights, perspective-subdivided high-DPI offscreen app screen textures, volumetric studio backdrop glow, sweeping glass reflections, and frosted floating callout pills. Zero external images, zero stock videos, zero recognizable commercial phone hardware outlines.

## Shapes
- Border radius: Borderless geometric obsidian monolith slabs 28px rounded rectangle silhouette (pure minimalist symmetry, zero notches or camera rings), floating feature callout pills 9999px capsule, bottom-right studio chrome dock 9999px pill, collapsible Controls/Export/Code drawers 20px. (token: `full`)

## Components
- Full-Viewport 60fps 3D Multi-Slab Showcase Stage (Fixed 100vw x 100vh stage scaled crisply with devicePixelRatio (capped at 2x) and 0px overflow. Responsive camera framing scales cleanly between 1440x900 desktop (wide three-slab 3D fan with flanking callout pills) and 390x844 mobile (tighter vertical focal camera keeping all three orbiting slabs and readable callout pills cleanly within mobile safe margins).)
- Floating Bottom-Right Studio Chrome & Transport Pill (data-vf-stage-chrome) (Fixed outer container at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome='true'. Compact 44px high dark frosted pill (bg-[#111622]/88 backdrop-blur-2xl border border-white/12 text-slate-100 rounded-full shadow-2xl px-2.5) with responsive max-w-[calc(100vw-32px)] layout that never overflows 390px mobile.)
- Collapsible Controls, Export & Code Drawers (Anchored at absolute bottom-14 right-0 above the floating chrome pill with widths w-[min(352px,calc(100vw-32px))] (Controls/Export) and w-[min(520px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, dark smoked-glass backdrop-blur-2xl styling, 0px horizontal overflow on 390px mobile.)

## Do's and Don'ts
- Don't: Never draw recognizable commercial smartphone hardware silhouettes—no notches, dynamic islands, branded camera bumps, mute switches, home bars, or simulated mobile OS clock/signal/battery status bars; keep all three floating slabs pure geometric borderless obsidian glass monoliths.
- Don't: Never mention real smartphone makers, mobile operating systems, app marketplaces, or third-party commercial brand names anywhere in copy, labels, presets, or generated code.
- Don't: Do not surround the full-viewport 3D motion canvas with permanent sidebars, top marketing navbars, pricing blocks, hero prose, or stage footers; the motion canvas must dominate 85%+ of the viewport.
- Don't: Always wrap the compact bottom-right floating transport pill and collapsible Controls/Export/Code drawers inside one outer fixed bottom-4 right-4 container bearing data-vf-stage-chrome='true', keeping all drawers collapsed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never on the obsidian studio stage.
- Don't: Do not display any calendar dates, years, or timestamps anywhere on the procedural app screens, callouts, or UI.
- Don't: Do not start Web Audio synthesis before a user click gesture; keep audio muted by default with an obvious toggle.
- Don't: Do not load external fonts, scripts, images, 3D models, or audio files; maintain zero runtime network requests.
- Don't: Do not mock PNG or WebM exports; implement genuine 2x high-DPI Canvas toBlob PNG download and real 60fps captureStream MediaRecorder WebM loop download supporting both Solid Obsidian and Transparent Alpha modes.
- Don't: No competitor names anywhere in copy, code, or metadata, and no source maps in production build (base: './', build.sourcemap: false).

## Motion
- Deterministic 8.0-second seamless loop driven strictly by elapsed time t in renderShowcaseFrame(t): between t=0.00s and t=1.60s the center borderless obsidian slab rises cleanly into hero pitch while left and right slabs glide outward along curved 3D orbital arcs with staggered Z-depth separation.
- Between t=1.60s and t=5.40s all three generic obsidian slabs execute a velvety sinusoidal 3D counter-orbit and tilt (yaw +-22deg, pitch +-10deg, gentle vertical float), continuously transforming depth-sorted perspective-mapped live app screens while a tilted diagonal glass specular sheen glides smoothly across each slab surface.
- Between t=1.40s and t=6.40s three frosted-glass feature callout pills ([CALLOUT_ONE], [CALLOUT_TWO], [CALLOUT_THREE]) enter with staggered spring ease, tracking 3D anchor points beside the slabs via glowing cyan-violet anchor dots and micro hairline connectors.
- Continuously across all 8.0s, procedural offscreen app canvases animate live telemetry inside every slab: smooth sweeping area sparkline on the center slab, pulsing equalizer bar chart on the left slab, and subtle rotating vault confirmation ring on the right slab.
- Between t=6.40s and t=8.00s the callout pills taper cleanly and the orbiting slab formation eases seamlessly back to its exact t=0.00s perspective pose for an invisible endless loop.
- Under prefers-reduced-motion: reduce, auto-playback pauses neatly on the peak 4.20s hero composition with all three slabs fanned and callouts crisp, while manual scrubbing and exports remain 100% live.

## Imagery
100% procedural Canvas 2D 3D projective rendering with real 3x3 rotation matrices, layered beveled slab edge extrusion, cyan-violet Fresnel rim highlights, perspective-subdivided high-DPI offscreen app screen textures, volumetric studio backdrop glow, sweeping glass reflections, and frosted floating callout pills. Zero external images, zero stock videos, zero recognizable commercial phone hardware outlines.

## Tone
Studio obsidian precision, luminous cyan-violet optical rim lighting, effortless 3D spatial poise, and razor-sharp legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-mobile-app-promo-showcase-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
