---
name: "Spotlight Border Bento Feature Card"
rounded: "full"
colors:
  carbon_studio_stage: "#090B10"
  obsidian_card_interior: "#11151F"
  optical_cyan_beam: "#38BDF8"
  amber_signal_node: "#F59E0B"
  brushed_slate_body: "#1E2534"
  frosted_porcelain_stage: "#F4F6F9"
  anodized_bronze_body: "#241D18"
  crisp_optical_ink: "#F1F5F9"
  cool_steel_subtext: "#94A3B8"
typography:
  display_card_heading: { family: "Sora", weights: [500, 600, 700] }
  body_studio_controls: { family: "Inter", weights: [400, 500, 600] }
  schematic_metrics_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Centered studio composition inside max-w-5xl; compact top bar 56px tall desktop (52px mobile); hero stage centers one generously scaled 520px-max-width SpotlightCard with 24px internal padding (18px on mobile) and restrained outer margins so the card, inner micro-diagram, live telemetry, and 1-click Copy TSX header action fit cleanly above the fold at both 1440x900 and 390x844."
radius: "Outer spotlight border wrapper 24px (rounded-3xl) with 1.5px border ring and 22.5px inner masked surface; schematic chamber 16px (rounded-2xl); material chips and tuning controls 10px–12px; metric and coordinate badges 999px."
---

# Spotlight Border Bento Feature Card — Design System

## Overview
A standalone atomic UI component studio showcasing one generously scaled, centered interactive bento feature card for [BRAND]: a smooth cursor-tracking radial spotlight border paired with a subtle multi-plane parallax SVG routing micro-diagram, clickable node telemetry inspection, 4 curated dark and light material themes in a single finish bar, live spotlight tuning controls, optional synthesized Web Audio tactile ticks, and 1-click Copy TSX export.

- Audience: [AUDIENCE] and product designers crafting refined dark and light bento feature cards in React and Tailwind CSS.
- Tone: Optical, precision-engineered, calm, and tactile — reminiscent of machined instrumentation rather than flashy marketing gradients.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Studio Stage** `#090B10` — Default Obsidian studio backdrop with subtle 4% hairline calibration ticks and gentle top studio wash
- **Obsidian Card Interior** `#11151F` — Default matte card interior masked inside the 1.5px radial spotlight border frame
- **Optical Cyan Beam** `#38BDF8` — Primary radial spotlight border peak illumination and animated SVG packet pulses
- **Amber Signal Node** `#F59E0B` — Secondary optical accent highlighting focused regional node rings and failover telemetry badges
- **Brushed Slate Body** `#1E2534` — Brushed Slate material card interior paired with cool titanium #CBD5E1 spotlight rim and #121722 canvas
- **Frosted Porcelain Stage** `#F4F6F9` — Light Frosted Porcelain studio canvas paired with #FFFFFF card interior, #0F172A deep ink, and #0284C7 azure spotlight border
- **Anodized Bronze Body** `#241D18` — Warm Anodized Bronze material card interior paired with #16120F canvas and #E5A96F champagne-copper radial spotlight border
- **Crisp Optical Ink** `#F1F5F9` — High-contrast primary headline and metric text on dark material surfaces (>14:1 contrast)
- **Cool Steel Subtext** `#94A3B8` — Secondary descriptions, diagram labels, and pointer telemetry metadata (>6:1 WCAG AA contrast)

## Typography
- **Display & Card Heading** — Sora (OFL), weights 500/600/700. Self-host the font files.
- **Body & Studio Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Schematic, Metrics & Code** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio composition inside max-w-5xl; compact top bar 56px tall desktop (52px mobile); hero stage centers one generously scaled 520px-max-width SpotlightCard with 24px internal padding (18px on mobile) and restrained outer margins so the card, inner micro-diagram, live telemetry, and 1-click Copy TSX header action fit cleanly above the fold at both 1440x900 and 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke vector craft: inline SVG EdgeRoutingDiagram schematic with precision Bezier paths, glowing node waypoints, and hairline coordinate ticks; custom 24px geometric prism SVG emblem for [BRAND]; subtle CSS calibration dot/crosshair canvas texture at <= 4% opacity (zero external images, zero competing background orbs or hard-edged ribbons).

## Shapes
- Border radius: Outer spotlight border wrapper 24px (rounded-3xl) with 1.5px border ring and 22.5px inner masked surface; schematic chamber 16px (rounded-2xl); material chips and tuning controls 10px–12px; metric and coordinate badges 999px. (token: `full`)

## Components
- Minimal Studio Top Bar (Sticky header bar, 56px height desktop / 52px mobile, max-w-5xl centered container with 16px–24px padding, hairline 1px bottom border, single crisp row on both desktop and mobile with zero duplicated dark/light buttons.)
- Centered Spotlight Bento Card Stage (Flex-centered stage filling min-h-[calc(100svh-140px)] on desktop and compact vertical padding (pt-4 pb-5) on 390px mobile so the entire hero bento card, interactive schematic, metric readout, and header Copy TSX button sit cleanly above the fold on 390x844 with zero clipping or horizontal scroll.)
- Compact Optical Tuning Dock (Centered control dock (max-w-[680px]) arranged in a single crisp horizontal bar on desktop and a clean, breathable 2x2 grid with >=44px touch targets on 390px mobile.)
- Reconciled Telemetry Ledger & Props API (Max-w-5xl centered container with 1px top hairline border, responsive 2-column grid on md+ stacking smoothly on mobile, followed by a quiet single-row footer with zero calendar dates or third-party attribution.)
- Interactive Copy TSX Code Drawer (Right-aligned slide-over sheet (max-w-2xl desktop, full-bleed mobile sheet on 390px) with sticky header, JetBrains Mono scrollable code viewer, and zero page overflow.)

## Do's and Don'ts
- Don't: Do NOT render 'VibeFather', 'Template by VibeFather', or any third-party template attribution anywhere in the visible UI, header, footer, or exported TSX code (omit the optional [CREDIT] footer link so the studio remains 100% white-label for [BRAND]).
- Don't: Do NOT include any calendar dates, copyright years, version release dates, or real-world company/brand names anywhere in the visible UI, telemetry data, or copyable code strings.
- Don't: Do NOT reference any external CDN URLs (no fonts.googleapis.com, unpkg, jsdelivr, external icons, or remote images) anywhere in index.html, CSS, TypeScript, OR inside copyable TSX code drawer strings.
- Don't: Do NOT add a second dark/light toggle alongside the 4-material MaterialBar: keep ONLY one single unified material/finish switcher.
- Don't: Do NOT place loud hard-edged blue-purple gradient ribbons, distracting aurora blobs, or giant competing glowing orbs behind the hero card; keep the studio backdrop refined and <= 4–6% ambient opacity.
- Don't: Do NOT show keyboard shortcut keycaps (<kbd>) on touch devices: hide all .kbd-hint badges cleanly via @media (hover: none), (pointer: coarse).
- Don't: Do NOT allow telemetry math inconsistencies: the four PoP node throughputs (42.6 + 38.4 + 29.8 + 34.2) must reconcile exactly to 145.0k req/s and the four p99 latencies (0.84, 0.62, 0.91, 0.78) to 0.79 ms mean across card and ledger.
- Don't: Do NOT push the hero bento card or 1-click Copy TSX trigger below the fold on 390x844 mobile with oversized headers or stacked clutter.
- Don't: Do NOT use bare directory links or external hrefs for placeholder links; use href='#' only, zero backend/API requests, zero source maps in dist/, and set base: './' in vite.config.ts.
- Don't: Do NOT copy source code or shaders from restricted UI kits (such as Aceternity UI or Tailwind Plus); author the rAF spotlight tracker, parallax micro-diagram, and Web Audio synthesizer from scratch.

## Motion
- Cursor-tracking radial spotlight border interpolates pointer coordinates via requestAnimationFrame (lerp 0.18) with configurable radius (180px–420px, default 280px) and border opacity intensity (40%–100%, default 85%), maintaining silky 60fps optical tracking.
- Ambient Lissajous orbit gently sweeps the spotlight along the card perimeter over a 12s loop before pointer entry or on touch devices, smoothly yielding to pointer/touch coordinates on hover or touch-drag.
- Three-plane micro-parallax inside the SVG routing schematic shifts the calibration grid (±2px), Bezier conduits (±5px), and interactive node chips (±9px) smoothly opposite pointer travel (adjustable via Off / Subtle / Deep presets; automatically zeroed when prefers-reduced-motion is active).
- Animated SVG stroke-dashoffset light pulses glide along active routing conduits every 2.4s, switching emphasis cleanly to the clicked node's path within 220ms.
- Optional Web Audio API optical tick synthesizer (subtle 14ms bandpass impulse on node inspection, material change, and Copy TSX confirmation) initialized strictly after first user gesture with a visible top-bar mute toggle.
- Full prefers-reduced-motion: reduce compliance freezes ambient orbit, SVG packet motion, and parallax offsets while keeping the crisp spotlight border responsive on pointer focus and material switches instant.

## Imagery
100% bespoke vector craft: inline SVG EdgeRoutingDiagram schematic with precision Bezier paths, glowing node waypoints, and hairline coordinate ticks; custom 24px geometric prism SVG emblem for [BRAND]; subtle CSS calibration dot/crosshair canvas texture at <= 4% opacity (zero external images, zero competing background orbs or hard-edged ribbons).

## Tone
Optical, precision-engineered, calm, and tactile — reminiscent of machined instrumentation rather than flashy marketing gradients.

---
— Prompt by VibeFather · https://vibefather.ai/t/spotlight-border-bento-feature-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
