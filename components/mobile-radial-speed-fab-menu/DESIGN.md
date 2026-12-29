---
name: "Mobile Radial Speed FAB Menu"
rounded: "full"
colors:
  porcelain_daylight_canvas: "#F5F7FA"
  frosted_cloud_card: "#FFFFFF"
  crisp_mist_hairline: "#E2E8F0"
  deep_slate_ink: "#0F172A"
  cool_slate_secondary: "#64748B"
  luminous_cobalt_fab: "#4F46E5"
  fresh_mint_scan: "#10B981"
  playful_violet_voice: "#8B5CF6"
  sunlit_amber_note: "#F59E0B"
  vibrant_coral_camera: "#F43F5E"
typography:
  workspace_heading_floating_radial_labels_snippet_titles_buoyant_action_toast_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  relative_snippet_timestamps_2m_ago_arc_angle_radius_telemetry_in_controls_and_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Optically centered pure bright zero-chrome studio stage (`min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero headline, or visible footer. Standalone frosted-daylight mobile workspace card measures `w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] relative overflow-hidden` with 22px internal padding, 12px snippet card rhythm, a `60px` circular FAB anchored at `bottom-6 right-6`, and 4 radial `50px` frosted quick-action bubbles spaced gracefully at `132px` radius with zero overlap or viewport overflow at 390x844 mobile or 1440x900 desktop."
radius: "32px frosted daylight preview card (`rounded-[32px]`), 20px inner capture snippet tiles, full circle (`9999px`) primary FAB and 4 radial action orbs, full pill (`9999px`) floating labels, buoyant action toast, and bottom-right Controls/Code pill, and 18px upward popovers."
---

# Mobile Radial Speed FAB Menu — Design System

## Overview
A pure zero-chrome standalone Mobile Corner Quarter-Arc Speed-Dial FAB UI component for [BRAND] ('[BOARD_TITLE]', status '[ITEMS_META]') centered cleanly on a bright frosted-daylight studio canvas (#F5F7FA). Opens directly in its unmistakable expanded quarter-arc state where a tactile plus FAB rotates 45 degrees and fans 4 spring-staggered frosted quick actions ([PRIMARY_ACTION] / Voice / Note / Camera) along a smooth 90-degree arc with crisp floating labels, buoyant '[TOAST_PREFIX]' selection toast with Undo, and optional synthesized Web Audio spring pops — paired with ONE compact frosted-daylight Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, creative frontend engineers, and design-system builders crafting frosted-daylight glass micro-interactions and radial speed-dial menus in React and TypeScript.
- Tone: Airy frosted daylight glass, tactile playful spring physics, crisp porcelain luminance, vibrant micro-accent tints, and joyful micro-interaction craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight Canvas** `#F5F7FA` — Pure bright zero-chrome full-viewport studio canvas framing the standalone mobile component
- **Frosted Cloud Card** `#FFFFFF` — Elevated translucent daylight preview card surface (`bg-white/88 backdrop-blur-2xl`) and floating action labels
- **Crisp Mist Hairline** `#E2E8F0` — 1px architectural card borders, subtle snippet tile dividers, and frosted pill outlines
- **Deep Slate Ink** `#0F172A` — Primary card heading, floating radial action pill labels, and high-contrast WCAG AAA copy
- **Cool Slate Secondary** `#64748B` — Relative snippet ages ('2m ago'), card metadata, and subtle drawer hints
- **Luminous Cobalt FAB** `#4F46E5` — Primary rotating tactile plus/close FAB gradient core (`from-[#3B82F6] to-[#4F46E5]`) and focus rings
- **Fresh Mint Scan** `#10B981` — Scan action bubble icon accent and captured confirmation dot
- **Playful Violet Voice** `#8B5CF6` — Voice action bubble icon accent and mini SVG waveform indicator
- **Sunlit Amber Note** `#F59E0B` — Note action bubble icon accent and quick-note category pill
- **Vibrant Coral Camera** `#F43F5E` — Camera action bubble icon accent and playful photo shutter badge

## Typography
- **Workspace heading, floating radial labels, snippet titles, buoyant action toast, and drawer controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Relative snippet timestamps ('2m ago'), arc angle/radius telemetry in Controls, and TSX/CSS code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Optically centered pure bright zero-chrome studio stage (`min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero headline, or visible footer. Standalone frosted-daylight mobile workspace card measures `w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] relative overflow-hidden` with 22px internal padding, 12px snippet card rhythm, a `60px` circular FAB anchored at `bottom-6 right-6`, and 4 radial `50px` frosted quick-action bubbles spaced gracefully at `132px` radius with zero overlap or viewport overflow at 390x844 mobile or 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted-daylight glass geometry, bespoke [BRAND] playful rounded-pebble geometric SVG emblem, subtle dashed radial quarter-arc SVG orbit trace, minimalist inline voice-waveform SVG micro-graphic inside the voice snippet card, and crisp Lucide 1.85px stroke icons — zero external image URLs.

## Shapes
- Border radius: 32px frosted daylight preview card (`rounded-[32px]`), 20px inner capture snippet tiles, full circle (`9999px`) primary FAB and 4 radial action orbs, full pill (`9999px`) floating labels, buoyant action toast, and bottom-right Controls/Code pill, and 18px upward popovers. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 py-8 relative.)
- Standalone Frosted Capture Card & Quarter-Arc Speed-Dial FAB (w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] rounded-[32px] bg-white/88 backdrop-blur-2xl border border-[#E2E8F0] shadow-[0_30px_76px_-26px_rgba(15,23,42,0.14),inset_0_1px_0_rgba(255,255,255,0.95)] p-5 flex flex-col relative overflow-hidden.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(340px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory paragraph, marketing cards, or visible footer outside the standalone frosted-daylight card on the #F5F7FA canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers, and keep [CREDIT] ('Template by VibeFather') tucked strictly inside the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do NOT allow any of the 4 radial action bubbles or their floating pill labels to overlap each other or clip outside the card bounds on either 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT use test-harness copy (e.g. 'FAB Demo', 'Action 1', 'Sample Item'); keep every label authentic to a real frosted-daylight quick-capture utility.
- Don't: Do NOT use any real OS, camera, scanner, or note app brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026, 2027) or full calendar dates anywhere on screen — use only short relative ages like '2m ago', '14m ago', '1h ago'.
- Don't: Do NOT make external network requests, CDN font loads, or remote image/audio fetches; synthesize all playful spring pops purely via Web Audio API after user gesture and do not emit source maps in dist/.

## Motion
- Tapping the 60px cobalt FAB rotates its crisp Plus glyph 45 degrees (`rotate: 45`) over a bouncy spring (`stiffness: 420, damping: 24`) while smoothly fading in a luminous frosted-daylight scrim (`bg-[#F5F7FA]/58 backdrop-blur-[5px]`) and delicate dashed quarter-arc orbit guide.
- All 4 frosted quick-action bubbles ([PRIMARY_ACTION], Voice, Note, Camera) burst outward from the FAB origin along their trigonometric quarter-arc vectors with crisp 42ms stagger and playful overshoot spring physics (`stiffness: 380, damping: 22` in Playful Bounce mode, or `stiffness: 540, damping: 32` in Crisp Snappy mode).
- Each radial bubble's floating frosted pill label fades and slides 6px into crisp alignment cleanly beside its orb without colliding with adjacent labels or card borders.
- Selecting any radial action gives a tactile micro-pop, smoothly tucks all 4 bubbles back into the rotating FAB, prepends a realistic new entry into the live capture list with a fresh entrance transition, and floats a buoyant frosted confirmation toast with an interactive Undo trigger.
- All spring bounces, FAB rotations, scrim fades, and toast entrances honor `prefers-reduced-motion: reduce` with clean instant state transitions.

## Imagery
100% pure code-drawn frosted-daylight glass geometry, bespoke [BRAND] playful rounded-pebble geometric SVG emblem, subtle dashed radial quarter-arc SVG orbit trace, minimalist inline voice-waveform SVG micro-graphic inside the voice snippet card, and crisp Lucide 1.85px stroke icons — zero external image URLs.

## Tone
Airy frosted daylight glass, tactile playful spring physics, crisp porcelain luminance, vibrant micro-accent tints, and joyful micro-interaction craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-radial-speed-fab-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
