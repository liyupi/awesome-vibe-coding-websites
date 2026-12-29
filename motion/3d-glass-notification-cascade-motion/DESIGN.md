---
name: "3D Glass Notification Cascade Motion"
rounded: "full"
colors:
  midnight_aurora_void: "#060D18"
  deep_abyss_glass: "#0B1628"
  volumetric_emerald: "#10B981"
  prism_cyan: "#06B6D4"
  deep_aurora_indigo: "#4F46E5"
  fresnel_frost_white: "#E6F4FF"
  luminous_ice_slate: "#94AFC9"
  amber_spark: "#F59E0B"
typography:
  notification_headlines_hero_metric_readouts: { family: "Space Grotesk", weights: [500, 600, 700] }
  notification_detail_copy_popover_controls: { family: "Inter", weights: [400, 500, 600] }
  metric_badges_latency_telemetry_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh midnight aurora canvas (#060D18) with zero page scroll and zero permanent headers/sidebars/footers; the 4-card 3D optical frosted-glass cascade and volumetric aurora glow occupy >= 75% focal dominance dead-center with balanced framing margins (minimum 6% inset on desktop 1440x900 and 5% on mobile 390x844). Bottom-right floating capsule sits 16px inset from viewport edges; Controls popover uses 16px internal padding and 12px row spacing."
radius: "22px precision optical corner radius on the 3D frosted-glass notification cards, 12px on inner glass icon wells and metric badge pills, 16px on the floating frosted Controls popover, 999px full capsule on the bottom-right action pill and live status tags, and 10px on segmented switches and code tabs."
---

# 3D Glass Notification Cascade Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed midnight aurora (#060D18 with soft volumetric emerald, cyan, and indigo glow curtains) 60fps deterministic motion block showcasing a 3D perspective product-launch reveal where 4 luminous optical frosted-glass notification cards ('Deploy Live', 'MRR Milestone', 'Zero Downtime', 'Global Sync') glide forward in staggered spring choreography with Fresnel specular rim light, crisp metric badges, animated micro-telemetry sparks, and optional gesture-gated Web Audio glass chimes driven by a pure t in [0, 1] Canvas 2D engine. On initial load, only the live looping 60fps aurora motion stage occupying 75%+ dead-center and ONE collapsed bottom-right floating capsule tagged with data-vf-stage-chrome (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: SaaS founders, developer-tool teams, product marketers, and motion engineers creating dark-aurora launch reels, changelog teasers, and live-momentum hero loops.
- Tone: Luminous, atmospheric, optical, kinetic, and engineering-crisp — midnight aurora depth paired with surgical frosted-glass clarity and silky spring physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Aurora Void** `#060D18` — Full-bleed 100dvh viewport surround and opaque deep-space midnight studio stage backdrop
- **Deep Abyss Glass** `#0B1628` — Translucent optical frosted-glass notification card core substrate and dark-glass popover base
- **Volumetric Emerald** `#10B981` — Primary aurora ribbon glow, Deploy Live and Zero Downtime luminous status beacons, and copied confirmation
- **Prism Cyan** `#06B6D4` — Secondary aurora volumetric light sweep, Fresnel specular rim dispersion, and Global Sync pulse accent
- **Deep Aurora Indigo** `#4F46E5` — Atmospheric volumetric backdrop depth wash, MRR Milestone harmonic prism aura, and active capsule tint
- **Fresnel Frost White** `#E6F4FF` — Crisp directional 1px Fresnel specular rim light along beveled card edges and primary notification headlines
- **Luminous Ice Slate** `#94AFC9` — Notification detail subcopy, channel captions, and secondary popover control labels
- **Amber Spark** `#F59E0B` — Subtle warm highlight inside the MRR Milestone metric badge to create jewel-like chromatic contrast

## Typography
- **Notification Headlines & Hero Metric Readouts** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Notification Detail Copy & Popover Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Metric Badges, Latency Telemetry & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh midnight aurora canvas (#060D18) with zero page scroll and zero permanent headers/sidebars/footers; the 4-card 3D optical frosted-glass cascade and volumetric aurora glow occupy >= 75% focal dominance dead-center with balanced framing margins (minimum 6% inset on desktop 1440x900 and 5% on mobile 390x844). Bottom-right floating capsule sits 16px inset from viewport edges; Controls popover uses 16px internal padding and 12px row spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D volumetric aurora ribbons, soft star-dust optical bokeh particles, 3D perspective translucent frosted-glass cards with simulated refraction tinting, directional Fresnel specular rim light gradients, crisp vector notification glyphs, and live micro-sparklines on midnight aurora (#060D18). Zero external photographs, zero bitmaps, and zero commercial hardware or OS bezels.

## Shapes
- Border radius: 22px precision optical corner radius on the 3D frosted-glass notification cards, 12px on inner glass icon wells and metric badge pills, 16px on the floating frosted Controls popover, 999px full capsule on the bottom-right action pill and live status tags, and 10px on segmented switches and code tabs. (token: `full`)

## Components
- Full-Bleed Midnight Aurora 60fps 3D Glass Notification Stage (Fixed 100vw x 100dvh midnight aurora container (overflow-hidden, bg-[#060D18]) centering the DPR-scaled HTML5 Canvas at >= 75% focal viewport dominance across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full with data-vf-stage-chrome attribute; strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Aurora Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40 frosted midnight-glass panel (bg-[#0B1628]/92 backdrop-blur-2xl border border-[#E6F4FF]/15 rounded-2xl p-4 shadow-2xl) with clean spacing and >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#07101E]/95 backdrop-blur-2xl border-l border-[#E6F4FF]/15 with sticky tab header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed midnight aurora (#060D18) 100dvh motion stage must center the 4-card 3D optical glass notification cascade at >= 75% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no jsDelivr, unpkg, cdnjs, or Google Fonts links) anywhere in index.html, TypeScript source, or the copyable HyperFrames (HTML+GSAP), Remotion TSX, and Web (React Motion) code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real software brands, cloud providers, payment processors, or operating systems (no Apple, macOS, iOS, Linear, Stripe, Vercel, AWS, Cloudflare, Slack, Figma, OpenAI), never draw recognizable commercial phone bezels or OS traffic-light window buttons, and never show real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Glass Chimes toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) plus IntersectionObserver; the full-bleed midnight aurora canvas must paint immediately visible with active aurora glow and Card 01 emerging from t = 0.00, maintaining zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps seamless periodic loop driven strictly by normalized time t in [0, 1] (default 420 frames = 7.0s base cycle, speed-scalable 0.5x–2.0x) with continuous living volumetric aurora ribbons so zero frames are ever dark or blank.
- Staggered 3D perspective spring entrance (t = 0.00 to 0.34): Card 01 ('Deploy Live') is already gliding visibly into the front Z-plane at t = 0.00 so frame 0 opens with immediate visual authority, followed every 0.075 cycle beat by Cards 02 ('MRR Milestone'), 03 ('Zero Downtime'), and 04 ('Global Sync') projecting smoothly forward from subtle perspective depth (z-scale 0.84 -> 1.00, Y-offset glide, subtle 3D yaw tilt settling to crisp alignment) via critically-tuned spring overshoot easing.
- Luminous cascade hold & Fresnel rim sweep (t = 0.34 to 0.84): all four frosted-glass notification cards float in staggered 3D parallax harmony with gentle phase-offset vertical buoyancy (±3.5px), real-time animated micro-sparkline / pulse telemetry inside each card, and synchronized diagonal Fresnel specular rim light ribbons gliding smoothly across each card's top-left-to-bottom-right chamfered glass border.
- Graceful forward depth handoff (t = 0.84 to 1.00): cards release smoothly forward-upward with soft optical defocus fade as the next cycle's leading aurora surge and Card 01 silhouette warm cleanly into frame, preserving a seamless 60fps loop.
- Subtle desktop pointer parallax gently tilts the 3D cascade perspective and Fresnel specular angle on hover without affecting deterministic WebM/PNG export parity; under prefers-reduced-motion: reduce, park deterministically at the peak 4-card composition frame (t = 0.52) while keeping scrubbing, editing, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D volumetric aurora ribbons, soft star-dust optical bokeh particles, 3D perspective translucent frosted-glass cards with simulated refraction tinting, directional Fresnel specular rim light gradients, crisp vector notification glyphs, and live micro-sparklines on midnight aurora (#060D18). Zero external photographs, zero bitmaps, and zero commercial hardware or OS bezels.

## Tone
Luminous, atmospheric, optical, kinetic, and engineering-crisp — midnight aurora depth paired with surgical frosted-glass clarity and silky spring physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-glass-notification-cascade-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
