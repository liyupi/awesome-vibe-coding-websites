---
name: "Animated Star Rating Review Ticker FX"
rounded: "full"
colors:
  warm_linen_canvas: "#F6F1E9"
  apricot_bloom: "#FBE5C8"
  frosted_milk_glass: "#FFFDF9"
  burnished_gold: "#F5A623"
  champagne_glint: "#FEF1A8"
  deep_espresso_ink: "#1D1712"
  warm_umber: "#6B5D51"
  verified_sage: "#168557"
  obsidian_glass: "#0A0C12"
typography:
  rolling_score_odometer_and_featured_editorial_quote: { family: "Fraunces", weights: [500, 600, 700] }
  review_ticker_blurbs_author_names_badges_and_studio_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  playback_timecode_rating_precision_readouts_and_code_export: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Zero-chrome full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion canvas area. Centered vertical composition maintains clean generous breathing room around the star crest, featured glass card, and bottom review ticker ribbon across 1440×900 desktop and 390×844 mobile. Collapsible control pill pinned 16px bottom-right on desktop (12px inset bottom bar on <640px mobile)."
radius: "Tactile humanist glass geometry: 24px corners on the hero frosted quote card, 16px on ticker review pills, 9999px full pills on rating tally badge and studio control bar, and 14px on the collapsible studio drawer."
---

# Animated Star Rating Review Ticker FX — Design System

## Overview
A pure full-viewport 60fps social-proof star rating slam and animated frosted-glass review ticker motion studio for [BRAND]. Features five faceted metallic gold stars dropping sequentially with spring bounce and pentatonic Web Audio chimes, a rolling tabular score odometer locking onto [RATING_SCORE] / 5.0 with [REVIEW_COUNT], a floating frosted-glass featured quote card, a continuous seamless review ticker ribbon, transparent/solid backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code export.

- Audience: Performance marketers, SaaS founders, video editors, and creative developers producing high-conversion 60fps social-proof clips, ad overlays, and app launch reels.
- Tone: Warm humanist SaaS, tactile frosted glass, luminous metallic gold, poised, and trustworthy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Canvas** `#F6F1E9` — Default warm humanist studio canvas backdrop with soft daylight ambience
- **Apricot Bloom** `#FBE5C8` — Soft radial ambient warmth behind the floating frosted glass centerpiece
- **Frosted Milk Glass** `#FFFDF9` — Translucent glass review card fill and crisp top-edge specular border highlight
- **Burnished Gold** `#F5A623` — Primary faceted metallic star body, sparkle glints, and warm metallic specular tone
- **Champagne Glint** `#FEF1A8` — Star upper bevel highlight facet and animated diagonal metallic sheen reflection
- **Deep Espresso Ink** `#1D1712` — High-contrast rolling score odometer numerals, featured quote text, and author name
- **Warm Umber** `#6B5D51` — Secondary review count caption, ticker metadata, and subtle control labels
- **Verified Sage** `#168557` — Verified customer check seal, subtle trust pill indicator, and positive badge tint
- **Obsidian Glass** `#0A0C12` — Alternate Obsidian Gold dark glass preset backdrop for nocturnal ad reels

## Typography
- **Rolling score odometer and featured editorial quote** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Review ticker blurbs, author names, badges, and studio UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Playback timecode, rating precision readouts, and code export** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Zero-chrome full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion canvas area. Centered vertical composition maintains clean generous breathing room around the star crest, featured glass card, and bottom review ticker ribbon across 1440×900 desktop and 390×844 mobile. Collapsible control pill pinned 16px bottom-right on desktop (12px inset bottom bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: 10-facet beveled metallic gold star geometry with animated sheen masks, frosted translucent glass cards with multi-layer soft shadows and 1px specular rim strokes, procedural warm-palette monogram avatars, emerald verified check seals, radial sparkle glints, and crisp optical serif + sans typography.

## Shapes
- Border radius: Tactile humanist glass geometry: 24px corners on the hero frosted quote card, 16px on ticker review pills, 9999px full pills on rating tally badge and studio control bar, and 14px on the collapsible studio drawer. (token: `full`)

## Components
- Full-Viewport Star Rating & Glass Review Ticker Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Canvas scales star dimensions, glass card width, multi-line wrapped quote typography, and ticker ribbon proportionally so both 1440×900 desktop and 390×844 mobile look editorial, balanced, and uncropped with zero horizontal overflow. Supports Full Bleed, 16:9 Ad, 1:1 Square, and 9:16 Reel safe-frame framing.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on its outer container. Pill stays compact (<= 46px tall) on desktop and snaps into a neat bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with smooth internal scroll) and dismisses via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not add any top navigation bar, persistent sidebar, marketing copy sections, pricing tables, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not mention any real review platforms, app stores, hardware makers, or commercial brands anywhere in the UI, sample quotes, badges, or exported code.
- Don't: Do not display any calendar dates, years, or relative timestamps (such as '2 days ago') anywhere on review cards or UI controls — only clip playback timecode like 02.8s / 08.0s.
- Don't: Do not load any external images, portraits, fonts, sound effects, or CDN scripts; everything must bundle locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside the render loop — keep renderAt(elapsedSec) strictly deterministic for smooth scrubbing and frame-accurate WebM/PNG export.
- Don't: Do not autoplay Web Audio chimes on page load; create and resume AudioContext strictly on explicit user toggle and guard against duplicate chimes while scrubbing.
- Don't: Do not leave low contrast on the studio pill when toggling between light Warm Linen and dark Obsidian Gold presets, or allow clipped text / horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps choreographed sequence over loop duration (default 8.0s, selectable 6s / 8s / 10s): 0.00s–1.35s sequential 5-star slam, 1.10s–2.20s rolling odometer lock-in + metallic sheen sweep, 1.85s–7.35s featured frosted quote card spring entrance + continuous smooth horizontal review ticker glide, and 7.35s–8.00s graceful wrap.
- Sculpted star impact physics: each of the 5 bevel-faceted gold stars enters at 180ms intervals with damped spring scale overshoot (0.20 → 1.24 → 0.96 → 1.00), subtle tilt settle (-14° → 0°), soft expanding golden halo ring, and 6 seeded metallic glint sparkles bursting cleanly around the star tips.
- Precision rolling score odometer: vertical digit drums spin smoothly through intermediate values with crisp vertical clip masking and settle cleanly onto [RATING_SCORE] (fractional star clip matches exact decimals like 4.7 or 4.9), accompanied by a smooth left-to-right champagne sheen sweep gliding across all five stars.
- Frosted glass quote pop-in: the hero customer review card rises 28px into place on a soft cubic-bezier spring with animated double-quote flourish and subtle upward floating parallax breath during hold.
- Continuous seamless glass ticker ribbon: five original mini review pills glide horizontally at constant velocity with soft alpha edge feathering and modulo wrap so loop boundaries remain completely seamless.
- Respect prefers-reduced-motion: pause cleanly at the hero settled showcase frame (t = 3.2s with all 5 stars gleaming, odometer locked on [RATING_SCORE], featured glass card visible, and ticker framed symmetrically) while keeping manual scrubbing and Play responsive.

## Imagery
100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: 10-facet beveled metallic gold star geometry with animated sheen masks, frosted translucent glass cards with multi-layer soft shadows and 1px specular rim strokes, procedural warm-palette monogram avatars, emerald verified check seals, radial sparkle glints, and crisp optical serif + sans typography.

## Tone
Warm humanist SaaS, tactile frosted glass, luminous metallic gold, poised, and trustworthy.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-star-rating-review-ticker-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
