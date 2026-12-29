---
name: "Mobile Morphing Bottom Tab Bar"
rounded: "full"
colors:
  studio_daylight_backdrop: "#F5F6F8"
  frosted_light_dock: "#FFFFFF"
  frosted_obsidian_dock: "#121622"
  electric_cobalt: "#2563EB"
  deep_indigo: "#4F46E5"
  signal_coral: "#F43F5E"
  teal_mint: "#0D9488"
  slate_ink: "#0F172A"
  muted_slate: "#64748B"
typography:
  ui_display_labels: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  badges_code_snippet: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 16px horizontal safety padding (px-4) so the 376px dock fits 390px mobile with 0px overflow. Dock height 76px, inner horizontal padding 10px, 5 equal-feel grid columns (1fr 1fr 72px 1fr 1fr). Radial quick-create arc floats 82px above the center orb with crisp 12px visual breathing room between pills."
radius: "Dock outer capsule 28px (rounded-[28px]), spring-sliding active pill 20px (rounded-[20px]), center '+' orb 9999px (full circle), radial quick-create pills 9999px (full pill capsules), floating Controls & Code bar 9999px, collapsible drawer cards 20px."
---

# Mobile Morphing Bottom Tab Bar — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Morphing Bottom Tab Bar centered on a solid frosted-daylight studio backdrop (#F5F6F8). The ~376px rounded frosted glass dock features 4 navigation tabs ([TAB_LABELS]) with a real spring-sliding active pill highlight, a pulsing coral unread count badge on the Inbox tab, an elevated center '+' orb that rotates 45deg and fans open 3 radial quick-create actions ([QUICK_ACTIONS]), a light/dark dock theme switch, and procedural Web Audio mechanical tap clicks. All playground controls, copyable TSX code, and optional credit live inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Frontend developers, design engineers, and mobile web creators building tactile navigation bars and micro-interactions.
- Tone: Crisp, tactile, precision-engineered frosted daylight studio clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Daylight Backdrop** `#F5F6F8` — Pure uniform zero-chrome studio stage background across the full viewport
- **Frosted Light Dock** `#FFFFFF` — Translucent light glass dock capsule (rgba(255,255,255,0.88) + 20px blur) and radial action pill fill
- **Frosted Obsidian Dock** `#121622` — Translucent dark glass dock capsule (rgba(18,22,34,0.92) + 20px blur) when Dark bar mode is active
- **Electric Cobalt** `#2563EB` — Primary accent ([ACCENT_HEX]) for the center '+' orb, active pill outline, and active tab label/icon
- **Deep Indigo** `#4F46E5` — Secondary orb gradient stop creating optical jewel depth and specular glow on the center '+' button
- **Signal Coral** `#F43F5E` — Animated pulsing unread badge pill on the Inbox tab and accent dot for the Voice Clip radial action
- **Teal Mint** `#0D9488` — Icon accent for the New Note radial action pill and subtle confirmation chip check mark
- **Slate Ink** `#0F172A` — High-contrast primary labels on light surfaces and active icon fill
- **Muted Slate** `#64748B` — Inactive tab icons, subtle micro-labels, and secondary drawer control metadata

## Typography
- **UI Display & Labels** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Badges & Code Snippet** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 16px horizontal safety padding (px-4) so the 376px dock fits 390px mobile with 0px overflow. Dock height 76px, inner horizontal padding 10px, 5 equal-feel grid columns (1fr 1fr 72px 1fr 1fr). Radial quick-create arc floats 82px above the center orb with crisp 12px visual breathing room between pills.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted optical glass surfaces, layered ambient elevation shadows, crisp hairline top specular highlights, and razor-sharp Lucide vector icons. Zero photographs, zero external bitmaps, zero phone hardware bezels.

## Shapes
- Border radius: Dock outer capsule 28px (rounded-[28px]), spring-sliding active pill 20px (rounded-[20px]), center '+' orb 9999px (full circle), radial quick-create pills 9999px (full pill capsules), floating Controls & Code bar 9999px, collapsible drawer cards 20px. (token: `full`)

## Components
- Pure Studio Stage & Morphing Bottom Tab Bar (Full-viewport min-h-screen w-full bg-[#F5F6F8] flex items-center justify-center px-3 sm:px-6 overflow-x-hidden. Centered stage assembly max-w-[376px] w-full pt-28 pb-6 relative flex flex-col items-center justify-center so the fanned 3 radial pills (span ~344px, guaranteed inside 390px mobile viewport with 0px horizontal overflow) and the 76px-tall frosted glass dock sit visually centered as a balanced sculptural composition. The dock chassis uses grid-cols-[1fr_1fr_68px_1fr_1fr] items-center relative h-[76px] rounded-[28px] px-2.5 with an absolute pointer-events-none sliding pill behind the tabs and a center elevated 54px orb (-translate-y-3.5) with a crisp surface halo ring and multi-layer cobalt ambient glow.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed wrapper div at fixed bottom-4 right-4 z-50 with attribute data-vf-stage-chrome. Compact horizontal frosted capsule pill (height 40px, rounded-full, px-1.5, subtle shadow and 1px border). Popover drawers anchor directly above the pill (absolute bottom-12 right-0) with responsive widths w-[min(328px,calc(100vw-32px))] for Controls and w-[min(460px,calc(100vw-32px))] for Code, max-h-[72vh] overflow-y-auto, ensuring 0px horizontal overflow at 390px mobile width. Clicking outside or pressing Escape closes the active drawer cleanly.)

## Do's and Don'ts
- Don't: No outer page headers, hero titles, marketing descriptions, permanent sidebars, breadcrumbs, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone bezel, device frame, dynamic island, status bar clock, battery icon, or proprietary OS branding (no iOS, Apple, Android, or commercial mobile OS names).
- Don't: Always place the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, and keep both drawers closed by default on initial load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (inside data-vf-stage-chrome), never directly on the studio canvas.
- Don't: No backend, no external APIs, no CDN scripts or stylesheets, no remote fonts, and no external audio files; synthesize all tap/chime feedback locally with the Web Audio API only after first user gesture.
- Don't: No calendar dates or years anywhere in the UI copy or code comments shown to users.
- Don't: No competitor names or references anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and keep all component elements immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across every spring animation, radial fan reveal, and unread badge pulse.

## Motion
- Spring-sliding active tab highlight pill measures the active tab slot via ResizeObserver / offsetLeft + offsetWidth and interpolates horizontal position (x), width (w), and subtle travel scale-stretch via a real damped harmonic spring solver (default Snappy: stiffness 420, damping 30; Bouncy: stiffness 340, damping 19; Silk: stiffness 240, damping 28).
- Center '+' orb smoothly rotates from 0deg to 45deg with crisp tactile press scale (0.92 on pointerdown) while fanning 3 radial quick-create pills from the orb origin into a symmetric arc (left -102px/-72px, center 0px/-96px, right +102px/-72px) with 40ms staggered spring entrances and opacity ramps.
- Unread notification badge ('3') features a subtle continuous concentric coral pulse ring (2.2s ease-out infinite) and crisp pop-scale clear animation when the user taps the Inbox tab.
- Light/Dark dock theme toggle cross-fades surface background, hairline border, and icon inks smoothly over 260ms cubic-bezier(0.22, 1, 0.36, 1).
- All spring animations and pulse loops cleanly collapse to crisp instant transitions when prefers-reduced-motion: reduce is enabled.

## Imagery
100% code-crafted optical glass surfaces, layered ambient elevation shadows, crisp hairline top specular highlights, and razor-sharp Lucide vector icons. Zero photographs, zero external bitmaps, zero phone hardware bezels.

## Tone
Crisp, tactile, precision-engineered frosted daylight studio clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-morphing-bottom-tab-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
