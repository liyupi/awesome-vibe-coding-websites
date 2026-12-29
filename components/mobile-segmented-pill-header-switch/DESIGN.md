---
name: "Mobile Segmented Pill Header Switch"
rounded: "full"
colors:
  studio_porcelain: "#F5F6F8"
  optical_frost_surface: "#FFFFFF"
  frosted_rail_well: "#E9EDF4"
  slate_ink: "#0F172A"
  cool_slate_muted: "#5B6578"
  cobalt_glacier: "#2563EB"
  coral_pulse: "#F43F5E"
  smoked_obsidian_stage: "#090A0E"
typography:
  component_ui_segment_labels: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  code_drawer_numeric_telemetry: { family: "JetBrains Mono Variable", weights: [400, 500] }
spacing: "Viewport-centered single-stage flex layout (min-h-[100dvh], p-4 on mobile 390px, p-8 on desktop 1440px) with zero page scroll. Main component assembly capped at max-w-[440px] w-full; pill track height 52px with 4px inner padding, 44px minimum touch target height per segment, 14px vertical gap to the compact contextual preview tray."
radius: "Outer frosted header capsule 28px (rounded-[28px]), segmented rail full pill (9999px), gliding thumb full pill (9999px), compact preview card 22px, corner floating chrome pills full pill (9999px)."
---

# Mobile Segmented Pill Header Switch — Design System

## Overview
A standalone, zero-chrome frosted glass mobile segmented pill header component for [BRAND] centered on a clean studio backdrop. Features a spring-gliding translucent pill thumb across four view modes ([SEGMENT_LABELS]), subtle active icon morphs, an interactive unread pulse dot, an integrated frosted-light/smoked-dark surface toggle, optional Web Audio mechanical tick feedback, and a floating bottom-right Controls & Code corner pill.

- Audience: Product designers, frontend engineers, and design-system authors inspecting or copying a high-craft mobile navigation primitive.
- Tone: Crisp, tactile, precision-crafted, calm, and zero-clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain** `#F5F6F8` — Default zero-chrome studio stage background in daylight mode
- **Optical Frost Surface** `#FFFFFF` — Translucent glass header shell and gliding active pill thumb (at 76%–92% opacity with backdrop blur)
- **Frosted Rail Well** `#E9EDF4` — Recessed segmented track behind the sliding translucent pill thumb
- **Slate Ink** `#0F172A` — Primary active label text, crisp icons, and high-contrast headings
- **Cool Slate Muted** `#5B6578` — Inactive segment labels and subtle secondary metadata
- **Cobalt Glacier** `#2563EB` — Primary active icon tint, focus outlines, and interactive mode badges
- **Coral Pulse** `#F43F5E` — Animated unread notification dot and live attention indicator
- **Smoked Obsidian Stage** `#090A0E` — Alternate dark glass stage canvas when the component theme toggle is switched to smoked dark

## Typography
- **Component UI & segment labels** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Code drawer & numeric telemetry** — JetBrains Mono Variable (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Viewport-centered single-stage flex layout (min-h-[100dvh], p-4 on mobile 390px, p-8 on desktop 1440px) with zero page scroll. Main component assembly capped at max-w-[440px] w-full; pill track height 52px with 4px inner padding, 44px minimum touch target height per segment, 14px vertical gap to the compact contextual preview tray.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn glassmorphism, precision CSS multi-layer shadows, specular rim gradients, crisp inline/Lucide vector icons, and subtle SVG micro-sparklines inside the compact preview tray. Zero raster images or external files.

## Shapes
- Border radius: Outer frosted header capsule 28px (rounded-[28px]), segmented rail full pill (9999px), gliding thumb full pill (9999px), compact preview card 22px, corner floating chrome pills full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the centered mobile segmented pill header assembly at generous studio scale (desktop scale ~1.08 via responsive width up to 440px, 390px mobile full-width with 16px side breathing room and 0px horizontal overflow).)
- Frosted Mobile Segmented Pill Header (Single floating frosted-glass capsule (max-w-[440px] w-full, backdrop-blur-2xl, layered top specular rim highlight, soft ambient elevation shadow). Inside, the 4-tab segmented track uses an equal-width 4-column CSS grid (min-h-[46px], p-1, rounded-full) so each tap target exceeds 44px height and never wraps or overflows at 390px width.)
- Synchronized Compact Frosted View Strip (Compact fixed-height (~176px) frosted glass card matching the header's corner radius and specular border so switching segments produces zero vertical layout jump on desktop or 390px mobile.)
- Floating Corner Controls & Code Chrome (Wrapper strictly positioned fixed bottom-4 right-4 z-50 with data-vf-stage-chrome attribute. Popover drawers open upward above the pill (max-w-[calc(100vw-32px)] w-[340px] for Controls, w-[460px] max-w-[calc(100vw-32px)] for Code) with crisp frosted styling and Escape/backdrop dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, top navigation bar, marketing description paragraph, feature list, or visible page footer around the studio stage — keep the viewport a pure zero-chrome studio stage.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit directly on the studio canvas; keep the [CREDIT] link exclusively inside the collapsible Controls drawer.
- Don't: Do NOT draw a fake phone bezel, notch, status bar clock, or proprietary hardware frame around the component.
- Don't: Do NOT use any real brand names, operating system names, or competitor names anywhere in copy, code comments, or labels.
- Don't: Do NOT display any calendar dates or years anywhere on the frontend UI.
- Don't: Do NOT load external fonts, CDN scripts, remote audio files, or external network requests — synthesize all UI ticks locally with the Web Audio API and bundle all fonts via Fontsource.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.

## Motion
- Active pill thumb uses Motion layoutId spring transition (default Snappy: stiffness 460, damping 34, mass 0.78; user-selectable Silky and Crisp presets in Controls) with subtle specular sheen sweep on settle
- Each segment icon performs a 180ms spring scale-and-stroke morph (1.0 -> 1.12 -> 1.0, stroke weight shift and subtle inner fill reveal) when transitioning into active state
- Unread pulse dot breathes gently (scale 1.0 to 1.25 soft halo ring over 2200ms) and collapses with a 200ms spring pop when all unread items in the active preview strip are tapped
- Surface theme toggle smoothly crossfades backdrop, glass tint, border luminance, and shadow depth over 260ms while morphing the sun/moon glyph
- All motion respects prefers-reduced-motion by switching spring glides and morphs to instant crisp opacity transitions

## Imagery
100% pure code-drawn glassmorphism, precision CSS multi-layer shadows, specular rim gradients, crisp inline/Lucide vector icons, and subtle SVG micro-sparklines inside the compact preview tray. Zero raster images or external files.

## Tone
Crisp, tactile, precision-crafted, calm, and zero-clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-segmented-pill-header-switch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
