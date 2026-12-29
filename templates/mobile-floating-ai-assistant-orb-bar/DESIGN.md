---
name: "Mobile Floating AI Assistant Orb Bar"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  deep_glass_chassis: "#111520"
  elevated_chip_slate: "#1A2030"
  specular_rim: "#2A344B"
  iridescent_cyan: "#38E8FF"
  luminous_violet: "#8B5CF6"
  aurora_magenta: "#F472B6"
  mint_signal: "#34D399"
  frost_white: "#F8FAFC"
  muted_mist: "#94A3B8"
typography:
  streaming_transcript_chip_labels_assistant_ui: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
  audio_telemetry_readouts_latency_badge_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone assistant widget width max-w-[404px] w-full, internal card padding 18px, pill bar height 64px, suggestion chip height 36px with >= 44px touch targets on primary orb and action buttons."
radius: "Expanded transcript panel 28px (rounded-[28px]), morphing waveform bar full pill (9999px), compact floating orb perfect circle (9999px), suggestion chips full pill (9999px), corner Controls/Code pill full pill (9999px)."
---

# Mobile Floating AI Assistant Orb Bar — Design System

## Overview
A standalone, zero-chrome dark luminous AI voice orb and morphing prompt pill component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features a breathing layered iridescent plasma orb that morphs smoothly via spring physics between a compact floating orb pill and an expanded frosted-glass listening waveform bar with live simulated streaming transcript, quick suggestion chips, inline prompt typing, and synthesized Web Audio chimes.

- Audience: Mobile product designers, AI interface engineers, and frontend teams prototyping voice-first assistant bars and morphing command primitives.
- Tone: Luminous, serene, tactile, responsive, and zero-clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090A0E` — Pure zero-chrome dark studio backdrop
- **Deep Glass Chassis** `#111520` — Expanded assistant panel and frosted waveform bar fill
- **Elevated Chip Slate** `#1A2030` — Quick-suggestion chip and inline keyboard input well
- **Specular Rim** `#2A344B` — 1px luminous glass border and hairline inner highlight
- **Iridescent Cyan** `#38E8FF` — Primary plasma orb ribbon, active waveform peaks, and live pulse indicator
- **Luminous Violet** `#8B5CF6` — Secondary iridescent mesh core and mid-band equalizer gradient
- **Aurora Magenta** `#F472B6` — Warm chromatic edge refraction inside the breathing orb
- **Mint Signal** `#34D399` — Response-ready status dot and copied confirmation tint
- **Frost White** `#F8FAFC` — Streaming transcript copy, primary action icons, and key metric highlights
- **Muted Mist** `#94A3B8` — Secondary status labels, chip rest text, and prompt placeholder

## Typography
- **Streaming transcript, chip labels & assistant UI** — Plus Jakarta Sans Variable (OFL), weights 400/500/600/700. Self-host the font files.
- **Audio telemetry readouts, latency badge & code drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone assistant widget width max-w-[404px] w-full, internal card padding 18px, pill bar height 64px, suggestion chip height 36px with >= 44px touch targets on primary orb and action buttons.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn dark optical glass and procedural luminous plasma orb graphics using HTML Canvas/CSS conic gradients, crisp specular rim shadows, animated SVG/CSS waveform equalizer bars, and Lucide vector icons. Zero raster images or external files.

## Shapes
- Border radius: Expanded transcript panel 28px (rounded-[28px]), morphing waveform bar full pill (9999px), compact floating orb perfect circle (9999px), suggestion chips full pill (9999px), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) showcasing ONLY the standalone floating AI orb bar widget centered cleanly (max-w-[404px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Live Streaming Transcript & Suggestion Card (Rounded 28px translucent card (#111520 at 86% opacity with backdrop-blur-xl and 1px #2A344B specular border) stacked 12px above the morphing bar; fixed min-height prevents vertical jump while text streams.)
- Morphing Luminous Orb & Waveform Dock (Centered morphing Motion container transitioning cleanly between a 72x72px circular floating orb dock and a 100% width x 64px pill bar with 10px internal padding and 44px minimum touch targets.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark frosted popover drawers (w-[336px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered floating orb bar widget.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the obsidian canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, or status bar around the component.
- Don't: Do NOT mention any real voice assistant, AI company, operating system, hardware, or competitor brand names anywhere in copy, comments, or code.
- Don't: Do NOT show any calendar dates, quarters, or years anywhere on the frontend UI.
- Don't: Do NOT request browser microphone permissions or call external APIs, external fonts, CDN scripts, or remote audio files — simulate voice waveforms locally and synthesize audio purely via Web Audio API.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Iridescent orb renders layered rotating plasma ribbons on HTML Canvas (or GPU-composited blurred gradient layers) breathing gently at 0.28Hz in idle and accelerating smoothly to 0.85Hz with subtle radial pulse in active listening mode
- Tapping the orb morphs cleanly between the compact 72px floating orb pill and the full 404px active listening waveform bar using Motion layout springs (stiffness 380, damping 30, mass 0.8)
- 18 symmetrical vertical waveform equalizer bars animate smoothly at 60fps in listening mode using organic multi-sine amplitude envelopes, contract into a calm wave ripple during thinking, and rest cleanly when answered
- Simulated voice transcript and assistant reply stream word-by-word at 48ms intervals with a soft luminous caret fade and staggered suggestion chip entrance (40ms step)
- All motion respects prefers-reduced-motion by pausing orb rotation and waveform oscillation while preserving crisp instant state transitions

## Imagery
100% pure code-drawn dark optical glass and procedural luminous plasma orb graphics using HTML Canvas/CSS conic gradients, crisp specular rim shadows, animated SVG/CSS waveform equalizer bars, and Lucide vector icons. Zero raster images or external files.

## Tone
Luminous, serene, tactile, responsive, and zero-clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-floating-ai-assistant-orb-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
