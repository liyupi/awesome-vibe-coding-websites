---
name: "Elastic Stacked Toast Notifier"
rounded: "full"
colors:
  obsidian_stage: "#090C14"
  elevated_carbon: "#131926"
  electric_cobalt: "#5B5BFF"
  acid_mint: "#00E5A0"
  solar_amber: "#FFB020"
  signal_coral: "#FF4769"
  electric_violet: "#8B5CF6"
  porcelain_ink: "#F3F6FF"
  alabaster_light_stage: "#EEF2FA"
typography:
  display_studio_title_numeric_telemetry: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_toast_headlines_descriptions: { family: "DM Sans", weights: [400, 500, 600, 700] }
  code_drawer_shortcut_chips_physics_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact single-viewport studio rhythm: 56px slim top bar, 16px–24px stage gutters, generously scaled 420px-wide centered toast stack inside a min-h-[460px] architectural canvas mat, and 12px tightly grouped dock controls so the entire studio fits above the fold at 1440x900 and stacks with 16px padding on 390px mobile."
radius: "Crisp nested squircle geometry: 24px studio stage mat, 18px toast cards, 12px trigger dock buttons and segmented pills, 9999px status badges and shortcut chips."
---

# Elastic Stacked Toast Notifier — Design System

## Overview
Build [BRAND], a museum-grade standalone atomic UI component studio showcasing [COMPONENT_NAME]: a single generously scaled, centered interactive 3D stacked toast notification controller tailored for [APP_DOMAIN]. The experience opens immediately above the fold onto a breathtaking live studio canvas surrounded only by minimal backdrop, preset, trigger, and copyable code drawer controls—no multi-section marketing fluff.

- Audience: Frontend developers, design engineers, product designers, and indie builders inspecting, stress-testing, and copying production-grade tactile toast physics.
- Tone: Architectural, tactile, razor-sharp, and restrained—like a Swiss precision instrument bench dedicated to a single interactive UI primitive.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090C14` — Default dark studio canvas background with subtle micro-dot grid and deep atmospheric depth
- **Elevated Carbon** `#131926` — Default Obsidian toast card surface and floating control dock container
- **Electric Cobalt** `#5B5BFF` — Primary accent ([PRIMARY_ACCENT]) powering active tabs, async promise morph rings, and top-left hero spotlight
- **Acid Mint** `#00E5A0` — Secondary hero accent for Success toast badges, resolved promise checkmarks, and bottom-right ambient glow
- **Solar Amber** `#FFB020` — Warning toast icon badge, border accent, and throttle telemetry indicator
- **Signal Coral** `#FF4769` — Error toast accent, rejected promise ring, and destructive swipe tint
- **Electric Violet** `#8B5CF6` — Undo action toast badge and live radial countdown arc
- **Porcelain Ink** `#F3F6FF` — Primary high-contrast typography on dark and glass canvases
- **Alabaster Light Stage** `#EEF2FA` — Light backdrop canvas mode paired with #0E1320 ink and crisp #D5DDF0 grid lines

## Typography
- **Display, Studio Title & Numeric Telemetry** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Toast Headlines/Descriptions** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Code Drawer, Shortcut Chips & Physics Readouts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact single-viewport studio rhythm: 56px slim top bar, 16px–24px stage gutters, generously scaled 420px-wide centered toast stack inside a min-h-[460px] architectural canvas mat, and 12px tightly grouped dock controls so the entire studio fits above the fold at 1440x900 and stacks with 16px padding on 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft: geometric studio emblem, animated SVG status marks (morphing spinner, stroke-drawn check, alert pulse, radial undo timer), precision architectural dot-grid backdrop, and dual cobalt/mint radial aurora lighting. Zero raster photographs or external image URLs.

## Shapes
- Border radius: Crisp nested squircle geometry: 24px studio stage mat, 18px toast cards, 12px trigger dock buttons and segmented pills, 9999px status badges and shortcut chips. (token: `full`)

## Components
- Slim Studio Top Bar (Fixed-height 56px full-width header bar (max-w-[1280px] mx-auto px-4 sm:px-6) with subtle 1px translucent hairline divider. On 390px mobile, wraps cleanly into a tight two-row bar with >= 40px tap targets and zero overflow.)
- Centered 3D Stacked Toast Stage (Centered stage container (max-w-[1120px] w-full mx-auto min-h-[450px] sm:min-h-[480px] rounded-[24px]) with deep micro-dot canvas texture and twin soft Electric Cobalt (#5B5BFF) and Acid Mint (#00E5A0) atmospheric glows visible in Dark and Glass modes. Inside, the live toast viewport anchors the 360px–420px wide card deck at Bottom Center, Top Center, or Bottom Right according to the active anchor control, always staying inside the stage bounds with responsive max-w-[calc(100%-24px)] on 390px mobile.)
- Interactive Trigger & Studio Preset Dock (Centered dock container (max-w-[1120px] w-full mx-auto mt-4 flex flex-col gap-3) styled with crisp 1px borders that adapt automatically to Dark, Light, and Glass backdrops. Buttons maintain >= 40px touch height and wrap neatly in a 2-column or flex-wrap grid at 390px mobile.)
- Collapsible Bottom Code Drawer (Responsive docked bottom sheet / panel (max-w-[1120px] w-full mx-auto rounded-t-[20px] border) with max-h-[380px] scrollable code pane, horizontal scroll isolation inside `<pre>`, and keyboard Esc or backdrop/header button to collapse cleanly. On mobile 390px, spans full viewport width cleanly without pushing page width.)

## Do's and Don'ts
- Don't: Do NOT build a multi-section SaaS marketing landing page, hero-plus-features grid, testimonials, fake customer logos, pricing table, or long marketing footer—this is strictly an atomic 1-component interactive studio.
- Don't: Do NOT include any external CDN URLs (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in index.html, CSS, TypeScript source, or inside the copyable code drawer strings.
- Don't: Do NOT use href='./' or bare directory hrefs; use semantic <button> elements or href='#' with preventDefault() for interactive controls.
- Don't: Do NOT display any calendar years, release dates, or date stamps anywhere in the UI or sample toast messages; use only relative or duration readouts such as 'Just now', '184 ms', or '6s remaining'.
- Don't: Do NOT mention VibeFather, any third-party toast library names, or real commercial brand names anywhere in the demo UI, copy, or code snippets.
- Don't: Do NOT load external audio files (.mp3/.wav); synthesize all tactile sound feedback purely via the Web Audio API and unlock audio only after a user gesture.
- Don't: Do NOT emit source maps in production builds (build.sourcemap must be false) and do not leave any runtime console errors or horizontal scrollbars at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT hide any above-the-fold content with clip-path or zero-size intersection observers; the 3-card stacked toast deck must render immediately visible and interactive on first paint.

## Motion
- 3D receding card stack: front card at translateY(0) scale(1) opacity(1), receding cards stepped at scale(1 - i * 0.055), translateY(i * 14px) (or -14px when anchored at top), and opacity(1 - i * 0.16) with perspective(1100px) and dynamic shadow compression.
- Hover and toggle fan-out: smoothly expands every stacked toast to full measured height plus 12px vertical gap via spring transition while pausing auto-dismiss timers and displaying subtle remaining-time bottom hairlines.
- Pointer drag-to-dismiss: horizontal or directional drag tracks pointer 1:1 with ±4deg tilt and rubber-band resistance; crossing 96px distance or 480px/s velocity flings the card off-axis with damped fade, while releasing early springs back with tactile overshoot.
- Async promise morph: loading spinner SVG smoothly morphs its stroke into a checkmark or cross inside the same card while height and accent glow spring-interpolate without jarring DOM unmounts.
- All spring transitions honor prefers-reduced-motion by collapsing travel distances and switching to crisp 120ms opacity transitions.

## Imagery
100% code-drawn vector craft: geometric studio emblem, animated SVG status marks (morphing spinner, stroke-drawn check, alert pulse, radial undo timer), precision architectural dot-grid backdrop, and dual cobalt/mint radial aurora lighting. Zero raster photographs or external image URLs.

## Tone
Architectural, tactile, razor-sharp, and restrained—like a Swiss precision instrument bench dedicated to a single interactive UI primitive.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-stacked-toast-notifier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
