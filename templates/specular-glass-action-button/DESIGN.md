---
name: "Specular Glass Action Button"
rounded: "full"
colors:
  obsidian_stage: "#080B14"
  porcelain_studio: "#F2F5FA"
  electric_cobalt: "#2563EB"
  prism_cyan: "#06B6D4"
  brushed_brass: "#D4A64A"
  swiss_vermilion: "#E11D48"
  emerald_confirm: "#10B981"
  ink_slate: "#0F172A"
typography:
  display_button_label: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  studio_ui_inspector_controls: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600] }
  code_drawer_telemetry_readouts: { family: "JetBrains Mono Variable", weights: [400, 500] }
spacing: "Generous single-viewport studio composition: 56px slim top header bar, centered flex-1 stage (min-height 460px on desktop, 320px on mobile) giving at least 110px breathing room on all sides of the flagship button, 16px gaps between floating control pills, and a compact collapsible bottom code drawer."
radius: "Flagship button uses full optical capsule geometry (9999px) on Liquid Glass, Obsidian Glow, and Brushed Brass, shifting deliberately to crisp architectural 10px corners on Swiss Paper; studio control docks use 16px outer radius with 9999px inner pills."
---

# Specular Glass Action Button — Design System

## Overview
A single-page atomic UI component studio dedicated to one flagship interactive CTA button for [BRAND]. The studio centers a generously scaled optical glass action button above the fold on an atmospheric canvas, pairing cursor-tracking Fresnel rim refraction, fluid press depth, and idle/loading/success state morphing with four switchable material finishes, a minimal live prop bar, synthesized Web Audio tactile feedback, and a collapsible bottom React/Tailwind/shadcn TSX copy drawer.

- Audience: Frontend engineers, design engineers, and product designers looking for a tactile flagship CTA button they can tune live and copy cleanly into a React and Tailwind v4 codebase.
- Tone: Precise, tactile, industrial-craft studio clarity — quiet confidence, zero marketing fluff, every micro-label purposeful.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#080B14` — Primary dark studio canvas backdrop with deep indigo undertone
- **Porcelain Studio** `#F2F5FA` — Light studio backdrop surface with subtle architectural grid
- **Electric Cobalt** `#2563EB` — Primary specular Fresnel rim accent and active control highlight ([ACCENT_HEX])
- **Prism Cyan** `#06B6D4` — Secondary refraction caustic edge tint and liquid glass highlight
- **Brushed Brass** `#D4A64A` — Warm satin metallic gold fill and edge specular highlight for the Brushed Brass material
- **Swiss Vermilion** `#E11D48` — Crisp mechanical indicator dot accent on the Swiss Paper material
- **Emerald Confirm** `#10B981` — Success morph state confirmation halo, checkmark stroke, and copy feedback
- **Ink Slate** `#0F172A` — High-contrast primary typography on light surfaces and Swiss Paper finish

## Typography
- **Display & Button Label** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI & Inspector Controls** — Plus Jakarta Sans Variable (OFL), weights 400/500/600. Self-host the font files.
- **Code Drawer & Telemetry Readouts** — JetBrains Mono Variable (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous single-viewport studio composition: 56px slim top header bar, centered flex-1 stage (min-height 460px on desktop, 320px on mobile) giving at least 110px breathing room on all sides of the flagship button, 16px gaps between floating control pills, and a compact collapsible bottom code drawer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-drawn visuals: layered CSS specular masks, radial/conic Fresnel lighting gradients, procedural inline SVG brushed-metal grain filter, vector orbital progress ring, path-drawn checkmark, and Lucide UI icons. Zero external bitmap images.

## Shapes
- Border radius: Flagship button uses full optical capsule geometry (9999px) on Liquid Glass, Obsidian Glow, and Brushed Brass, shifting deliberately to crisp architectural 10px corners on Swiss Paper; studio control docks use 16px outer radius with 9999px inner pills. (token: `full`)

## Components
- Minimal Studio Top Bar (Sticky/top full-width transparent bar (max-width 1180px centered, height 56px, horizontal padding 20px on mobile and 32px on desktop). Uses flex justify-between items-center with compact pill clusters so it stays single-row on desktop and wraps gracefully without horizontal overflow at 390px.)
- Hero Atomic Component Stage (Centered stage container (max-width 960px, rounded-3xl framed studio arena with subtle dot-matrix texture and atmospheric ambient lighting tailored to the active backdrop: luminous cobalt/cyan/indigo prism aurora on Gradient, crisp architectural porcelain grid on Light, deep subtle radial spotlight on Dark). Generous vertical centering ensures the button and variant pills sit comfortably inside the initial 1440×900 desktop and 390×844 mobile viewports.)
- Material Variant Bar & Live Prop Inspector Strip (Centered floating control dock (max-width 880px, frosted panel matching active studio backdrop). Material pills sit in a clean horizontal bar (2×2 grid on 390px mobile); the 4 prop controls arrange as a single balanced 4-column strip on desktop and a clean 2-column / stacked layout on 390px mobile with >= 44px touch targets.)
- Collapsible Bottom Code & shadcn TSX Drawer (Centered container (max-width 960px, bottom margin 28px) using smooth CSS grid-rows (`0fr` to `1fr`) accordion expansion. Code pane has max-height 380px with clean custom scrollbars, line numbers, monospace typography (`JetBrains Mono Variable`), and mobile horizontal scroll confined strictly inside the code container so the page never overflows at 390px.)

## Do's and Don'ts
- Don't: Never include any external CDN URLs (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in HTML, CSS, TypeScript, comments, or even inside the copyable code snippet strings displayed in the code drawer.
- Don't: Never use href="./" on anchor tags; use href="#" for in-page brand or footer anchors and buttons for interactive actions.
- Don't: Never turn this studio into a multi-section marketing landing page, dashboard, or multi-component kitchen sink — keep exactly ONE flagship interactive component centered above the fold.
- Don't: Never ship external .mp3/.wav audio files; synthesize all tactile UI sound effects strictly via the Web Audio API after the first user gesture, with an immediately visible mute toggle.
- Don't: Never mention VibeFather anywhere inside the demo UI, studio chrome, or copyable code strings (outside the optional [CREDIT] footer line if retained).
- Don't: Never include calendar years, dates, real brand names, trademarks, proprietary UI kit source code, or recognizable commercial hardware silhouettes.
- Don't: Never ship source maps, backend code, external API calls, or unminified code in dist/; ensure zero console errors and zero horizontal overflow at both 1440×900 desktop and 390×844 mobile.

## Motion
- Pointer-tracked Fresnel rim light and subtle magnetic pull (max ±6px translation) smoothed via requestAnimationFrame spring interpolation (stiffness 0.18, damping 0.78) so motion glides like physical inertia.
- Weighted press detent compresses the button to scale(0.965) and translateY(2px) over 90ms cubic-bezier(0.2, 0, 0, 1), rebounding with a gentle spring overshoot on release.
- Smooth width-preserving state morph between idle, loading (orbital SVG arc + traveling perimeter shimmer), and success (drawn SVG checkmark path + 6 subtle radial burst ticks) over 340ms cubic-bezier(0.22, 1, 0.36, 1).
- Spring-gliding segmented active indicator pill across the 4 material buttons and 3 backdrop modes.
- Every animation honors prefers-reduced-motion: reduce by disabling magnetic drift, specular sweep, and spring bounce while retaining crisp focus rings and instant state transitions.

## Imagery
100% precision code-drawn visuals: layered CSS specular masks, radial/conic Fresnel lighting gradients, procedural inline SVG brushed-metal grain filter, vector orbital progress ring, path-drawn checkmark, and Lucide UI icons. Zero external bitmap images.

## Tone
Precise, tactile, industrial-craft studio clarity — quiet confidence, zero marketing fluff, every micro-label purposeful.

---
— Prompt by VibeFather · https://vibefather.ai/t/specular-glass-action-button · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
