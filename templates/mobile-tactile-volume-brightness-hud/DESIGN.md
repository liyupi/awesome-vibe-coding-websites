---
name: "Mobile Tactile Volume Brightness HUD"
rounded: "full"
colors:
  deep_slate_edge: "#1A212D"
  refractive_slate_mid: "#2F3B4E"
  frosted_glass_well: "#232C3B"
  specular_glass_rim: "#6B7C96"
  porcelain_fill: "#F8FAFC"
  solar_amber: "#F59E0B"
  acoustic_cyan: "#38BDF8"
  graphite_ink: "#0F172A"
  mist_telemetry: "#CBD5E1"
typography:
  slider_labels_preset_pills_hud_headings: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  live_tabular_percentages_db_nit_readouts_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Dual vertical glass slider HUD chassis max-w-[356px] w-full, internal padding 22px, two thick vertical glass pills (width 124px on mobile / 132px on desktop, height 276px on mobile / 296px on desktop) separated by 20px gap with full touch-action: none drag surface."
radius: "Outer translucent HUD frame 38px (rounded-[38px]), thick vertical glass pill sliders 34px (rounded-[34px]), internal active level fill matches 34px outer mask via overflow-hidden, audio toggle & preset chips full pill (9999px), corner Controls/Code pill full pill (9999px)."
---

# Mobile Tactile Volume Brightness HUD — Design System

## Overview
A standalone, zero-chrome tactile vertical glass volume and brightness slider HUD component for [BRAND] centered on a moody soft refractive slate gradient studio canvas. Features two thick frosted-glass vertical pill sliders with volume-preserving rubber-band stretch at 0% and 100%, continuously morphing inline SVG sun and speaker icons, subtle pitch-mapped Web Audio API feedback ticks, ambient backdrop luminance response, and crisp live tabular percentage readouts.

- Audience: Interaction designers, mobile UI engineers, and design-system teams building tactile glass control primitives with realistic physical drag feel.
- Tone: Tactile, optical, industrial-precision, fluid, and quietly expressive.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Slate Edge** `#1A212D` — Outer refractive studio gradient anchor keeping edges calm and grounded
- **Refractive Slate Mid** `#2F3B4E` — Soft optical slate studio gradient center behind the translucent glass HUD
- **Frosted Glass Well** `#232C3B` — Translucent recessed pill slider well with heavy backdrop blur and inner depth shadow
- **Specular Glass Rim** `#6B7C96` — 1px luminous upper/outer edge refraction rim on glass pills and HUD dock
- **Porcelain Fill** `#F8FAFC` — Bright frosted-daylight active level fill inside both vertical pill sliders
- **Solar Amber** `#F59E0B` — Warm optical luminescence accent on the animated brightness sun rays and backlight bloom
- **Acoustic Cyan** `#38BDF8` — Precision industrial audio accent on active speaker sound waves and dB readout
- **Graphite Ink** `#0F172A` — High-contrast morphing icon strokes and percentage digits over the bright Porcelain Fill
- **Mist Telemetry** `#CBD5E1` — Secondary slider captions, micro-detent scale ticks, and muted state indicators

## Typography
- **Slider labels, preset pills & HUD headings** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Live tabular percentages, dB/nit readouts & code drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Dual vertical glass slider HUD chassis max-w-[356px] w-full, internal padding 22px, two thick vertical glass pills (width 124px on mobile / 132px on desktop, height 276px on mobile / 296px on desktop) separated by 20px gap with full touch-action: none drag surface.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn translucent optical frosted glass with multi-layered specular inset rim borders, smooth soft refractive slate ambient gradient caustics, machined industrial micro-ticks, and custom animated inline SVG sun/speaker icons. Zero raster images or external files.

## Shapes
- Border radius: Outer translucent HUD frame 38px (rounded-[38px]), thick vertical glass pill sliders 34px (rounded-[34px]), internal active level fill matches 34px outer mask via overflow-hidden, audio toggle & preset chips full pill (9999px), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Refractive Slate Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the centered vertical glass HUD unit (max-w-[356px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Dual Vertical Frosted Glass Sliders & Rubber-Band Physics (Two equal-width vertical pill columns (grid-cols-2 gap-5) inside a rounded-[38px] frosted glass dock with crisp bottom captions ([BRIGHTNESS_LABEL] and [VOLUME_LABEL]) and >= 44px touch targets on mute/audio controls.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark frosted popover drawers (w-[336px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered vertical glass HUD.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the refractive slate canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, or status bar around the HUD component.
- Don't: Do NOT mention any real mobile operating system, smartphone manufacturer, proprietary system panel, or competitor brand names anywhere in copy, comments, or code.
- Don't: Do NOT show any calendar dates or years anywhere on the frontend UI.
- Don't: Do NOT load external fonts, wallpaper bitmaps, CDN scripts, remote audio files, or network APIs — synthesize all pitch ticks locally with the Web Audio API and bundle fonts via Fontsource.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Direct vertical pointer drag updates slider fill height smoothly at 60fps while applying calibrated rubber-band overscroll physics past 0% and 100%: capsule stretches vertically up to scaleY 1.075, pinches horizontally to scaleX 0.945 (volume-preserving squish), shifts 10px in the pull direction anchored to the opposite edge, and snaps back on release via Motion spring (stiffness 460, damping 24, mass 0.7)
- Custom inline SVG sun icon continuously scales ray length, rotates smoothly across 0deg to 60deg proportional to brightness (0%–100%), and blends softly into a dim low-light core below 12%
- Custom inline SVG speaker icon progressively fades and expands 1, 2, and 3 acoustic wave arcs across volume thresholds (1%–33%, 34%–66%, 67%–100%) and draws an animated diagonal mute slash with a subtle 220ms horizontal jiggle at 0%
- Crossing every 5% detent plays a soft pitch-mapped Web Audio API glass tick (280Hz at low levels rising cleanly to 780Hz at 100%), plus a subtle damped low thump when hitting 0% or 100% bounds
- All spring stretch, ray rotation, and canvas backlight transitions respect prefers-reduced-motion by suppressing rubber-band distortion while preserving crisp direct scrubbing

## Imagery
100% pure code-drawn translucent optical frosted glass with multi-layered specular inset rim borders, smooth soft refractive slate ambient gradient caustics, machined industrial micro-ticks, and custom animated inline SVG sun/speaker icons. Zero raster images or external files.

## Tone
Tactile, optical, industrial-precision, fluid, and quietly expressive.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-tactile-volume-brightness-hud · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
