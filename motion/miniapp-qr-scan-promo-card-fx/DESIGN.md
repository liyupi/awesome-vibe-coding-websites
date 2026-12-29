---
name: "Miniapp QR Scan Promo Card FX"
rounded: "full"
colors:
  daylight_mist_canvas: "#EEF4F7"
  sky_horizon_wash: "#DDF1FA"
  frosted_glass_panel: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  cool_slate_muted: "#475569"
  vivid_emerald_laser: "#10B981"
  luminous_mint_glow: "#34D399"
  refraction_cobalt: "#0EA5E9"
typography:
  display_card_headings: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body_ui_labels: { family: "Inter", weights: [400, 500, 600] }
  technical_payload_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport zero-chrome stage (100vw × 100dvh, overflow hidden) where the animation canvas occupies 100% of the viewport with the hero motion composition framed comfortably inside the central 86% safe area; bottom-right collapsible corner chrome sits 16px inset from viewport edges."
radius: "32px outer frosted promo card, 20px recessed QR matrix well, 22px floating mini-app preview card, 999px CTA and corner chrome pills, 4px softly rounded QR finder modules."
---

# Miniapp QR Scan Promo Card FX — Design System

## Overview
A pure full-viewport 60fps transparent-ready motion studio that renders a frosted-daylight glass QR scan promo card outro for [BRAND], featuring a deterministic procedural QR matrix, vivid emerald laser scanner sweep, synchronized mini-app preview pop-up, synthesized Web Audio scan tones, local 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a compact collapsible corner pill.

- Audience: Video creators, indie makers, mobile product teams, and growth marketers who need crisp animated QR scan outro overlays for launch videos and social reels.
- Tone: Crisp, luminous, tactile, studio-grade frosted daylight glass with energetic emerald scanner precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Mist Canvas** `#EEF4F7` — Primary frosted-daylight studio backdrop in Solid mode, layered with soft sky and mint radial fields
- **Sky Horizon Wash** `#DDF1FA` — Upper-left tonal-expressive daylight atmosphere wash behind the floating frosted glass card
- **Frosted Glass Panel** `#FFFFFF` — Translucent white glass card body (rgba 0.76) with specular 1.5px rim highlight and inner refraction sheen
- **Deep Slate Ink** `#0F172A` — High-contrast primary typography, deterministic QR matrix modules, and crisp viewfinder brackets
- **Cool Slate Muted** `#475569` — Secondary descriptors, micro metadata pills, and drawer form labels
- **Vivid Emerald Laser** `#10B981` — Signature laser scanner beam core, verified lock-on ring, and primary interactive accent
- **Luminous Mint Glow** `#34D399` — Trailing phosphor scan gradient, active dot sparkle, and specular edge refraction bloom
- **Refraction Cobalt** `#0EA5E9` — Secondary cool tonal glow accent balancing the frosted glass card edge and mini-app badge

## Typography
- **Display & Card Headings** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Body & UI Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Technical Payload & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-chrome stage (100vw × 100dvh, overflow hidden) where the animation canvas occupies 100% of the viewport with the hero motion composition framed comfortably inside the central 86% safe area; bottom-right collapsible corner chrome sits 16px inset from viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D rendering with custom layered translucent frosted glass surfaces, diagonal specular glass sheen, radial tonal daylight mist fields, seeded geometric QR matrix, glowing emerald laser sweep, and crisp inline Lucide UI icons inside the collapsible corner drawer. Zero external image or audio files.

## Shapes
- Border radius: 32px outer frosted promo card, 20px recessed QR matrix well, 22px floating mini-app preview card, 999px CTA and corner chrome pills, 4px softly rounded QR finder modules. (token: `full`)

## Components
- Full-Viewport 60fps Motion Canvas Stage (Fixed 100vw × 100dvh full-bleed stage with ResizeObserver-backed high-DPI HTML5 `<canvas>` (dpr clamped 1–2 for real-time 60fps smoothness; exact 2x offscreen resolution for PNG export). Responsive layout math inside renderAt() automatically switches between a horizontal hero composition on desktop (1440×900: main QR card centered-left + popped mini-app preview card floating right with connecting emerald telemetry arc) and a balanced vertical stacked composition on mobile (390×844) with generous safe margins.)
- Collapsible Bottom-Right Stage Chrome Pill (Fixed corner overlay (`position: fixed; right: 16px; bottom: 16px; z-index: 30`) with `data-vf-stage-chrome` on the outer wrapper. Pill height 44px, rounded-full frosted glass surface (`bg-white/82 backdrop-blur-xl border border-slate-900/10 shadow-lg`), with clean 40px+ touch targets on mobile.)
- Controls, Export & Code Drawer Panels (Structured vertical stack inside the 340px frosted popover drawer (on 390px mobile, expands to `calc(100vw - 32px)` width cleanly above the bottom-right pill) with high-contrast slate labels, compact segmented controls, and monospace `<pre>` code viewport.)

## Do's and Don'ts
- Don't: No permanent sidebars, top navigation bars, hero marketing copy, feature grids, or page footers around the motion stage — the full-viewport canvas must occupy 85%+ of the viewport.
- Don't: Always attach the attribute data-vf-stage-chrome to the outer bottom-right floating Controls/Export/Code pill and drawer wrapper so thumbnail captures hide the chrome automatically while keeping live demos interactive.
- Don't: Never place real messaging app, OS, or platform logos or names (such as WeChat, Alipay, Apple, Google, iOS, Android) or commercial smartphone hardware bezels anywhere in the UI, code snippets, or defaults.
- Don't: No calendar years, timestamps, or dates anywhere on the frontend UI.
- Don't: No backend, no external API calls, no CDN scripts or stylesheets, no external image/audio/font URLs, and no source maps in dist/.
- Don't: Never start Web Audio automatically before a user gesture; default to muted and synthesize all scan sounds purely via Web Audio API oscillators and filters.
- Don't: Never open on a blank or invisible frame: initialize playback at t = 2.40s so the frosted glass card, emerald laser beam, and mini-app preview pop-up are immediately crisp and visible on load, and pause on hero frame t = 2.55s when prefers-reduced-motion is enabled.
- Don't: Keep all copy in clean US English, never mention VibeFather in the artwork itself (keep optional [CREDIT] discreetly inside the collapsible drawer), and never mention any competitor or restricted platform names.

## Motion
- Deterministic 5.20s seamless 60fps master cycle driven by renderAt(ctx, width, height, t, state, opts) using analytic spring curves (stiffness 260, damping 22) and smoothstep envelopes.
- Phase 1 (0.00s–0.75s): Frosted glass promo card springs upward from +44px with subtle 3D tilt-settle (0.92 -> 1.00 scale) while tonal daylight light sweeps diagonally across its specular bevel edge.
- Phase 2 (0.75s–2.35s): Four emerald corner reticle brackets expand and lock onto the QR matrix well; the vivid emerald laser beam (#10B981 -> #34D399) sweeps cleanly top-to-bottom and returns mid-frame with trailing phosphor fade and micro shimmer pulses on intersected QR modules.
- Phase 3 (2.15s–4.45s): Scan lock-on ripple radiates from the QR center monogram badge, a verified emerald check chip clicks into place, and the companion mini-app preview card springs out smoothly to the right (or above on narrow 390px mobile viewports) revealing [BRAND], [APP_TAGLINE], instant-open metric badges, and a glowing shimmer across the [CTA_TEXT] pill.
- Phase 4 (4.45s–5.20s): Gentle floating micro-hover hold with soft specular glint sweep, followed by a smooth settle transition back into the next seamless loop.
- Opens on initial load already playing cleanly from t = 2.40s (signature active state with frosted card, active emerald scanner beam, and popped mini-app preview clearly visible immediately) so no first frame is blank; under prefers-reduced-motion, pauses statically at the crisp hero peak frame t = 2.55s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D rendering with custom layered translucent frosted glass surfaces, diagonal specular glass sheen, radial tonal daylight mist fields, seeded geometric QR matrix, glowing emerald laser sweep, and crisp inline Lucide UI icons inside the collapsible corner drawer. Zero external image or audio files.

## Tone
Crisp, luminous, tactile, studio-grade frosted daylight glass with energetic emerald scanner precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/miniapp-qr-scan-promo-card-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
