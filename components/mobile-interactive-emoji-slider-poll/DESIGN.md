---
name: "Mobile Interactive Emoji Slider Poll"
rounded: "full"
colors:
  porcelain_daylight_canvas: "#F5F7FA"
  frosted_optical_glass: "#FFFFFF"
  cool_mist_track_well: "#E6ECF5"
  luminous_berry_magenta: "#FF4D8D"
  radiant_sunset_amber: "#FF9F1C"
  playful_iris_violet: "#7C5CFF"
  daylight_sky_cyan: "#38BDF8"
  deep_slate_ink: "#0F172A"
  soft_graphite_meta: "#5B677D"
typography:
  poll_question_headline_host_badge_intensity_labels_quick_jump_pills_and_drawer_controls: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700, 800] }
  tabular_intensity_percentage_bubble_crowd_average_readout_vote_tally_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome bright studio composition (`min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 overflow-x-hidden`). The standalone frosted-glass poll card measures `w-[min(396px,calc(100vw-32px))]` with `p-6` internal breathing room, ample vertical clearance above the slider track (`pt-11 pb-8`) so the scaling thumb, floating readout pill, radial micro-sparks, and crowd-average marker pill NEVER clip or collide at any slider value from 0% to 100%, and >=44px touch targets at both 1440x900 desktop and 390x844 mobile."
radius: "32px frosted optical glass poll card with specular 1px white rim, 9999px luminous gradient track, circular expressive thumb, floating intensity bubble, crowd-average pill, and corner floating chrome pill, 18px Controls/Code popovers."
---

# Mobile Interactive Emoji Slider Poll — Design System

## Overview
A pure zero-chrome standalone Mobile Interactive Emoji Slider Poll UI component centered on a luminous frosted-daylight studio stage (#F5F7FA) for [BRAND] ('[POLL_BADGE]', asking '[POLL_QUESTION]', spanning '[LOW_LABEL]' to '[HIGH_LABEL]', with initial crowd average [CROWD_AVG]%). Dragging the pointer-captured custom glossy SVG expressive face thumb across a vibrant gradient track dynamically scales, velocity-tilts, and morphs its expression intensity in real time; releasing bursts crisp radial micro-sparks, recalculates and springs the crowd-average marker pill into place, and fires a playful gesture-unlocked Web Audio pop chime — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Mobile product designers, creative frontend engineers, and indie app makers crafting joyful frosted-glass reaction polls, physics-driven sliders, and playful micro-interactions in React and TypeScript.
- Tone: Playful frosted daylight optical glass: crisp translucent white sheen over cool studio mist, luminous candy-sunset track gradients, buoyant elastic bounce, and tactile joy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight Canvas** `#F5F7FA` — Pure uniform zero-chrome full-viewport bright studio canvas
- **Frosted Optical Glass** `#FFFFFF` — Translucent white glass poll card body (bg-white/85 backdrop-blur-xl), floating readout bubbles, and thumb bezel
- **Cool Mist Track Well** `#E6ECF5` — Recessed unfilled slider track trough and subtle inactive preset pills
- **Luminous Berry Magenta** `#FF4D8D` — Vibrant heart of the active slider track gradient, micro-spark burst accents, and active reaction highlights
- **Radiant Sunset Amber** `#FF9F1C` — Warm high-intensity right stop of the track gradient and celebratory spark gold
- **Playful Iris Violet** `#7C5CFF` — Cool left-to-mid stop of the gradient track, crowd-average marker highlight, and subtle glass aura
- **Daylight Sky Cyan** `#38BDF8` — Fresh low-intensity gradient accent and crisp micro-spark cyan accents
- **Deep Slate Ink** `#0F172A` — Crisp high-contrast poll question headline, percentage readouts, and primary icons
- **Soft Graphite Meta** `#5B677D` — Secondary host label, vote tally, low/high track labels, and drawer metadata

## Typography
- **Poll question headline, host badge, intensity labels, quick-jump pills, and drawer controls** — Plus Jakarta Sans Variable (OFL), weights 500/600/700/800. Self-host the font files.
- **Tabular intensity percentage bubble, crowd-average readout, vote tally, and TSX code inspector** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome bright studio composition (`min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 overflow-x-hidden`). The standalone frosted-glass poll card measures `w-[min(396px,calc(100vw-32px))]` with `p-6` internal breathing room, ample vertical clearance above the slider track (`pt-11 pb-8`) so the scaling thumb, floating readout pill, radial micro-sparks, and crowd-average marker pill NEVER clip or collide at any slider value from 0% to 100%, and >=44px touch targets at both 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn glossy 3D-shaded vector SVG expressive faces (with layered radial gradients, specular white catchlights, dynamic eyebrows, shimmering star eyes at peak intensity, and morphing smile paths), procedural SVG/DOM micro-spark burst particles, and lucide-react fine icons. Zero external images or OS-dependent emoji bitmaps.

## Shapes
- Border radius: 32px frosted optical glass poll card with specular 1px white rim, 9999px luminous gradient track, circular expressive thumb, floating intensity bubble, crowd-average pill, and corner floating chrome pill, 18px Controls/Code popovers. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 relative, with ultra-soft restrained pastel iris and rose radial light strictly behind the glass card.)
- Standalone Frosted Glass Emoji Slider Poll Card (w-[min(396px,calc(100vw-32px))] rounded-[32px] bg-white/85 backdrop-blur-xl border border-white shadow-[0_28px_72px_-20px_rgba(15,23,42,0.12),0_4px_16px_-4px_rgba(124,92,255,0.08),inset_0_1px_0_rgba(255,255,255,0.95)] p-6 flex flex-col gap-5. Track container enforces `touch-none select-none cursor-grab active:cursor-grabbing` and guarantees zero clipping of the scaling thumb or floating pill at 0% and 100%.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with `data-vf-stage-chrome` on the outer wrapper. Popovers constrain cleanly to `min(340px, calc(100vw - 32px))` and `max-h-[70vh] overflow-y-auto` with 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero headline, descriptive paragraph, marketing cards, or visible footer outside the standalone glass slider poll card; keep the full studio backdrop pure #F5F7FA.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the `fixed bottom-4 right-4` floating Controls/Code wrapper, and keep the subtle [CREDIT] ('Template by VibeFather') link strictly inside the Controls drawer.
- Don't: Do NOT rely on raw system Unicode emoji characters as the main slider face (which vary wildly across OS and headless Linux); draw crisp glossy parametric vector SVG expressive faces so every tier looks museum-grade everywhere.
- Don't: Do NOT draw a recognizable commercial smartphone bezel, notch, story progress bar clone, or real mobile OS status bar around the component.
- Don't: Do NOT mention any real social media platforms, messaging apps, or trademarked emoji sets anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, dates, or timestamps anywhere in the UI (only percentages like `78%`, `72%`, and participant counts like `1,428 votes`).
- Don't: Do NOT make any external network requests, CDN font loads, remote image fetches, or external audio downloads; synthesize all slider pops purely via Web Audio API unlocked after user gesture.
- Don't: Do NOT ship source maps in dist/ or allow the scaling thumb, readout pill, or spark burst to cause horizontal overflow or clipping at 390x844 mobile or 1440x900 desktop.

## Motion
- Dragging the pointer-captured thumb smoothly updates track fill at 60fps, dynamically scales the custom glossy vector expressive face from 1.0x (at 0%) up to 1.28x (at 100%, boosting +0.08x while actively pressed), and tilts the face up to +/-16deg proportional to horizontal drag velocity with spring return to 0deg.
- Crossing each 20% intensity band morphs the vector SVG face's eyes, brows, rosy blush glow, and smile curve smoothly across 5 expressive moods with a subtle pitch-rising Web Audio pop.
- Releasing the thumb triggers a 650ms radial burst of 16 colorful geometric micro-sparks (circles, four-point stars, confetti capsules) radiating cleanly from the thumb center with gravity decay and opacity fade.
- Immediately after release, the frosted Crowd-Average Marker Pill glides smoothly along the track over 420ms cubic-bezier(0.34, 1.45, 0.64, 1) to the recalculated blended community average while the participant tally ticks up by +1.
- All micro-spark bursts, velocity tilts, and spring glides honor prefers-reduced-motion: reduce with crisp instant visual feedback.

## Imagery
100% pure code-drawn glossy 3D-shaded vector SVG expressive faces (with layered radial gradients, specular white catchlights, dynamic eyebrows, shimmering star eyes at peak intensity, and morphing smile paths), procedural SVG/DOM micro-spark burst particles, and lucide-react fine icons. Zero external images or OS-dependent emoji bitmaps.

## Tone
Playful frosted daylight optical glass: crisp translucent white sheen over cool studio mist, luminous candy-sunset track gradients, buoyant elastic bounce, and tactile joy.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-interactive-emoji-slider-poll · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
