---
name: "Mobile App Download Badge Bounce FX"
rounded: "full"
colors:
  porcelain_daylight: "#F3F6FB"
  azure_refraction: "#DCEBFF"
  apricot_prism: "#FDE6D8"
  cobalt_prism: "#2563EB"
  solar_coral: "#FF5A36"
  obsidian_ink: "#0F172A"
  slate_mist: "#475569"
  frosted_surface: "#FFFFFF"
typography:
  brand_wordmark_and_frosted_badge_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  tagline_micro_pill_overlines_and_studio_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  clip_timecode_qr_metadata_label_and_code_export_snippets: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centered vertical outro composition holds generous optical breathing room (40px+ desktop margins, 20px mobile side padding) with clean spacing between icon, wordmark, tagline, and dual badges. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile)."
radius: "Squircle app icon uses continuous superellipse-style 26% corner radius with layered specular edge; frosted download/QR badges use 20px–9999px sleek pill geometry; floating studio pill uses 9999px radius and collapsible drawer uses 16px soft glass corners."
---

# Mobile App Download Badge Bounce FX — Design System

## Overview
A pure full-viewport 60fps transparent-ready mobile app launch outro motion studio for [BRAND]. Features a glossy squircle app icon bouncing in with damped spring physics and diagonal specular sheen sweep, smooth baseline-masked [BRAND] and [TAGLINE] typography reveal, two trademark-free frosted-glass pill badges ([PRIMARY_BADGE] and [SECONDARY_BADGE] with a procedural QR matrix) entering with staggered spring bounce and subtle cursor shimmer, optional Web Audio glass pop chimes, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Indie app makers, mobile product marketers, motion designers, and content creators needing crisp, trademark-free 60fps app download outro animations and transparent video overlays.
- Tone: Frosted daylight optical glass, tactile, crisp, airy, and precision-minimal.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight** `#F3F6FB` — Primary luminous frosted-daylight studio stage background
- **Azure Refraction** `#DCEBFF` — Soft ambient glass refraction bloom in the upper-left atmosphere
- **Apricot Prism** `#FDE6D8` — Warm counter-balanced optical prism glow in the lower-right atmosphere
- **Cobalt Prism** `#2563EB` — Primary app icon gradient start, active shimmer rim, and studio accent
- **Solar Coral** `#FF5A36` — Secondary energetic prism accent inside the custom app icon glyph and playhead marker
- **Obsidian Ink** `#0F172A` — High-contrast brand wordmark, primary badge labels, and crisp QR matrix modules
- **Slate Mist** `#475569` — Tagline typography, micro badge overlines, and secondary studio captions
- **Frosted Surface** `#FFFFFF` — Translucent frosted pill badge fill (rendered with layered alpha, inner top bevel, and soft drop shadow)

## Typography
- **Brand wordmark and frosted badge titles** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Tagline, micro pill overlines, and studio drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Clip timecode, QR metadata label, and code export snippets** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centered vertical outro composition holds generous optical breathing room (40px+ desktop margins, 20px mobile side padding) with clean spacing between icon, wordmark, tagline, and dual badges. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: soft multi-radial frosted-daylight refraction blooms, subtle architectural dot-glass texture, beveled superellipse app icon with selectable geometric vector emblem (Prism Wave, Orbit Ring, Spark Diamond, Pulse Bars) and specular light sweep, generic minimalist mobile download arrow glyph, crisp deterministic vector QR code matrix with finder patterns, translucent layered glass pill shadows, and sleek cursor shimmer halo.

## Shapes
- Border radius: Squircle app icon uses continuous superellipse-style 26% corner radius with layered specular edge; frosted download/QR badges use 20px–9999px sleek pill geometry; floating studio pill uses 9999px radius and collapsible drawer uses 16px soft glass corners. (token: `full`)

## Components
- Full-Viewport Frosted Daylight Outro Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Composition scales proportionally from viewport dimensions so 1440×900 desktop displays an expansive, high-craft horizontal badge lockup and 390×844 mobile seamlessly stacks the two frosted pills vertically with generous margins, clear legibility, zero cropping, and zero horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guide overlays.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; switches cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not include any real mobile storefront logos, trademarks, store brand names, or proprietary badge artwork anywhere in the canvas, controls, presets, or generated code.
- Don't: Do not draw recognizable commercial smartphone hardware silhouettes or branded device frames.
- Don't: Do not add any top navigation bar, persistent sidebar, marketing copy sections, feature grids, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not display any calendar dates, years, release dates, or wall-clock timestamps anywhere in the UI or canvas (only clip playback timecode like 03.8s / 06.0s).
- Don't: Do not mention any real brands, video editing software names, or competitor platforms anywhere in the UI, code, or generated snippets.
- Don't: Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside renderAt(elapsedSec) — keep the QR matrix, sheen sweep, and spring choreography 100% deterministic for frame-accurate scrubbing and WebM/PNG export.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Don't: Do not allow clipped badges, overlapping text, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps 6.0-second seamless launch outro timeline via renderAt(ctx, width, height, elapsedSec, state): plays smoothly from icon drop to shimmer hold and loops cleanly.
- Act I (0.00s–1.25s) App Icon Spring Drop & Specular Sheen: squircle app icon enters from -44px Y and scale 0.28 with underdamped spring overshoot (peak 1.09 → 0.97 → 1.00) and gentle -7° rotation settle; grounded soft oval shadow scales inversely with height; at 0.55s–1.15s a crisp 45° translucent white specular sheen glides diagonally across the glass icon surface with a faint outer halo ripple.
- Act II (1.00s–2.05s) Wordmark & Tagline Optical Slide: [APP_CATEGORY] micro-pill fades softly, [BRAND] glides upward 24px out of an invisible horizontal clip mask with subtle tracking lock-in (0.04em → -0.02em), followed 160ms later by [TAGLINE] rising 16px with cubic-out ease.
- Act III (1.85s–3.05s) Dual Frosted Badge Staggered Bounce: left badge ([PRIMARY_BADGE] with minimalist vector smartphone-download icon) springs in at 1.85s (scale 0.72 → 1.05 → 1.00, +28px Y → 0) followed 180ms later by right badge ([SECONDARY_BADGE] with procedural vector QR code square) with matching damped spring pop and crisp frost border highlight.
- Act IV (3.05s–5.30s) Subtle Cursor Shimmer & QR Scan Gleam: a refined minimalist glass pointer orb enters softly, sweeps across the Download badge (triggering a diagonal specular glass sweep + 2px magnetic lift detent), then glides to the Scan QR badge (illuminating a crisp cobalt micro scan-bar across the procedural QR matrix) before fading gently into a serene final outro hold.
- Respect prefers-reduced-motion: open directly paused on the signature complete outro frame (elapsedSec = 3.85s) showing icon, wordmark, tagline, and both frosted pills in razor-sharp balance while keeping scrubber and Play button fully interactive.

## Imagery
100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: soft multi-radial frosted-daylight refraction blooms, subtle architectural dot-glass texture, beveled superellipse app icon with selectable geometric vector emblem (Prism Wave, Orbit Ring, Spark Diamond, Pulse Bars) and specular light sweep, generic minimalist mobile download arrow glyph, crisp deterministic vector QR code matrix with finder patterns, translucent layered glass pill shadows, and sleek cursor shimmer halo.

## Tone
Frosted daylight optical glass, tactile, crisp, airy, and precision-minimal.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-app-download-badge-bounce-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
