---
name: "3D Floating Credit Card Unbox FX"
rounded: "none"
colors:
  void_obsidian: "#05070C"
  monolith_slate: "#111622"
  brushed_titanium: "#2A3346"
  luminous_cyan: "#38BDF8"
  fintech_indigo: "#6366F1"
  palladium_gold: "#E6C98F"
  titanium_pearl: "#F1F5F9"
  telemetry_mist: "#8B99B5"
typography:
  card_brand_mark_tier_badge_and_floating_caption: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_drawer_controls_and_secondary_labels: { family: "Inter", weights: [400, 500, 600] }
  engraved_member_serial_clip_timecode_and_code_export: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centered floating 3D card and dark monolith podium preserve generous upper/lower headroom (48px+ desktop margins, 20px mobile side padding) so the full 360° rotating corners never clip on either 1440×900 desktop or 390×844 mobile. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile)."
radius: "ISO ID-1 metal card features crisp precision 4.8% rounded corners with beveled luminous edge highlight; monolith slit uses sharp 2px architectural machining; floating studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners."
---

# 3D Floating Credit Card Unbox FX — Design System

## Overview
A pure full-viewport 60fps 3D floating brushed-titanium fintech card unboxing and holographic light-sweep motion studio for [BRAND]. Features a dark minimalist monolith slit igniting with a volumetric light beam, a true 3D perspective-projected metallic card rising smoothly out of the slit and spinning cleanly to reveal extruded glowing metallic edges, precision EMV chip, holographic sheen sweep, customizable [CARDHOLDER] and [TIER_TITLE] engravings (zero real payment network marks or calendar expiry dates), optional Web Audio cinematic synth swell, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Fintech founders, neobank brand teams, motion designers, and creative developers needing cinematic, trademark-free 60fps 3D metal card reveal videos and transparent overlay exports.
- Tone: Precision dark SaaS, luminous fintech luxury, sculptural titanium, cinematic, and razor-sharp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#05070C` — Deep fintech studio chamber backdrop and monolith core shadow
- **Monolith Slate** `#111622` — Minimalist architectural podium block and brushed dark titanium base
- **Brushed Titanium** `#2A3346` — Mid-tone anisotropic metallic card surface with machined grain
- **Luminous Cyan** `#38BDF8` — Incandescent monolith slit beam, glowing card rim catchlight, and primary studio accent
- **Fintech Indigo** `#6366F1` — Secondary iridescent holographic sweep spectrum and overhead ambient keylight
- **Palladium Gold** `#E6C98F` — Precision beveled EMV smart chip contacts and warm metallic highlight edge
- **Titanium Pearl** `#F1F5F9` — Laser-etched [BRAND], [CARDHOLDER], and sharp specular edge glint
- **Telemetry Mist** `#8B99B5` — Subtle [CARD_SERIES], floating [CAPTION], and control pill secondary typography

## Typography
- **Card brand mark, tier badge, and floating caption** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio drawer controls and secondary labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Engraved member serial, clip timecode, and code export** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centered floating 3D card and dark monolith podium preserve generous upper/lower headroom (48px+ desktop margins, 20px mobile side padding) so the full 360° rotating corners never clip on either 1440×900 desktop or 390×844 mobile. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: dark obsidian chamber lighting cone, precision coordinate micro-grid, matte-obsidian monolith plinth with glowing horizontal aperture and volumetric light beam, seeded ambient light dust particles, true 3D perspective-projected dual-face brushed-titanium metal card with anisotropic grain texture, micro-guilloche wave lines, beveled Palladium Gold EMV chip, contactless wave glyph, invented dual-prism geometric vault mark, extruded glowing metallic rim slices, and dynamic prismatic holographic sheen.

## Shapes
- Border radius: ISO ID-1 metal card features crisp precision 4.8% rounded corners with beveled luminous edge highlight; monolith slit uses sharp 2px architectural machining; floating studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners. (token: `none`)

## Components
- Full-Viewport 3D Titanium Card Unbox Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Perspective focal length and card scale adapt cleanly to viewport min(width, height) so both 1440×900 desktop and 390×844 mobile showcase the full monolith plinth, volumetric light beam, and full 360-degree rotating card corners with zero clipping, crisp text readability, and zero horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guides.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; switches cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not include any real payment network logos, bank trademarks, fintech brand names, or proprietary card layouts anywhere on the card, controls, presets, or generated code.
- Don't: Do not display any card expiry dates, valid-thru month/year numbers (e.g. 08/29), calendar dates, years, or wall-clock timestamps anywhere on the card face or UI — use only abstract edition labels like SERIES IX and clip playback timecode like 05.9s / 08.0s.
- Don't: Do not add any top navigation bar, persistent sidebar, marketing copy sections, pricing cards, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not mention any real brands, video editing software names, or competitor platforms anywhere in the UI, code, or generated snippets.
- Don't: Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside renderAt(elapsedSec) — keep dust motes, metallic grain, 3D card kinematics, and holographic light sweeps 100% deterministic.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Don't: Do not allow clipped 3D card corners, unreadable card text, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps 8.0-second seamless unboxing sequence via renderAt(ctx, width, height, elapsedSec, state): plays continuously through monolith ignition, card extraction, 360° levitation spin, holographic light sweep, and hero hold.
- Act I (0.00s–1.35s) Monolith Slit Ignition: matte-obsidian architectural plinth sits softly lit in the lower third; its centered horizontal aperture blooms from 0 to full luminous cyan-indigo intensity, projecting an upward translucent volumetric light curtain and awakening 32 seeded drifting metallic dust motes.
- Act II (1.10s–2.85s) Precision Card Emergence (Unbox): the 3D brushed-titanium card ascends smoothly from inside the slit (strictly clipped below the slit plane during extraction) with exponential ease-out vertical lift, flaring a razor-sharp horizontal rim highlight as its lower bevel clears the glowing aperture.
- Act III (2.65s–5.70s) 3D Levitation Spin & Holographic Foil Sweep: floating effortlessly above the illuminated slit, the card pitches to -14° and completes a silky 360° yaw rotation showcasing extruded metallic edge thickness, back-face satin titanium finish and security prism, and front-face engraved EMV chip, accompanied by a broad diagonal prismatic cyan-indigo-champagne holographic sheen sweeping dynamically with the surface normal.
- Act IV (5.70s–7.30s) Iconic Hero Hold & Rim Catchlight: card glides into a poised 3/4 floating showcase angle (yaw -18°, pitch -11°, gentle 5px harmonic float) while a secondary precision light glint travels across the Palladium Gold EMV chip and glowing edge rim, accompanied by the clean fade-in of [CAPTION] below the monolith.
- Act V (7.30s–8.00s) Cinematic Reset: smooth pitch leveling and gentle luminance taper for seamless loop continuity; prefers-reduced-motion opens directly paused on the iconic floating 3/4 hero frame (elapsedSec = 5.95s) with full monolith glow, holographic sheen, and razor-sharp card engravings.

## Imagery
100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: dark obsidian chamber lighting cone, precision coordinate micro-grid, matte-obsidian monolith plinth with glowing horizontal aperture and volumetric light beam, seeded ambient light dust particles, true 3D perspective-projected dual-face brushed-titanium metal card with anisotropic grain texture, micro-guilloche wave lines, beveled Palladium Gold EMV chip, contactless wave glyph, invented dual-prism geometric vault mark, extruded glowing metallic rim slices, and dynamic prismatic holographic sheen.

## Tone
Precision dark SaaS, luminous fintech luxury, sculptural titanium, cinematic, and razor-sharp.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-floating-credit-card-unbox-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
