---
name: "Glass Chat Typing Reply Demo FX"
rounded: "full"
colors:
  obsidian_stage: "#06070B"
  frosted_slate_glass: "#101420"
  elevated_panel_glass: "#181F30"
  electric_cyan: "#38BDF8"
  signal_indigo: "#818CF8"
  telemetry_emerald: "#34D399"
  porcelain_text: "#F3F6FB"
  cool_slate: "#94A3B8"
typography:
  ui_streaming_copy_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  metrics_timecode_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100svh motion stage occupying 90%+ of viewport area; centered frosted-glass chat workspace sized cleanly up to 740px wide on desktop and dynamically inset with 16px horizontal safe margins on 390px mobile and 9:16 vertical reels so wrapped prompt lines, reply copy, and metric pills never clip."
radius: "24px outer frosted glass workspace shell, 18px user bubble and structured AI reply card, 16px glowing prompt composer, 999px key metric pills and compact bottom-right floating control bar."
---

# Glass Chat Typing Reply Demo FX — Design System

## Overview
A full-viewport 60fps deterministic motion studio occupying 85%+ of the viewport, presenting a frosted-glass dark SaaS AI chat prompt-and-streaming-reply demo over a deep precision obsidian canvas (#06070B) with true alpha-transparent toggle. Choreographs user prompt keystroke typing into a glowing glass composer, message submit transition, three pulsing thinking dots, and token-by-token structured answer streaming with glowing key metric pills, mini latency bars, and tactile synthesized Web Audio keystrokes. Includes compact bottom-right Play/Pause, timeline scrubber, live prompt/reply Controls drawer, watermark-free 60fps WebM and 2x PNG export, and tabbed Web / HyperFrames / Remotion code export.

- Audience: AI SaaS founders, developer-tool marketers, motion designers, and product teams crafting crisp assistant workflow demo clips.
- Tone: Precision dark SaaS engineering, luminous optical glass, crisp and focused.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#06070B` — Deep precision dark solid background behind subtle atmospheric radial glow; cleared to true alpha in Transparent mode.
- **Frosted Slate Glass** `#101420` — Primary translucent smoked-glass chat stage container with crisp top specular rim bevel.
- **Elevated Panel Glass** `#181F30` — Nested frosted surfaces for the structured AI answer card, key metric pills, and glowing prompt composer.
- **Electric Cyan** `#38BDF8` — Signature composer active halo, live streaming token caret beam, and primary technical focus accent.
- **Signal Indigo** `#818CF8` — Luminous user message bubble gradient tint, pulsing thinking dots highlight, and sparkline chart bar accent.
- **Telemetry Emerald** `#34D399` — Positive delta metric pill glow (-38%), live engine status beacon, and verified completion chip.
- **Porcelain Text** `#F3F6FB` — High-contrast crisp typography for user prompt, answer headline, and tabular metric values.
- **Cool Slate** `#94A3B8` — Secondary captions, model engine pill, reasoning telemetry, and subtle composer hint text.

## Typography
- **UI & Streaming Copy Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Metrics & Timecode Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100svh motion stage occupying 90%+ of viewport area; centered frosted-glass chat workspace sized cleanly up to 740px wide on desktop and dynamically inset with 16px horizontal safe margins on 390px mobile and 9:16 vertical reels so wrapped prompt lines, reply copy, and metric pills never clip.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic high-DPI Canvas craftsmanship: layered frosted dark-glass surfaces with translucent inner bevel gradients, subtle ambient sapphire/cyan radial depth aura, custom geometric workspace emblem (zero commercial OS window traffic-light dots), glowing composer border beam, animated 4-bar latency mini visualization, and fine architectural dot matrix at 4% opacity. Zero external images or audio files.

## Shapes
- Border radius: 24px outer frosted glass workspace shell, 18px user bubble and structured AI reply card, 16px glowing prompt composer, 999px key metric pills and compact bottom-right floating control bar. (token: `full`)

## Components
- Full-Viewport 60fps Glass Chat Motion Stage (Fixed full-viewport container `fixed inset-0 w-screen h-svh overflow-hidden flex items-center justify-center` housing the responsive high-DPI `<canvas>` filling the stage (or cleanly letterboxed to 16:9 / 1:1 / 9:16 when an explicit export aspect preset is selected in Controls).)
- Compact Bottom-Right Studio Transport, Controls, Export & Code Chrome (Floating bottom-right bar `fixed bottom-4 right-4 left-4 sm:left-auto z-40` with `data-vf-stage-chrome`, sleek single-row dark frosted pill on desktop and clean compact wrap on 390px mobile with zero horizontal overflow; popover drawers anchored `fixed bottom-[72px] right-4` with `max-w-[min(420px,calc(100vw-32px))]` (`min(560px, calc(100vw - 32px))` for Code) and `max-h-[70vh] overflow-y-auto`.)

## Do's and Don'ts
- Don't: Never use any real AI lab, chatbot, model provider, or SaaS brand names or logos anywhere in copy, code, or sample prompts.
- Don't: Never draw recognizable desktop OS window traffic-light buttons or commercial phone/laptop device bezels around the chat card.
- Don't: Never surround the motion stage with permanent marketing hero copy, top navigation bars, sidebars, or visible page footers; place the [CREDIT] link strictly inside the collapsible Controls drawer.
- Don't: Always include the attribute data-vf-stage-chrome on the fixed bottom-right floating transport/Controls/Export/Code wrapper so automated thumbnail and hover-video capture stays 100% pure.
- Don't: Never leave the canvas blank or faded out during t=0.0s–1.5s; ensure a clearly composed, high-contrast frosted-glass chat hero frame is visibly active at t=0.8s–1.5s.
- Don't: Never allow wrapped prompt text, streaming reply copy, or metric pills to clip off-screen on 390x844 mobile or 9:16 portrait frames.
- Don't: Never display any calendar date or four-digit year anywhere in chat headers, timestamps, telemetry, or controls.
- Don't: Never mention any competitor names anywhere in copy, tabs, or source files.
- Don't: No backend, no external APIs, no CDN scripts or remote fonts, no source maps in dist/, and zero console errors on desktop 1440x900 and mobile 390x844.

## Motion
- Seamless 9.0-second 60fps deterministic loop driven purely by renderAt(t): fast crisp keystroke typing into glowing composer (t=0.0s–0.85s), tactile Send detent and user bubble lift (t=0.85s–1.10s), three pulsing glass thinking dots with spectral reasoning shimmer (t=0.95s–1.65s), token-by-token structured answer card streaming with glowing caret, animated 4-bar sparkline, and spring-popped metric pills (t=1.55s–6.85s), and editorial specular sheen hold (t=6.85s–9.0s) wrapping cleanly back to t=0.0s.
- Clearly composed hero composition already vivid at t=0.8s–1.5s: the full smoked-glass dark SaaS stage, glowing composer, submitted indigo-glass user bubble, animated three-dot thinking pulse, and opening structured reply shimmer are immediately legible with zero blank canvas.
- Elastic spring overshoot easing on user bubble entrance, thinking dot wave oscillation (120deg phase offsets), smooth cubic-out bar chart growth, and subtle diagonal specular reflection sweep across the glass card surface.
- Optional Web Audio API synthesizes subtle tactile mechanical keystrokes synced to character indices during typing, a soft crisp send chime at t=0.85s, and delicate micro-ticks as key metric pills pop in (muted until user click).

## Imagery
100% deterministic high-DPI Canvas craftsmanship: layered frosted dark-glass surfaces with translucent inner bevel gradients, subtle ambient sapphire/cyan radial depth aura, custom geometric workspace emblem (zero commercial OS window traffic-light dots), glowing composer border beam, animated 4-bar latency mini visualization, and fine architectural dot matrix at 4% opacity. Zero external images or audio files.

## Tone
Precision dark SaaS engineering, luminous optical glass, crisp and focused.

---
— Prompt by VibeFather · https://vibefather.ai/t/glass-chat-typing-reply-demo-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
