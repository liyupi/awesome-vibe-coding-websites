---
name: "Mobile Slide-to-Unlock Action Rail"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#090A0E"
  smoked_glass_card_surface: "#12151E"
  rail_track_recessed_well: "#0D1017"
  luminous_emerald_accent: "#10B981"
  mint_glow_highlight: "#34D399"
  crisp_porcelain_ink: "#F4F6FB"
  muted_slate_ink: "#8B93A7"
typography:
  ui_display_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tabular_figures_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered studio composition with zero outer page chrome. The standalone confirmation module spans w-[min(368px,calc(100vw-32px))] with 20px internal card padding, 16px vertical rhythm between the compact transaction summary and the 68px-tall slide rail, and 6px inner track gutter around the 56px circular thumb."
radius: "28px outer confirmation module card, 9999px full pill rail track and circular drag thumb, 14px internal status chips and Controls/Code floating drawers."
---

# Mobile Slide-to-Unlock Action Rail — Design System

## Overview
A museum-grade standalone Mobile Slide-to-Unlock / Slide-to-Confirm Action Rail component presented on a zero-chrome obsidian studio stage (#090A0E). Users drag a tactile smoked-glass thumb across a shimmering chevron track to authorize a high-trust mobile transaction for [BRAND], watching progressive luminous emerald track fill bloom toward the threshold before snapping smoothly into a verifying spinner and animated checkmark badge with Web Audio feedback and one-tap reset.

- Audience: Frontend engineers, design engineers, and mobile product teams building high-confidence confirmation controls for payments, transfers, and sensitive approvals.
- Tone: Precise, calm, high-craft hardware-inspired fintech minimalism with zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Backdrop** `#090A0E` — Pure solid full-viewport studio stage canvas
- **Smoked Glass Card Surface** `#12151E` — Elevated standalone confirmation card housing with subtle translucent depth
- **Rail Track Recessed Well** `#0D1017` — Recessed inner channel for the slide track with 1px specular rim
- **Luminous Emerald Accent** `#10B981` — Progressive drag fill, verifying spinner ring, and verified badge core
- **Mint Glow Highlight** `#34D399` — Threshold peak glow, active chevron illumination, and checkmark stroke
- **Crisp Porcelain Ink** `#F4F6FB` — Primary numeric amount and thumb icon contrast
- **Muted Slate Ink** `#8B93A7` — Secondary recipient metadata, subtle captions, and idle chevrons

## Typography
- **UI Display & Labels** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Tabular Figures & Code Inspector** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio composition with zero outer page chrome. The standalone confirmation module spans w-[min(368px,calc(100vw-32px))] with 20px internal card padding, 16px vertical rhythm between the compact transaction summary and the 68px-tall slide rail, and 6px inner track gutter around the 56px circular thumb.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero raster photography or external artwork. All visuals are pure geometric code: custom crisp SVG geometric brand emblem for [BRAND], layered directional chevron SVGs, animated SVG spinner arc and stroke-drawn checkmark, subtle CSS specular borders, and a restrained obsidian radial light bloom centered strictly behind the card.

## Shapes
- Border radius: 28px outer confirmation module card, 9999px full pill rail track and circular drag thumb, 14px internal status chips and Controls/Code floating drawers. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#090A0E] flex items-center justify-center p-4 relative, with a soft non-interactive radial emerald-slate ambient halo strictly behind the centered component.)
- Standalone Slide-to-Confirm Card & Haptic Rail (w-[min(368px,calc(100vw-32px))] rounded-[28px] bg-[#12151E]/95 border border-white/10 shadow-[0_28px_80px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.08)] p-5 flex flex-col gap-4. Track rail is relative h-[68px] w-full rounded-full bg-[#0D1017] p-[6px] border border-white/[0.08] overflow-hidden select-none touch-none. Inline Reset pill animates smoothly into a dedicated compact slot when confirmed without causing horizontal overflow at 390px.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popover drawers constrain width to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto so they fit cleanly on 390x844 mobile screens with 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, navbar, hero title, description paragraph, feature list, or visible page footer outside the standalone component; keep the studio backdrop pure #090A0E obsidian.
- Don't: Do NOT forget the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code floating wrapper (including its popover/code drawer and the subtle [CREDIT] link inside the Controls drawer).
- Don't: Do NOT draw a fake smartphone frame, notch, bezel, carrier bar, or any real hardware silhouette around the component.
- Don't: Do NOT mention any real payment networks, banks, mobile operating systems, or third-party commercial brands.
- Don't: Do NOT display any dates, calendar months, timestamps, or years anywhere in the frontend UI or transaction metadata.
- Don't: Do NOT make any external network requests, CDN font loads, external audio file fetches, or backend API calls; synthesize all audio locally with the Web Audio API after a user gesture.
- Don't: Do NOT emit source maps in dist/ or use absolute /assets/ paths; keep vite base set to './' and guarantee zero horizontal overflow at 390x844 mobile and zero console errors.

## Motion
- Directional 3-chevron cascade shimmer sweeps left-to-right across the idle track every 2.2s with staggered opacity peaks.
- Pointer-captured thumb tracks horizontal pointer delta 1:1 with touch-action: none, dynamically scaling emerald fill width and border luminance with progress (0 to 1).
- Unfinished drags released below the confirmation threshold (default 86%) rebound smoothly back to 0 using a requestAnimationFrame damped spring simulation (stiffness 260, damping 24) rather than a flat linear transition.
- Crossing the threshold triggers an immediate subtle thumb scale detent (1.0 -> 1.06 -> 1.0) and a crisp Web Audio click; releasing past threshold snaps to 100%, morphs the rail cleanly into a 780ms verifying spinner state, then draws the emerald checkmark stroke and emits a gentle radial ring pulse.
- All continuous shimmer, spring rebound, and pulse animations degrade to instant crisp transitions when prefers-reduced-motion: reduce is active.

## Imagery
Zero raster photography or external artwork. All visuals are pure geometric code: custom crisp SVG geometric brand emblem for [BRAND], layered directional chevron SVGs, animated SVG spinner arc and stroke-drawn checkmark, subtle CSS specular borders, and a restrained obsidian radial light bloom centered strictly behind the card.

## Tone
Precise, calm, high-craft hardware-inspired fintech minimalism with zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-slide-to-unlock-action-rail · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
