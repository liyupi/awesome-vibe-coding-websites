---
name: "3D Specular Membership Card"
rounded: "full"
colors:
  obsidian_void: "#070912"
  electric_cyan: "#22D3EE"
  prismatic_violet: "#7C3AED"
  champagne_gold: "#F4C97A"
  gallery_alabaster: "#EEF2F9"
  frost_mist: "#F4F7FC"
  slate_muted: "#94A3B8"
typography:
  display_card_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_ui_controls: { family: "DM Sans", weights: [400, 500, 600] }
  serial_numbers_props_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport-locked studio composition (min-h-dvh flex column with generous breathing room around the centered card: 24px outer padding on desktop, 16px on 390px mobile, compact 56px top bar, centered flexible stage with at least 40px vertical clearance above and below the card, and compact 680px max-width control dock)."
radius: "Card outer radius 24px (rounded-3xl) with nested 12px micro-chip inlays; floating studio toolbar and control dock 18px; segmented backdrop pills and finish swatches 9999px full pills; bottom code drawer top corners 24px."
---

# 3D Specular Membership Card — Design System

## Overview
A museum-grade standalone atomic UI component studio centered on one generously scaled, immediately interactive 3D optical glass and brushed-metal membership card for [BRAND], complete with spring-damped cursor tilt, prismatic holographic foil sheen, 180-degree flip-to-back animation, live backdrop and finish customizers, synthesized Web Audio detents, and a slide-up copyable React TSX, Tailwind v4, and shadcn code drawer.

- Audience: Frontend developers, design engineers, and product designers seeking a drop-in tactile 3D membership pass or digital credential component.
- Tone: Precision optical hardware studio — crisp, tactile, uncluttered, gallery-grade.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#070912` — Primary dark studio canvas and ambient gradient base
- **Electric Cyan** `#22D3EE` — Primary optical caustic glow, specular highlight rim, and active control indicator
- **Prismatic Violet** `#7C3AED` — Secondary studio ambient halo and holographic foil refraction band
- **Champagne Gold** `#F4C97A` — Warm brushed-metal metallic accent and Solar Amber foil sheen
- **Gallery Alabaster** `#EEF2F9` — Light studio backdrop surface with high-contrast slate ink (#0E1320)
- **Frost Mist** `#F4F7FC` — Primary high-contrast typography on dark and ambient studio canvases
- **Slate Muted** `#94A3B8` — Secondary micro-labels, telemetry readouts, and keyboard hint badges

## Typography
- **Display & Card Wordmark** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI & Controls** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Serial Numbers, Props & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-locked studio composition (min-h-dvh flex column with generous breathing room around the centered card: 24px outer padding on desktop, 16px on 390px mobile, compact 56px top bar, centered flexible stage with at least 40px vertical clearance above and below the card, and compact 680px max-width control dock).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn optics: multi-layer CSS 3D surfaces, procedural inline SVG micro-grain and guilloche security lattice overlays, geometric hexagonal metallic contact chip SVG, procedural optical verification matrix SVG on the back face, and cursor-reactive conic/radial specular shaders. Zero external images or raster bitmaps.

## Shapes
- Border radius: Card outer radius 24px (rounded-3xl) with nested 12px micro-chip inlays; floating studio toolbar and control dock 18px; segmented backdrop pills and finish swatches 9999px full pills; bottom code drawer top corners 24px. (token: `full`)

## Components
- Minimal Studio Top Bar (Fixed-height (56px) full-width max-w-6xl centered floating header row with translucent backdrop-blur glass surface tailored to the active backdrop theme. On 390px mobile, collapses gracefully into two clean rows or wraps title and segmented switcher with >= 40px touch targets and zero horizontal overflow.)
- Centered 3D Specular Card Stage (Flex-1 centered hero stage filling the core viewport above the fold. Behind the card, StudioBackdrop renders two lush luminous ambient orbs (Electric Cyan #22D3EE and Prismatic Violet #7C3AED in Gradient mode, deep architectural graphite spotlight in Dark mode, soft cool daylight vignette in Light mode) plus an ultra-subtle radial dot grid so translucent glass refraction pops immediately. Beneath the card, an elliptical soft drop shadow shifts opposite the tilt vector to ground the floating object in physical space.)
- Material Presets & Live Prop Control Dock (Centered floating panel (max-w-[740px] w-full) using frosted architectural glass that adapts contrast seamlessly across Gradient, Dark, and Light backdrops. On desktop, presets sit in a clean 4-pill flex bar above a 3-column slider grid; on 390px mobile, presets arrange cleanly in a 2x2 grid above stacked full-width sliders with large 44px-tall touch tracks.)
- Slide-Up Copyable Code Drawer & Minimal Footer (Bottom sheet overlay (max-w-4xl mx-auto rounded-t-3xl max-h-[72vh] flex flex-col) with dimmed backdrop scrim, sticky tab header + copy button, and horizontally scrollable JetBrains Mono code viewport. Closes cleanly on Escape, scrim click, or close icon.)

## Do's and Don'ts
- Don't: Never write any external CDN URL (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in HTML, TypeScript, CSS, comments, or even inside the copyable code snippets shown in the Code Export Drawer.
- Don't: Never use href='./' on non-navigating placeholder or reset links; use href='#' with preventDefault() or native <button> elements.
- Don't: Never display calendar years, expiration dates, issue dates, or copyright years anywhere on the card front, back, telemetry, controls, or footer.
- Don't: Never include real credit card network marks, bank logos, recognizable commercial payment hardware silhouettes, 16-digit payment numbers, or real company/brand names.
- Don't: Never render the word 'VibeFather' anywhere inside the demo UI, card metadata, code snippets, or page copy.
- Don't: Never build a bloated multi-section marketing landing page, pricing grid, testimonials, or multi-card gallery — keep the experience strictly a single centered atomic 1-component studio.
- Don't: Never load external .mp3 or .wav audio files; synthesize all optional tactile clicks exclusively via the browser Web Audio API after a user gesture, with a clear visible mute/unmute control.
- Don't: Never emit source maps in production (sourcemap: false) and never rely on backend endpoints or third-party APIs.
- Don't: Never allow horizontal scroll overflow or clipped controls at 390x844 mobile or 1440x900 desktop, and ensure zero console warnings or errors.
- Don't: Never use clip-path or opacity: 0 gated by IntersectionObserver to hide primary above-the-fold content; the 3D card and controls must render immediately visible on first paint.

## Motion
- requestAnimationFrame critically damped spring physics (stiffness 180, damping 20) smoothly interpolating pointer X/Y into card rotateX, rotateY, dynamic specular glare center, holographic hue angle, and offset floor shadow.
- Smooth 180-degree 3D Y-axis card flip (680ms cubic-bezier(0.22, 1, 0.36, 1)) with subtle mid-flip scale lift and crisp Z-axis parallax depth across card badge, chip, and text layers.
- Optional slow figure-8 Auto-Orbit mode that gently tilts the card even without cursor movement, pausing seamlessly on pointer hover or touch drag.
- Tactile press detents (scale 0.97 on active press) on preset swatches, backdrop pills, flip trigger, and copy button, paired with optional synthesized Web Audio mechanical clicks.
- Full prefers-reduced-motion support that disables continuous orbit, zeroes tilt springs to crisp static states, and simplifies flip and drawer transitions.

## Imagery
100% precision code-drawn optics: multi-layer CSS 3D surfaces, procedural inline SVG micro-grain and guilloche security lattice overlays, geometric hexagonal metallic contact chip SVG, procedural optical verification matrix SVG on the back face, and cursor-reactive conic/radial specular shaders. Zero external images or raster bitmaps.

## Tone
Precision optical hardware studio — crisp, tactile, uncluttered, gallery-grade.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-specular-membership-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
