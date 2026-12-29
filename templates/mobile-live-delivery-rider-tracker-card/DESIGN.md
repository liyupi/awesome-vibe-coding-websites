---
name: "Mobile Live Delivery Rider Tracker Card"
rounded: "full"
colors:
  cool_daylight_stage: "#F5F7FA"
  pure_glass_card: "#FFFFFF"
  cartographic_block_tint: "#EAF0F6"
  hairline_mist_border: "#E2E8F0"
  route_emerald: "#10B981"
  emerald_soft_wash: "#ECFDF5"
  slate_ink_primary: "#0F172A"
  calm_slate_muted: "#64748B"
  origin_amber_dot: "#F59E0B"
typography:
  status_headlines_milestones_courier_strip: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  eta_countdown_distance_order_tag_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Viewport fills 100svh with pure #F5F7FA canvas, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[392px] tracking card fits 390px mobile with 0px horizontal overflow. Vector map header stands 208px tall; inner body sections use 20px horizontal x 18px vertical padding with 16px vertical rhythm between status header, 4-step milestone rail, courier strip, and bottom live scrubber."
radius: "Outer tracker card 28px (rounded-[28px]), map floating ETA pill 9999px, courier inset strip 18px (rounded-[18px]), call/message micro-action buttons 9999px, quick-reply chips 9999px, corner Controls & Code pill 9999px, collapsible drawers 20px."
---

# Mobile Live Delivery Rider Tracker Card — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Live Delivery Rider Tracker Card centered on a clean cool daylight studio backdrop (#F5F7FA). The sculpted frosted-white card pairs an animated architectural SVG street-map header—featuring light cartographic blocks, a glowing emerald (#10B981) traversed route stroke, smoothly moving and rotating courier marker, and floating frosted ETA pulse pill—with 4 clickable fulfillment milestones (Confirmed, Preparing, On the Way, Arrived), a courier identity strip for [COURIER_NAME] with interactive Message quick-replies and simulated masked Call micro-actions, and an inline live progress scrubber with Simulate Play/Pause toggle. All extra playground triggers, copyable TSX code, and optional credit live strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Consumer logistics teams, mobile frontend developers, and product designers crafting live order status cards, map telemetry markers, and calm post-purchase tracking interfaces.
- Tone: Frosted daylight clarity, calm workspace precision, reassuring emerald logistics telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cool Daylight Stage** `#F5F7FA` — Pure uniform zero-chrome frosted daylight studio backdrop across the full viewport
- **Pure Glass Card** `#FFFFFF` — Elevated tracker card surface and frosted map badge fill with crisp specular border
- **Cartographic Block Tint** `#EAF0F6` — Subtle architectural vector city blocks, park contours, and calm inset courier strip surface
- **Hairline Mist Border** `#E2E8F0` — Crisp 1px structural dividers, card perimeter stroke, and remaining route track
- **Route Emerald** `#10B981` — Primary live traversed route arc, active milestone fill, ETA pulse dot, and verified arrival badge
- **Emerald Soft Wash** `#ECFDF5` — Active ETA status badge tint, subtle courier marker halo, and delivered confirmation chip
- **Slate Ink Primary** `#0F172A` — Primary status headlines, courier name, active ETA minutes, and dark vector rider marker fill
- **Calm Slate Muted** `#64748B` — Secondary order summary, vehicle note, inactive milestone labels, and remaining distance caption
- **Origin Amber Dot** `#F59E0B` — Warm origin kitchen pin marker and preparing-stage highlight cue

## Typography
- **Status Headlines, Milestones & Courier Strip** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **ETA Countdown, Distance, Order Tag & Code Drawer** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #F5F7FA canvas, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[392px] tracking card fits 390px mobile with 0px horizontal overflow. Vector map header stands 208px tall; inner body sections use 20px horizontal x 18px vertical padding with 16px vertical rhythm between status header, 4-step milestone rail, courier strip, and bottom live scrubber.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn light architectural cartographic SVG street map (rounded urban blocks, main avenues, soft mint park accents, river corner, origin kitchen node, destination home beacon, and custom geometric courier badge avatar). Zero photographs, zero remote map tiles, zero fake phone frames.

## Shapes
- Border radius: Outer tracker card 28px (rounded-[28px]), map floating ETA pill 9999px, courier inset strip 18px (rounded-[18px]), call/message micro-action buttons 9999px, quick-reply chips 9999px, corner Controls & Code pill 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Pure Daylight Studio Stage & Live Delivery Rider Tracker Card (Full-viewport min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center px-3 sm:px-6 py-6 overflow-x-hidden relative. Centered card w-full max-w-[392px] rounded-[28px] bg-white border border-[#E2E8F0] shadow-[0_24px_60px_-20px_rgba(15,23,42,0.12),0_4px_16px_-4px_rgba(15,23,42,0.05)] overflow-hidden. Map header h-[208px] w-full relative bg-[#F8FAFC] border-b border-[#EDF2F7]. Body sections px-5 py-4 space-y-4. Guarantees 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed outer wrapper at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full bg-white/92 backdrop-blur-md border border-[#E2E8F0] shadow-[0_8px_24px_-6px_rgba(15,23,42,0.12)] text-[#0F172A]. Collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(324px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px overflow on 390px mobile. Outside click or Escape dismisses active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero headlines, marketing paragraphs, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone bezel, device frame, notch, dynamic island, status bar clock, or battery icon around the tracking card.
- Don't: Never mention any real delivery platform, map provider, or mobile OS brand names (no Uber Eats, DoorDash, Meituan, Google Maps, Apple, or iOS anywhere in copy, labels, aria text, or code).
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the cool daylight studio stage.
- Don't: No calendar dates or years anywhere in UI copy, order tickets, or code snippets.
- Don't: No backend, no external map tile URLs, no real phone/SMS APIs, no CDN scripts or fonts, no external image requests, and no external audio files; render the entire street map in local SVG and synthesize subtle audio via Web Audio API only after first user gesture.
- Don't: No competitor names anywhere in copy, comments, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the delivery tracker card renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across courier route interpolation, GPS beacon rings, milestone transitions, and inline micro-action drawers.

## Motion
- Continuous courier route glide: smooth requestAnimationFrame interpolation moves the circular rider marker smoothly along the architectural SVG street curve while synchronously updating the emerald stroke-dashoffset trail, subtle tangent rotation, and live ETA minutes.
- Live beacon & ETA pulse: dual concentric translucent emerald rings expand softly around the courier marker (2.2s ease-out infinite) and the floating ETA pill live dot breathes gently to signal active telemetry.
- Milestone click tween: clicking any of the 4 milestones smoothly eases the route progress value over 520ms cubic-bezier(0.22, 1, 0.36, 1) to that stage's target checkpoint (10%, 34%, 68%, 100%) while sliding the milestone connector bar.
- Inline micro-action tray reveal: tapping Message or Call smoothly opens a compact frosted drawer tray beneath the courier row via 240ms height/opacity spring transition with subtle animated call waveform bars or instant quick-reply confirmation pills.
- Under prefers-reduced-motion: reduce, continuous beacon ring pulses and smooth automated interpolation switch cleanly to crisp instant milestone jumps and static high-contrast indicators.

## Imagery
100% original code-drawn light architectural cartographic SVG street map (rounded urban blocks, main avenues, soft mint park accents, river corner, origin kitchen node, destination home beacon, and custom geometric courier badge avatar). Zero photographs, zero remote map tiles, zero fake phone frames.

## Tone
Frosted daylight clarity, calm workspace precision, reassuring emerald logistics telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-live-delivery-rider-tracker-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
