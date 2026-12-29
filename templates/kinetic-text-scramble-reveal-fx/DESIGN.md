---
name: "Kinetic Text Scramble Reveal FX"
rounded: "full"
colors:
  deep_obsidian: "#06080D"
  titanium_white: "#F8FAFC"
  emerald_signal: "#10B981"
  mint_incandescent: "#6EE7B7"
  cipher_slate: "#334155"
  graphite_panel: "#0E131D"
  steel_border: "#1E293B"
typography:
  locked_display_headline: { family: "Space Grotesk", weights: [600, 700] }
  cipher_matrix_telemetry_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
  floating_chrome_ui_sans: { family: "Inter", weights: [400, 500, 600] }
spacing: "Pure uniform 100vw x 100vh obsidian stage with generous optical negative space. Centered typography zone occupies max-width 1120px (with 24px horizontal padding on 390px mobile) framed subtly by four delicate 12px corner hairline brackets around the decode field. Floating corner chrome pill sits fixed 16px inset from bottom-right."
radius: "Full-bleed borderless canvas stage; subtle 6px radius on the micro status pill; 9999px capsule radius on the bottom-right chrome pill; 16px radius on the expanded popover drawer."
---

# Kinetic Text Scramble Reveal FX — Design System

## Overview
A zero-chrome deep obsidian precision studio stage showcasing a frontier-SaaS character matrix cipher decode headline animation with a luminous emerald cursor sweep, monospace-to-display-sans glyph lock-in, hover rescramble ripples, deterministic 60fps window.__vfRenderAt(t) playback, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Developer-tool founders, front-end engineers, product designers, and motion editors who want a crisp, immediately reusable cipher-decode headline effect for landing pages or product videos.
- Tone: Technical, crisp, high-precision, modern dark-mode frontier SaaS.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian** `#06080D` — Pure uniform full-viewport studio stage background
- **Titanium White** `#F8FAFC` — Crisp decoded Space Grotesk display characters after lock-in
- **Emerald Signal** `#10B981` — Primary luminous vertical cursor sweep beam and active cipher glyphs
- **Mint Incandescent** `#6EE7B7` — High-intensity lock-in flash halo and bright core of the scanning caret
- **Cipher Slate** `#334155` — Dimmed pre-decode placeholder glyph matrix and subtle 12px corner reticle brackets
- **Graphite Panel** `#0E131D` — Floating corner chrome pill and expanded Customize/Code popover surface
- **Steel Border** `#1E293B` — Crisp 1px borders separating controls, tabs, and code view inside the drawer

## Typography
- **Locked Display Headline** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Cipher Matrix & Telemetry Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.
- **Floating Chrome UI Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure uniform 100vw x 100vh obsidian stage with generous optical negative space. Centered typography zone occupies max-width 1120px (with 24px horizontal padding on 390px mobile) framed subtly by four delicate 12px corner hairline brackets around the decode field. Floating corner chrome pill sits fixed 16px inset from bottom-right.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp 2D canvas vector typography, luminous radial/linear gradient scan beams, delicate 1px corner registration ticks, and subtle synchronized monospace progress bar drawn purely in code. Zero external images or SVG downloads.

## Shapes
- Border radius: Full-bleed borderless canvas stage; subtle 6px radius on the micro status pill; 9999px capsule radius on the bottom-right chrome pill; 16px radius on the expanded popover drawer. (token: `full`)

## Components
- Pure Obsidian Stage & Cipher Decode Typography Canvas (Fixed 100vw x 100vh full-bleed canvas container on #06080D (overflow hidden, touch-action: none). Responsive font scaling (clamp equivalent computed per viewport width from 84px on 1440px desktop down to 36px on 390px mobile) guarantees balanced 2-line composition with zero clipping or horizontal overflow.)
- Floating Corner Stage Chrome Pill & Drawer (Fixed bottom: 16px; right: 16px; z-index: 50; max-width: calc(100vw - 32px) with attribute data-vf-stage-chrome. Popover opens 10px above the capsule with max-height min(74vh, 560px) and clean internal scroll.)

## Do's and Don'ts
- Don't: No permanent top navigation bars, sidebars, marketing paragraphs, pricing cards, or footers surrounding the stage.
- Don't: Never omit data-vf-stage-chrome on the outermost bottom-right floating controls wrapper and its popover drawer.
- Don't: Never start at t=0 with blank text or 100% illegible scrambled characters; open mid-decode (~72% decoded) so both the crisp headline and active emerald decode caret are immediately unmistakable.
- Don't: Never use unsupported Unicode symbols or emoji in the cipher charset that can render as missing-glyph tofu boxes; stick to clean ASCII/hex/technical symbols supported by JetBrains Mono.
- Don't: No external CDN fonts, external image URLs, third-party scramble libraries, backend calls, analytics, or source maps in dist/.
- Don't: Never mention real brands, competitor names, or calendar years in headlines, code snippets, or labels.
- Don't: Never open the Customize, Export, or Code popover by default on initial page load.

## Motion
- Deterministic 7.5s seamless 3-headline loop (2.5s per phrase) exposed via window.__vfRenderAt(t) with a phase offset so t=0 opens mid-heroic-decode (~72% through phrase 1's decode wave: leading words locked crisp in Space Grotesk titanium white, glowing emerald cursor bar sweeping through the final word, remaining glyphs actively decoding in bright JetBrains Mono cipher characters).
- Per-phrase choreography: 0.0s-1.15s crisp left-to-right cipher decode wave with an emerald vertical beam + trailing radial bloom (each character cycles through seeded ASCII/hex symbols at 28Hz for 180ms before snapping into display sans with a 200ms mint-to-white chromatic flash), 1.15s-2.15s razor-sharp locked hold with subtle traveling specular sheen and live blinking terminal cursor, 2.15s-2.50s brisk outward de-cipher sweep preparing the next phrase.
- Interactive hover rescramble: hovering any glyph fires a smooth localized 4-character cipher ripple around the pointer that settles cleanly back into crisp display sans over 360ms; clicking anywhere on the headline triggers an immediate full-width emerald scan replay.
- 220ms cubic-bezier(0.22, 1, 0.36, 1) transitions on the floating Customize, Export, and Code drawer.
- prefers-reduced-motion: holds cleanly at the crisp illuminated t=0 showcase frame while keeping hover feedback, manual scrubbing, and local export fully interactive.

## Imagery
100% crisp 2D canvas vector typography, luminous radial/linear gradient scan beams, delicate 1px corner registration ticks, and subtle synchronized monospace progress bar drawn purely in code. Zero external images or SVG downloads.

## Tone
Technical, crisp, high-precision, modern dark-mode frontier SaaS.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-text-scramble-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
