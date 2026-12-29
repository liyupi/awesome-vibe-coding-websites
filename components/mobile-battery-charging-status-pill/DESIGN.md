---
name: "Mobile Battery Charging Status Pill"
rounded: "full"
colors:
  pitch_obsidian: "#08090C"
  graphite_chassis: "#111319"
  anodized_slate: "#1B1F2A"
  hairline_rim: "#272D3C"
  volt_acid: "#B6FF3B"
  plasma_cyan: "#38BDF8"
  turbo_amber: "#FF9F1C"
  titanium_white: "#F4F6FA"
  telemetry_mist: "#8892A6"
typography:
  status_pill_headers_wattage_tier_tabs_drawer_labels: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  rolling_percentage_odometer_wattage_voltage_thermal_telemetry_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
spacing: "Full-viewport centered zero-chrome pitch-obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Unified component shell max-w-[384px] w-full with 20px outer vertical rhythm between the top status pill, centered 264px (mobile) / 280px (desktop) luminous aura ring, and bottom 3-mode wattage pill."
radius: "Top compact status pill full pill (9999px), central aura ring pure circle (9999px), thermal and electrical telemetry badges 14px (rounded-[14px]), bottom 3-mode wattage segmented pill full pill (9999px), corner Controls/Code pill full pill (9999px)."
---

# Mobile Battery Charging Status Pill — Design System

## Overview
A standalone, zero-chrome mobile magnetic wireless charging status pill and luminous aura ring HUD component for [BRAND], centered on a pitch-obsidian (#08090C) studio canvas. Features a 60fps fluid-particle orbital charging aura ring with realistic energy flow across 15W / 45W / 100W power tiers, a spring-animated rolling percentage odometer, real-time wattage/voltage/thermal telemetry, interactive tap-to-dock magnetic snap animation with shockwave halo and optional gesture-unlocked Web Audio harmonic hum, and a compact bottom-right Controls & Code pill.

- Audience: Mobile interaction designers, hardware companion engineers, and design-system teams building dark-mode telemetry pills and physics-driven charging overlays.
- Tone: Precision dark SaaS, electric volt-fintech telemetry, machined hardware craft, luminous, and razor-sharp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian** `#08090C` — Pure zero-chrome studio stage background letting the luminous charging ring float cleanly
- **Graphite Chassis** `#111319` — Machined matte-obsidian charging status pill and telemetry bezel surface
- **Anodized Slate** `#1B1F2A` — Recessed segmented wattage switcher well and subtle inner coil ring track
- **Hairline Rim** `#272D3C` — 1px precision bevel edge borders and graduated tick marks around the charging dial
- **Volt Acid** `#B6FF3B` — Primary electric volt-fintech plasma accent for active 45W/default charging aura and status pill
- **Plasma Cyan** `#38BDF8` — Cool efficient induction aura color for 15W Eco mode and precision voltage metrics
- **Turbo Amber** `#FF9F1C` — High-output luminous energy glow for 100W Turbo charging flow and thermal peak badge
- **Titanium White** `#F4F6FA` — High-contrast rolling percentage odometer digits and primary status typography
- **Telemetry Mist** `#8892A6` — Secondary voltage/amperage labels, thermal status copy, and muted control chrome

## Typography
- **Status pill headers, wattage tier tabs & drawer labels** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Rolling percentage odometer, wattage/voltage/thermal telemetry & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome pitch-obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Unified component shell max-w-[384px] w-full with 20px outer vertical rhythm between the top status pill, centered 264px (mobile) / 280px (desktop) luminous aura ring, and bottom 3-mode wattage pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn dark obsidian hardware telemetry HUD: high-DPI Canvas 2D fluid-particle magnetic charging aura with additive plasma glow blooms, concentric precision dial ticks, SVG radial progress arc, crisp Lucide React power/thermal/audio glyphs, and machined matte-obsidian pill surfaces. Zero raster images or external URLs.

## Shapes
- Border radius: Top compact status pill full pill (9999px), central aura ring pure circle (9999px), thermal and electrical telemetry badges 14px (rounded-[14px]), bottom 3-mode wattage segmented pill full pill (9999px), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Pitch-Obsidian Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone Mobile Battery Charging Status Pill & Aura Ring HUD (w-full max-w-[384px], strict 0px horizontal overflow at 390x844 and 1440x900).)
- Expandable Top Magnetic Charging Status Pill (Centered dark machined pill (bg-[#111319]/95 border border-[#272D3C] rounded-full or morphing rounded-[24px] when expanded) spanning up to 356px wide with crisp tabular numbers and balanced 12px horizontal padding.)
- Luminous Fluid Particle Charging Aura Ring & Rolling Odometer (Centered 264px × 264px (mobile) / 280px × 280px (desktop) circular interactive button surface (cursor-pointer, accessible aria-pressed and keyboard Space/Enter support) with layered Canvas 2D glow behind crisp centered tabular telemetry.)
- Inline 3-Mode Wattage Switcher & Telemetry Strip (Horizontal 3-segment rounded-full pill (bg-[#111319] border border-[#272D3C] p-1) with >= 44px touch height per segment, fitting effortlessly inside 358px on 390px mobile.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark obsidian glass popover drawers (w-[332px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered standalone charging status pill and aura ring HUD.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #08090C studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware bezel, notch, dynamic island, or mobile OS status bar around the component.
- Don't: Do NOT mention any real smartphone manufacturers, proprietary magnetic charging brands, mobile operating systems, or competitor names anywhere in copy, comments, or code.
- Don't: Do NOT display any calendar dates, years, or wall-clock timestamps anywhere on the frontend UI — show only relative charging duration such as '18m to full'.
- Don't: Do NOT autoplay Web Audio before user interaction; initialize AudioContext strictly inside the user's explicit audio toggle or tap-to-dock click handler.
- Don't: Do NOT load external fonts, images, CDN scripts, remote audio files, or network APIs; emit zero source maps in production build and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- 60fps Canvas 2D fluid-particle aura ring renders 96 seeded orbital energy motes and layered radial glow bands around the battery progress arc; angular velocity, trail length, and plasma luminance smoothly interpolate when switching between 15W Eco (calm drift), 45W Rapid (focused vortex), and 100W Turbo (high-energy surge)
- Tap-to-dock magnetic snap interaction compresses the ring with crisp spring physics (scale 0.93 -> 1.035 -> 1.0, stiffness 520, damping 24), launches a luminous expanding concentric shockwave ring across the canvas, snaps the top status pill open to display live induction lock, and triggers a subtle Web Audio magnetic snap detent + harmonic hum (when audio is enabled)
- Rolling percentage odometer animates individual digit columns vertically along spring tracks (280ms spring) as live charge ticks upward or as the user scrubs the percentage in Controls
- Bottom 3-mode wattage segmented control slides a luminous active pill background smoothly between 15W Eco, 45W Rapid, and 100W Turbo via Motion shared-layout spring (stiffness 460, damping 32)
- All canvas particle speeds, shockwaves, and rolling digits strictly respect prefers-reduced-motion by rendering a crisp calm static luminous aura arc and instant numeric transitions without continuous orbital turbulence

## Imagery
100% pure code-drawn dark obsidian hardware telemetry HUD: high-DPI Canvas 2D fluid-particle magnetic charging aura with additive plasma glow blooms, concentric precision dial ticks, SVG radial progress arc, crisp Lucide React power/thermal/audio glyphs, and machined matte-obsidian pill surfaces. Zero raster images or external URLs.

## Tone
Precision dark SaaS, electric volt-fintech telemetry, machined hardware craft, luminous, and razor-sharp.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-battery-charging-status-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
