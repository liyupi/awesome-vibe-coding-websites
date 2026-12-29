---
name: "AI Streaming Prompt Composer"
rounded: "full"
colors:
  midnight_canvas: "#080B14"
  electric_mint: "#14F195"
  signal_coral: "#FF6B4A"
  cobalt_mist: "#3B82F6"
  studio_paper: "#F3F5F9"
  cloud_ice: "#F1F5F9"
  steel_muted: "#94A3B8"
typography:
  display_studio_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  composer_input_streaming_prose: { family: "Inter", weights: [400, 500, 600] }
  code_blocks_telemetry_shortcuts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Focused viewport-first studio rhythm (min-h-dvh flex column with 24px outer padding on desktop, 16px on 390px mobile, compact 56px top bar, centered max-w-[680px] atomic composer stage with comfortable vertical clearance, and compact max-w-[740px] floating control dock)."
radius: "Primary composer outer chassis 24px (rounded-3xl), streaming preview card 20px, attachment chips and model selector pills 9999px full pills, floating model popover 16px, bottom code drawer top corners 24px."
---

# AI Streaming Prompt Composer — Design System

## Overview
A museum-grade standalone atomic UI component studio centered on a single generously scaled, immediately interactive multimodal AI prompt composer for [BRAND], featuring a morphing model selector pill, removable multimodal attachment chips, an animated voice-recording waveform visualizer, live client-side simulated token-streaming reply preview with collapsible reasoning trace, tactile Cmd+Enter send physics, synthesized Web Audio clicks, live backdrop and surface presets, and a slide-up copyable React TSX, Tailwind v4, and shadcn code drawer.

- Audience: AI application engineers, frontend developers, and product designers seeking a drop-in multimodal prompt input and streaming reply component.
- Tone: Precision AI hardware and tactile instrument studio — crisp, responsive, luminous, uncluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Canvas** `#080B14` — Primary dark studio canvas and atmospheric gradient foundation
- **Electric Mint** `#14F195` — Primary luminous accent for active streaming caret, focus rim glow, and live telemetry
- **Signal Coral** `#FF6B4A` — Secondary warm accent for voice recording pulse, waveform peak bars, and stop-stream detent
- **Cobalt Mist** `#3B82F6` — Ambient atmospheric halo companion and syntax keyword tint
- **Studio Paper** `#F3F5F9` — Light gallery backdrop surface with crisp graphite ink (#0F172A)
- **Cloud Ice** `#F1F5F9` — Primary high-contrast body text on dark and gradient backdrops
- **Steel Muted** `#94A3B8` — Secondary labels, token counters, and subtle keyboard shortcut hints

## Typography
- **Display & Studio Headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Composer Input & Streaming Prose** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Code Blocks, Telemetry & Shortcuts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Focused viewport-first studio rhythm (min-h-dvh flex column with 24px outer padding on desktop, 16px on 390px mobile, compact 56px top bar, centered max-w-[680px] atomic composer stage with comfortable vertical clearance, and compact max-w-[740px] floating control dock).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector and canvas studio graphics: geometric [BRAND] emblem SVG, code-drawn miniature architecture preview thumbnail inside the image attachment chip, 32-bar animated voice waveform visualizer, ambient studio light halos, and custom syntax-highlighted code view. Zero external images or raster downloads.

## Shapes
- Border radius: Primary composer outer chassis 24px (rounded-3xl), streaming preview card 20px, attachment chips and model selector pills 9999px full pills, floating model popover 16px, bottom code drawer top corners 24px. (token: `full`)

## Components
- Minimal Studio Top Bar (Compact 56px centered header (max-w-6xl w-full) rendered in adaptive translucent glass. On 390px mobile, gracefully wraps into a tidy two-row alignment keeping all buttons >= 40px touch height with zero horizontal overflow.)
- Centered Multimodal Composer & Live Streaming Stage (Flex-1 vertically and horizontally centered stage keeping both the live streaming reply card and the flagship prompt composer cleanly balanced above the fold at 1440x900 and cleanly stacked with full readability at 390x844 mobile. StudioBackdrop behind the stage projects Electric Mint (#14F195) and Cobalt Mist (#3B82F6) volumetric light orbs plus an ultra-faint coral warm edge in Gradient mode, deep architectural obsidian in Dark mode, and clean crisp light gallery depth in Light mode.)
- Surface Variant Presets & Live Prop Control Dock (Centered floating panel (max-w-[740px] w-full) adapting surface contrast across Gradient, Dark, and Light backdrops. Desktop displays a 4-pill preset strip above a balanced single control row; 390px mobile arranges presets in a 2x2 grid above stacked touch-friendly controls with zero horizontal overflow.)
- Slide-Up Copyable Code Drawer & Minimal Footer (Bottom sheet drawer (max-w-4xl mx-auto rounded-t-3xl max-h-[72vh] flex flex-col) with soft backdrop scrim, sticky tab header and copy button, and horizontally scrollable JetBrains Mono code viewer. Dismisses cleanly via Escape, scrim click, or close icon.)

## Do's and Don'ts
- Don't: Never write any external CDN URL (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in HTML, TypeScript, CSS, comments, or inside the copyable code strings rendered in the Code Export Drawer.
- Don't: Never use href='./' on placeholder or non-navigating links; use href='#' with preventDefault() or semantic <button> elements.
- Don't: Never display real AI company names, commercial LLM names, trademarked assistant logos, or real brand names anywhere in the model list, code snippets, or UI copy.
- Don't: Never display calendar years, timestamps with dates, or copyright years anywhere in the studio UI, attachment metadata, or footer.
- Don't: Never render the word 'VibeFather' anywhere inside the demo UI, simulated responses, copyable code snippets, or footer.
- Don't: Never build a full multi-page chat app with left conversation history sidebars, login screens, pricing grids, or marketing landing sections — keep it strictly a single centered atomic 1-component studio.
- Don't: Never call real backend APIs or external LLM endpoints; simulate all token streaming, reasoning traces, and voice transcription cleanly on the client.
- Don't: Never load external audio files; synthesize optional subtle Web Audio clicks purely in code after a user gesture with an always-visible mute/unmute toggle.
- Don't: Never emit source maps in production (sourcemap: false) and ensure zero console errors or horizontal overflow at 1440x900 desktop and 390x844 mobile.
- Don't: Never hide above-the-fold elements with clip-path or opacity: 0 waiting for IntersectionObserver; the composer and preview card must render immediately visible on first paint.

## Motion
- Tactile Cmd+Enter / Ctrl+Enter submission physics: outer composer chassis executes a subtle 0.992 spring compression detent accompanied by a single electric-mint border sheen sweep while the Send icon morphs smoothly into a rotating Stop-stream button.
- Smooth token-by-token simulated streaming cadence controlled in real time by the Stream Speed prop (20-140 tok/s) with slight natural cadence jitter, glowing mint block caret, and collapsible spring-animated Reasoning Trace accordion.
- Morphing model selector pill using Framer Motion layout animations so pill width, accent dot color, and popover open/close glide organically with zero layout jump.
- Live 32-bar procedural SVG/Canvas voice waveform oscillating smoothly via requestAnimationFrame harmonic synthesis during simulated voice capture, fading seamlessly back to text on commit.
- Optional subtle Web Audio API synthesized mechanical clicks (keycap detent on Cmd+Enter, soft chime on stream completion, crisp tick on preset switch) initialized strictly after user gesture with visible top-bar mute toggle, plus full prefers-reduced-motion compliance.

## Imagery
100% code-drawn vector and canvas studio graphics: geometric [BRAND] emblem SVG, code-drawn miniature architecture preview thumbnail inside the image attachment chip, 32-bar animated voice waveform visualizer, ambient studio light halos, and custom syntax-highlighted code view. Zero external images or raster downloads.

## Tone
Precision AI hardware and tactile instrument studio — crisp, responsive, luminous, uncluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-streaming-prompt-composer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
