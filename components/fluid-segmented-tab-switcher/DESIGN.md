---
name: "Fluid Segmented Tab Switcher"
rounded: "full"
colors:
  pure_pitch_obsidian: "#040507"
  recessed_track_well: "#0B0E14"
  liquid_capsule_glass: "#1A202C"
  optical_specular_white: "#F8FAFC"
  recessed_platinum_ink: "#8B95A7"
  canvas_cyan_accent: "#38BDF8"
  motion_violet_accent: "#A78BFA"
  tokens_amber_accent: "#FBBF24"
  ship_emerald_accent: "#34D399"
  titanium_graphite_finish: "#0D1117"
  deep_indigo_void_finish: "#070916"
  studio_porcelain_finish: "#F7F8FA"
typography:
  tab_labels_drawer_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_descriptions: { family: "Inter", weights: [400, 500, 600] }
  micro_status_telemetry_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh single-stage composition centering one sculptural floating liquid-pill unit at ~60% viewport width on 1440×900 desktop (width clamp(660px, 60vw, 880px), chassis height 80px with 8px inner track padding so the active capsule sits 64px tall); adapts gracefully on 390×844 mobile into a full-bleed floating rounded-[28px] unit (width calc(100vw - 24px)) housing the 4-tab pill track directly above an integrated 38px synchronized micro-status bar inside the same continuous obsidian glass shell with 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill."
radius: "Full pill capsules (9999px) for the desktop chassis, sliding liquid highlight capsule, inline micro-status pill, and bottom-right floating corner pill; 28px continuous shell radius on compact mobile (<640px); 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer."
---

# Fluid Segmented Tab Switcher — Design System

## Overview
A pure-stage minimalist atomic UI component studio showcasing one generously scaled (~60% viewport width on desktop) sculptural floating liquid-pill segmented tab switcher for [BRAND] dead-center on a pure deep pitch obsidian (#040507) 100dvh canvas: velocity-aware spring overshoot sliding highlight capsule with directional liquid stretch, optical specular top rim refraction, smooth icon-and-label morphing across four workspace views (Canvas, Motion, Tokens, Ship), a compact synchronized micro-status pill nestled right inside the floating unit, gesture-gated Web Audio tactile click acoustics, and one compact collapsed bottom-right floating pill opening unified Controls (4 finishes, live spring sliders, SFX toggle) and a 1-click Copy TSX drawer.

- Audience: [AUDIENCE] crafting high-precision dark and light workspace toolbars, view switchers, and tactile segmented controls in React 19 and Tailwind CSS 4.
- Tone: Machined, nocturnal, optical-glass crisp, and physically damped — like an anodized aluminum and sapphire rotary control floating in dark studio air.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Pitch Obsidian** `#040507` — Default full-bleed 100dvh pitch-black studio canvas with zero visual noise
- **Recessed Track Well** `#0B0E14` — Deep machined interior channel of the floating liquid-pill chassis with inner top shadow depth
- **Liquid Capsule Glass** `#1A202C` — Elevated sliding active highlight capsule base layered with translucent mercury-glass sheen and crisp top edge catch
- **Optical Specular White** `#F8FAFC` — Active tab label ink, crisp specular rim highlight peak, and primary drawer headings (>18:1 contrast on #040507)
- **Recessed Platinum Ink** `#8B95A7` — Inactive tab labels, secondary popover metadata, and monospace readout captions (>5.8:1 WCAG AA contrast)
- **Canvas Cyan Accent** `#38BDF8` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Canvas view
- **Motion Violet Accent** `#A78BFA` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Motion view
- **Tokens Amber Accent** `#FBBF24` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Tokens view
- **Ship Emerald Accent** `#34D399` — Mode-specific optical rim refraction tint and pulsing micro-status dot for the Ship view
- **Titanium Graphite Finish** `#0D1117` — Alternate brushed dark graphite studio canvas paired with #161C26 track and crisp cool silver specular rim
- **Deep Indigo Void Finish** `#070916` — Alternate twilight obsidian studio canvas paired with #11152B track and #818CF8 cobalt-violet optical rim
- **Studio Porcelain Finish** `#F7F8FA` — Alternate daylight high-contrast studio finish paired with #E8ECF2 recessed track, #FFFFFF elevated pill capsule, and #0F172A deep ink

## Typography
- **Tab Labels & Drawer Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls & Descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Micro-Status Telemetry & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh single-stage composition centering one sculptural floating liquid-pill unit at ~60% viewport width on 1440×900 desktop (width clamp(660px, 60vw, 880px), chassis height 80px with 8px inner track padding so the active capsule sits 64px tall); adapts gracefully on 390×844 mobile into a full-bleed floating rounded-[28px] unit (width calc(100vw - 24px)) housing the 4-tab pill track directly above an integrated 38px synchronized micro-status bar inside the same continuous obsidian glass shell with 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted optical dark-glass geometry, layered CSS specular gradients, recessed bezel shadows, and crisp Lucide vector glyphs — zero photographs, zero raster images, and zero external URLs.

## Shapes
- Border radius: Full pill capsules (9999px) for the desktop chassis, sliding liquid highlight capsule, inline micro-status pill, and bottom-right floating corner pill; 28px continuous shell radius on compact mobile (<640px); 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer. (token: `full`)

## Components
- Pure Pitch Obsidian Canvas & Sculptural Floating Liquid-Pill Switcher (Full-bleed 100dvh flexbox stage centering the floating unit horizontally and vertically with abundant pitch-black negative space around it. On desktop (>=768px), the continuous rounded-full unit spans clamp(660px, 60vw, 880px) at 80px height, combining the 4 equal-rhythm segmented tabs on the left (~70% width) with a subtle 1px vertical optical hairline divider and the synchronized micro-status pill nestled seamlessly on the right (~30% width). On mobile (390×844), the continuous rounded-[28px] floating shell fits calc(100vw - 24px) with a crisp 4-tab rounded-full track on top (compact icon + concise label, 44px+ hit height, zero wrapping or clipping) and the integrated synchronized micro-status pill cleanly centered inside the lower half of the same floating chassis, maintaining 0px horizontal overflow.)
- Synchronized Inline Micro-Status Pill (Inline recessed pill inside the continuous floating switcher chassis (h-[46px] px-4 rounded-full on desktop; h-[36px] w-full justify-between px-3.5 rounded-full inside the mobile shell footer strip) using tabular JetBrains Mono numerals so width never jitters during transitions.)
- Bottom-Right Collapsed Floating Pill (Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-white/12 bg-[#0D1117]/75 backdrop-blur-xl shadow-[0_10px_32px_rgba(0,0,0,0.55)] adapting smoothly when switched to Studio Porcelain finish.)
- Floating Controls Glass Popover (Fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]. Dismisses cleanly on Escape or clicking outside.)
- Copy TSX Slide-Over Code Drawer (Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent backdrop scrim; header bar shows 'FluidSegmentedTabs.tsx', 1-click Copy TSX button, and Close button above a cleanly scrollable monospace code viewport.)

## Do's and Don'ts
- Don't: Do NOT render any full-width top navbar, studio header, permanent open multi-row control/preset panel, permanent open code bar, or footer anywhere on the live stage.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Don't: Do NOT add duplicate theme or dark/light toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Don't: Do NOT use real brand names, trademarks, proprietary app icons, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in the UI or data.
- Don't: Do NOT load any external CDN stylesheets, scripts, analytics, audio files, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT use real external URLs on interactive elements; use native button elements for tabs and controls, and href='#' only if an anchor element is ever needed.
- Don't: Do NOT initialize or trigger Web Audio before the first user pointer or keyboard gesture, and never ship external .mp3 or .wav files.
- Don't: Do NOT show keyboard shortcut hints on touch devices — hide .kbd-hint with @media (hover: none), (pointer: coarse).
- Don't: Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the floating tab switcher behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) inside the standalone FluidSegmentedTabs component or exported Copy TSX module.
- Don't: Do NOT include any backend code, API calls, source maps, or restricted third-party UI kit code.

## Motion
- Velocity-aware spring overshoot capsule: real-time Hooke's-law spring solver (default stiffness 320, damping 24, mass 1) drives sliding capsule translateX and width; peak horizontal travel velocity dynamically elongates scaleX (up to 1.14x) and subtly compresses scaleY (down to 0.92x) for fluid mercury-pill momentum before settling with a crisp elastic overshoot detent.
- Optical specular top rim refraction: a 1px luminous hairline gradient along the upper outer shell and inner capsule top edge dynamically tracks the active capsule center and blends with pointer X position at 60fps via CSS custom properties (--rim-x, --capsule-x), subtly tinted by the active tab's accent color.
- Synchronized icon + label morphing: selecting a tab triggers a crisp 220ms spring micro-pop and stroke-emphasis morph on its Lucide glyph (Layers for Canvas, Sparkles/Activity for Motion, Sliders/SwatchBook for Tokens, Rocket/Send for Ship), smoothly intensifies label luminance and optical weight, and softly scales down inactive icons to 0.94.
- Inline micro-status vertical cross-roll: changing tabs smoothly rolls the integrated micro-status readout vertically (10px translateY + opacity crossfade in 180ms) while shifting the pulsing status dot and subtle outer ambient bloom underneath the chassis to match the active mode color.
- Gesture-gated tactile click SFX: Web Audio API synthesizes a dual-stage optical detent click (filtered micro-transient burst + subtle pitch-stepped harmonic body rising softly across tabs 1→4) strictly initialized on first user interaction, with instant mute toggle in Controls.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, velocity stretch, spring overshoot, and ambient pulse loops deactivate cleanly in favor of crisp 120ms direct state transitions.

## Imagery
100% code-crafted optical dark-glass geometry, layered CSS specular gradients, recessed bezel shadows, and crisp Lucide vector glyphs — zero photographs, zero raster images, and zero external URLs.

## Tone
Machined, nocturnal, optical-glass crisp, and physically damped — like an anodized aluminum and sapphire rotary control floating in dark studio air.

---
— Prompt by VibeFather · https://vibefather.ai/t/fluid-segmented-tab-switcher · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
