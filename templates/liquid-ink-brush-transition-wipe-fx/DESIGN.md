---
name: "Liquid Ink Brush Transition Wipe FX"
rounded: "full"
colors:
  warm_xuan_paper: "#F5EFE4"
  rice_paper_cream: "#EBE2D2"
  obsidian_pine_soot: "#171513"
  cinnabar_vermilion: "#B9382C"
  mineral_indigo: "#1A2E44"
  burnished_gold_leaf: "#B88A38"
  xuan_bone_text: "#F7F2E8"
  stone_ink_mist: "#6B6258"
typography:
  scene_b_bold_reveal_headline_scene_a_editorial_serif: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  studio_controls_pigment_chips_drawer_tabs: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  timecode_technical_monospace_subline_code_export: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The calligraphy ink-wash canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with crisp safe margins. On 390x844 mobile and 9:16 vertical mode, Scene B display typography scales smoothly using viewport-proportional font metrics with clean line-wrapping and generous top/bottom padding so text, vermilion chop seal, and bottom control pill never collide or overflow."
radius: "4px traditional crisp seal chop corner rounding, 12px canvas stage frame corners on desktop, 9999px floating corner control pill, 18px collapsible Studio drawer."
---

# Liquid Ink Brush Transition Wipe FX — Design System

## Overview
A pure studio-stage 60fps deterministic (`renderAt(t)`) East-Asian calligraphy ink-wash and liquid brush sweep full-frame video transition studio for [BRAND]. Dynamic multi-bristle procedural ink strokes, dry-brush paper-tooth streaks, capillary ink blooms, and splatter micro-droplets sweep dramatically across warm Xuan rice paper (#F5EFE4) revealing Scene B's bold editorial typography ([SCENE_TITLE]) already by t = 0.5s–0.9s, paired with crisp Web Audio swoosh foley, four editable ink pigments (Obsidian / Vermilion / Indigo / Gold), four sweep directions, Scene Wipe vs. Alpha Transparent Matte toggle, alpha-preserving 60fps WebM & 2x PNG export, Web / HyperFrames / Remotion code tabs, and clean 390px mobile responsiveness.

- Audience: Motion designers, title-sequence creators, indie filmmakers, luxury editorial studios, and creative engineers producing organic ink-wash wipe transitions and transparent video mattes.
- Tone: Neo-Chinese editorial poise, organic sumi-e ink weight, warm Xuan rice-paper tactility, bold high-contrast typography, and calligraphic kinetic grace.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Xuan Paper** `#F5EFE4` — Scene A warm handmade mulberry paper canvas backdrop with procedural fiber threads
- **Rice Paper Cream** `#EBE2D2` — Subtle warm paper edge vignette, misty Scene A mountain wash, and Studio drawer surface
- **Obsidian Pine Soot** `#171513` — Default sumi-e ink brush stroke pigment, deep Scene B lacquer backdrop, and primary editorial ink
- **Cinnabar Vermilion** `#B9382C` — Traditional square chop seal stamp accent, Vermilion ink pigment option (#A62B22), and active focus markers
- **Mineral Indigo** `#1A2E44` — Indigo ink wash pigment preset with deep cerulean wet-edge watercolor halos
- **Burnished Gold Leaf** `#B88A38` — Gold ink pigment preset and delicate metallic ink-flake highlights on dark lacquer
- **Xuan Bone Text** `#F7F2E8` — High-contrast Scene B bold editorial typography revealed inside the dark ink wash
- **Stone Ink Mist** `#6B6258` — Secondary Scene A eyebrow, delicate hairline rules, and muted studio control labels

## Typography
- **Scene B Bold Reveal Headline & Scene A Editorial Serif** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Studio Controls, Pigment Chips & Drawer Tabs** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Timecode, Technical Monospace Subline & Code Export** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The calligraphy ink-wash canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with crisp safe margins. On 390x844 mobile and 9:16 vertical mode, Scene B display typography scales smoothly using viewport-proportional font metrics with clean line-wrapping and generous top/bottom padding so text, vermilion chop seal, and bottom control pill never collide or overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D calligraphy art: cached offscreen warm Xuan paper fibrous grain texture, procedural multi-bristle tapered horsehair strokes with feibai dry-brush streaks, wet capillary edge bleeding blooms, deterministic splatter droplet physics, atmospheric layered shanshui ink-wash mountain ridges, traditional square vermilion seal stamp rendered procedurally, and zero external images or video files.

## Shapes
- Border radius: 4px traditional crisp seal chop corner rounding, 12px canvas stage frame corners on desktop, 9999px floating corner control pill, 18px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Liquid Ink Brush Wipe Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Responsive canvas scales smoothly for 16:9 (default), 1:1, and 9:16; on 390x844 mobile, display typography scales legibly within safe margins with zero overflow or overlap with the floating pill.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with refined hairline borders, translucent paper/ink finish, and zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external image/audio/video assets.
- Don't: Do not mention, imitate, or display any real video editor brands, stock footage sites, or trademarked brush pack names anywhere in copy, comments, or code.
- Don't: Do not leave t = 0.5s–0.9s blank or static; ensure dynamic multi-bristle ink strokes, splatter micro-droplets, and Scene B's bold typography are already sweeping dramatically across the canvas by t = 0.5s–0.9s (initial playback starts at t = 0.62s).
- Don't: Do not display any calendar dates, years, or dated timestamps anywhere on the canvas or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); drive all bristle trajectories, feibai dry-brush gaps, capillary blooms, and splatter droplets deterministically from t so scrubbing and WebM export stay frame-identical.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, documentation prose, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper and expanded Studio drawer.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] strictly inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped headlines, or overlapping mobile drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio foley before a user gesture; start muted by default with an obvious unmute toggle in the floating pill.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 7.5 seconds. Initial live playback starts at t = 0.62s so right from page load and throughout t = 0.5s–0.9s, dynamic multi-bristle calligraphy strokes, dry-brush feibai streaks, capillary ink blooms, and flying splatter micro-droplets are ALREADY sweeping dramatically across the warm Xuan canvas and actively unveiling Scene B's bold [SCENE_TITLE] typography and vermilion seal! When prefers-reduced-motion is active, render cleanly at t = 1.05s showcasing the peak dramatic mid-sweep brush wipe and Scene B typography.
- Opening entrance & brush strike (0.0s to 0.25s): Scene A sits poised on warm Xuan rice paper with soft distant sumi mist while the primary horsehair brush head enters the origin edge with initial wet ink pooling and leading droplet spray.
- Multi-bristle liquid brush sweep & Scene B unmask (0.25s to 1.85s): three overlapping organic curved calligraphic brush passes sweep swiftly across the frame with staggered timing (Primary wide body stroke 0.18s–1.18s, Upper expressive dry-brush sweep 0.34s–1.42s, Lower wet capillary wash 0.46s–1.68s). Each stroke renders 20+ parallel deterministic bristle filaments that fan and taper with nonlinear brush pressure, dry-brush feibai tooth gaps near stroke tails, soft wet-edge radial bleed blooms expanding organically behind the leading edge, and 35+ centrifugal micro-droplets arcing along tangent velocity vectors. Inside the swept composite ink mask, Scene B's bold Cormorant Garamond [SCENE_TITLE] ('SILENT SUMMIT'), spaced [SCENE_SUBLINE], layered misty ink peaks, and vermilion square chop seal reveal cleanly.
- Atmospheric ink-mist hold (1.85s to 5.65s): full Scene B holds with calm neo-Chinese editorial poise as subtle misty ink-wash mountain layers drift gently, fine metallic/ink dust motes float softly, and the vermilion chop seal settles with an authentic crisp press stamp.
- Reverse dry-brush wipe reset (5.65s to 7.50s): a brisk counter-directional dry-brush sweep dissolves Scene B cleanly back into Scene A's warm Xuan rice paper so the 7.5s timeline loops smoothly back to t = 0.0s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D calligraphy art: cached offscreen warm Xuan paper fibrous grain texture, procedural multi-bristle tapered horsehair strokes with feibai dry-brush streaks, wet capillary edge bleeding blooms, deterministic splatter droplet physics, atmospheric layered shanshui ink-wash mountain ridges, traditional square vermilion seal stamp rendered procedurally, and zero external images or video files.

## Tone
Neo-Chinese editorial poise, organic sumi-e ink weight, warm Xuan rice-paper tactility, bold high-contrast typography, and calligraphic kinetic grace.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-ink-brush-transition-wipe-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
