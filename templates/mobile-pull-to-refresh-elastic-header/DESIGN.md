---
name: "Mobile Pull-to-Refresh Elastic Header"
rounded: "full"
colors:
  studio_daylight_canvas: "#F5F6F8"
  porcelain_card_surface: "#FFFFFF"
  tonal_neutral_well: "#F1F5F9"
  electric_cobalt_liquid: "#2563EB"
  indigo_liquid_depth: "#4F46E5"
  emerald_burst: "#10B981"
  warm_amber_tag: "#D97706"
  slate_ink: "#0F172A"
  muted_slate: "#64748B"
typography:
  ui_headings_feed_copy: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  metrics_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 12px horizontal safety padding (px-3) so the 366px-max compact feed card fits 390px mobile with 0px overflow. Compact card internal padding 16px, header bar height 52px, elastic SVG chamber dynamically expands from 0px (resting) to 58px (poised default showcase pose) up to 132px (peak drag stretch), 4 crisp feed rows spaced with 10px vertical gaps."
radius: "Compact mobile feed card 28px (rounded-[28px]), feed rows 18px (rounded-[18px]), Simulate Pull tonal button 9999px, feed status pills 9999px, corner Controls & Code bar 9999px, collapsible drawers 20px."
---

# Mobile Pull-to-Refresh Elastic Header — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Pull-to-Refresh Elastic Header inside a sleek compact mobile feed card centered on a solid frosted-daylight studio backdrop (#F5F6F8). Users drag downward directly on the feed (via mouse pointer or touch) or tap [SIMULATE_LABEL] to stretch a parametric SVG electric cobalt elastic liquid droplet with logarithmic resistance physics, snap it into a smooth rotating loader, complete with a crisp emerald check-burst and live feed item insertion, and spring cleanly back to rest. All tuning controls, copyable TSX code, and optional credit live strictly inside a compact floating bottom-right Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile web developers, and UI craft teams prototyping tactile pull-to-refresh gestures and fluid SVG micro-interactions.
- Tone: Expressive tonal craft, luminous daylight precision, playful yet disciplined physical elasticity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Daylight Canvas** `#F5F6F8` — Pure uniform zero-chrome studio stage background across the full viewport
- **Porcelain Card Surface** `#FFFFFF` — Compact rounded mobile feed card chassis and crisp inner row containers
- **Tonal Neutral Well** `#F1F5F9` — Subtle recessed feed row badges, tonal pills, and drag-hint track surface
- **Electric Cobalt Liquid** `#2563EB` — Primary liquid pigment ([LIQUID_HEX]) for the stretching SVG elastic canopy and droplet orb
- **Indigo Liquid Depth** `#4F46E5` — Gradient bottom stop on the cobalt SVG liquid body adding luminous optical volume
- **Emerald Burst** `#10B981` — Completion check-burst morph state, radial success spark dots, and fresh-sync pill accent
- **Warm Amber Tag** `#D97706` — Subtle category accent dot on design-review activity rows for balanced tonal rhythm
- **Slate Ink** `#0F172A` — Primary card header typography, activity titles, and high-contrast drawer controls
- **Muted Slate** `#64748B` — Secondary row subtitles, relative time tokens, and quiet drag-cue caption

## Typography
- **UI Headings & Feed Copy** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Metrics & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 12px horizontal safety padding (px-3) so the 366px-max compact feed card fits 390px mobile with 0px overflow. Compact card internal padding 16px, header bar height 52px, elastic SVG chamber dynamically expands from 0px (resting) to 58px (poised default showcase pose) up to 132px (peak drag stretch), 4 crisp feed rows spaced with 10px vertical gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% vector SVG elastic liquid fluid geometry with subtle specular sheen gradients, crisp tonal category avatars built from Lucide icons on soft tinted squircles, and clean ambient card elevation. Zero photographs, zero remote assets, zero fake phone frames.

## Shapes
- Border radius: Compact mobile feed card 28px (rounded-[28px]), feed rows 18px (rounded-[18px]), Simulate Pull tonal button 9999px, feed status pills 9999px, corner Controls & Code bar 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Pure Studio Stage & Elastic Liquid Pull-to-Refresh Card (Full-viewport min-h-screen w-full bg-[#F5F6F8] flex items-center justify-center px-3 sm:px-6 py-6 overflow-x-hidden. Centered compact card component w-full max-w-[366px] rounded-[28px] bg-white border border-slate-900/[0.07] shadow-[0_24px_56px_-14px_rgba(15,23,42,0.12),0_4px_12px_-2px_rgba(15,23,42,0.04)] overflow-hidden select-none. The SVG elastic liquid layer occupies the exact dynamic height between the 52px top bar and the draggable feed body (which translates downward in lockstep with pullY via transform: translateY), keeping 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed wrapper div at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full frosted pill; collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(328px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px overflow on 390px mobile. Outside click or Escape dismisses active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero headlines, explanatory paragraphs, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone hardware frame, device bezel, dynamic island, status bar clock, signal bars, battery icon, or proprietary mobile OS branding.
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never on the open studio canvas.
- Don't: Never show calendar dates, month names, or years anywhere in feed timestamps, activity titles, UI labels, or code snippets; use strictly relative time tokens like 'Just now', '2m ago', '6m ago'.
- Don't: No backend, no external APIs, no CDN scripts or stylesheets, no remote fonts, and no external audio files; synthesize all sound locally via the Web Audio API only after first user gesture.
- Don't: No competitor names or third-party commercial brand names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Guarantee 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the elastic liquid header and feed card render immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across liquid oscillation, spark particles, and row entrance transitions.

## Motion
- Logarithmic rubber-band pull resistance: pullY = 132 * (1 - Math.exp(-rawDragY / resistance)) where resistance adapts to Elasticity preset (Taut: 130, Fluid: 175, Gooey: 225) with release snap threshold at pullY >= 82px.
- Parametric SVG elastic liquid droplet: cubic-Bezier upper canopy seamlessly pinches into an organic hourglass liquid neck connecting the card rim to a centered 38px cobalt droplet orb carrying a rotating directional arrow icon that turns 180deg as pull nears threshold.
- Snap-off and damped surface rebound: releasing past threshold detaches the orb into a centered spinning arc loader (720ms) while the upper cobalt canopy rebounds smoothly back into the top edge with a subtle 2-cycle damped harmonic wave.
- Emerald check-burst completion: loader morphs smoothly over 220ms into an emerald #10B981 badge with an animated stroke-dashoffset SVG checkmark and 8 radial spark dots popping outward, holds 520ms, then springs back cleanly as the newly refreshed feed row slides into position #1 with a subtle cobalt entry glow.
- Respect prefers-reduced-motion: reduce by disabling idle breathing oscillation and radial burst particles while keeping crisp linear state transitions for drag, refresh, and new-item insertion.

## Imagery
100% vector SVG elastic liquid fluid geometry with subtle specular sheen gradients, crisp tonal category avatars built from Lucide icons on soft tinted squircles, and clean ambient card elevation. Zero photographs, zero remote assets, zero fake phone frames.

## Tone
Expressive tonal craft, luminous daylight precision, playful yet disciplined physical elasticity.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-pull-to-refresh-elastic-header · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
