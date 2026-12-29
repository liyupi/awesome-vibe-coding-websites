---
name: "Magnetic Floating Navbar"
rounded: "full"
colors:
  obsidian_canvas: "#090B11"
  elevated_graphite: "#121622"
  electric_indigo: "#4F46E5"
  solar_amber: "#F59E0B"
  porcelain_studio: "#F4F6FB"
  ice_ink: "#F1F5F9"
  slate_muted: "#94A3B8"
  hairline_rim: "#23293A"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight architectural studio rhythm: 56px top bar, centered interactive canvas occupying 58–64% of desktop viewport height (min-h-[440px] on desktop, compact min-h-[380px] on 390px mobile), 16px–20px internal dock padding, max-w-[1120px] studio container with generous breathing room around the floating navbar."
radius: "Full pill capsules (9999px) for the floating navbar shell, magnetic highlight indicator, and CTA buttons; 20px–24px for the morphing mega-dropdown drawer, command modal, and studio stage frame; 12px for preset chips and code drawer inner blocks."
---

# Magnetic Floating Navbar — Design System

## Overview
An atomic single-component interactive studio showcasing a generously scaled, centered Magnetic Floating Navbar for [BRAND] on a full-bleed atmospheric canvas, paired with minimal theme and preset controls, a live responsive width slider, procedural Web Audio ticks, and a dynamic copyable React + Tailwind TSX drawer.

- Audience: Frontend developers, design engineers, and UI craftsmen auditioning and copying a tactile floating navigation component for modern React web apps.
- Tone: Precision instrument studio: tactile, crisp, atmospheric, and stripped of marketing clutter so every pixel serves the interactive component.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Canvas** `#090B11` — Default dark studio canvas background with subtle technical grid
- **Elevated Graphite** `#121622` — Floating navbar capsule shell, dropdown drawer surface, and control dock background
- **Electric Indigo** `#4F46E5` — Primary accent ([ACCENT_COLOR]) powering the magnetic highlight aura, primary CTA pill, and focus rings
- **Solar Amber** `#F59E0B` — Secondary warm chromatic counterpart for ambient stage glow, active status dot, and highlight telemetry accents
- **Porcelain Studio** `#F4F6FB` — Light backdrop mode canvas surface paired with #0F172A primary ink
- **Ice Ink** `#F1F5F9` — High-contrast primary typography on dark and glass studio surfaces
- **Slate Muted** `#94A3B8` — Secondary descriptions, keyboard shortcut hints, and mono telemetry labels
- **Hairline Rim** `#23293A` — 1px precision borders on floating capsules, panels, and sliders

## Typography
- **display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight architectural studio rhythm: 56px top bar, centered interactive canvas occupying 58–64% of desktop viewport height (min-h-[440px] on desktop, compact min-h-[380px] on 390px mobile), 16px–20px internal dock padding, max-w-[1120px] studio container with generous breathing room around the floating navbar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft: geometric inline SVG [BRAND] emblem, crisp Lucide icons (1.75px stroke), subtle CSS radial chromatic halos and 24px technical dot-grid pattern, plus an animated abstract SVG signal/latency card inside the Platform dropdown panel. Zero bitmap photos or external image URLs.

## Shapes
- Border radius: Full pill capsules (9999px) for the floating navbar shell, magnetic highlight indicator, and CTA buttons; 20px–24px for the morphing mega-dropdown drawer, command modal, and studio stage frame; 12px for preset chips and code drawer inner blocks. (token: `full`)

## Components
- Minimal Studio Header Bar (Full-width sticky single-row studio header (h-14, px-4 sm:px-6, max-w-[1160px] mx-auto) with hairline bottom divider. On 390px mobile, labels compact cleanly to icons + short pills with zero wrapping or overflow.)
- Interactive Studio Canvas & Centered Floating Navbar (Centered rounded-3xl studio canvas (max-w-[1120px] mx-auto, min-h-[430px] sm:min-h-[470px], p-4 sm:p-8) with layered background switching cleanly across Dark (#090B11 obsidian + dual #4F46E5 indigo & #F59E0B amber radial glows + 24px dot matrix), Light (#F4F6FB porcelain grid + soft cobalt tint), and Glass (deep indigo-violet-teal atmospheric mesh gradient so real backdrop-blur refraction is unmistakable). Inside sits a centered resizable frame whose CSS max-width follows the Viewport Width slider (360px–960px, clamped gracefully to viewport width on mobile screens). Below 640px simulated width, the floating navbar switches to its compact mobile layout with [BRAND] emblem, compact CTA, and animated hamburger menu trigger that opens a spring-animated mobile navigation sheet directly inside the stage.)
- Command Palette Overlay (Cmd/Ctrl+K) (Centered modal dialog anchored inside the viewport with dimmed blurred backdrop, max-w-[520px] w-[calc(100%-2rem)], rounded-2xl surface matching the active studio theme, clean hairline dividers, and visible keyboard shortcut pills.)
- Tactile Preset & Live Prop Control Dock (Centered architectural toolbar (max-w-[1120px] mx-auto, mt-4, rounded-2xl, p-4) using a responsive flex/grid layout (4 columns for controls on desktop, clean 2-column or stacked grid on 390px mobile with >= 40px touch targets and zero horizontal overflow).)
- Collapsible Copyable Code & TSX Studio Drawer (Max-w-[1120px] mx-auto, mt-4, rounded-2xl code workbench panel with dark obsidian code well (#0B0E17), line numbers gutter, horizontal scroll containment inside the code block (never overflowing the outer page), and crisp syntax token coloring built purely in TypeScript.)
- Minimal Studio Micro-Footer (Max-w-[1120px] mx-auto, py-6 px-2 flex flex-wrap items-center justify-between gap-3 text-xs muted monospace.)

## Do's and Don'ts
- Don't: Do NOT build a multi-section marketing website, landing page hero copy, pricing table, testimonials, or unrelated UI cards—keep the page strictly an atomic single-component interactive studio centered on the Magnetic Floating Navbar.
- Don't: Do NOT include any external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in HTML, CSS, JS, comments, or even inside the copyable TSX code strings.
- Don't: Do NOT use href="./" on interactive demo links; use href="#" with event.preventDefault() so clicking nav links triggers in-studio feedback without reloading or leaving the page.
- Don't: Do NOT mention VibeFather, any competitor, or any real tech company brand names inside the demo UI, copy, navigation items, or generated TSX code (except the optional [CREDIT] footer slot).
- Don't: Do NOT include any calendar years, dates, timestamps, or copyright years anywhere on the page.
- Don't: Do NOT ship external MP3/WAV audio files; synthesize all optional mechanical ticks and chimes purely with the browser Web Audio API, initialized only after the first user gesture and paired with a clear mute toggle.
- Don't: Do NOT use restricted component library source code (Aceternity UI, Tailwind Plus, etc.) or commercial fonts.
- Don't: Do NOT use clip-path or opacity:0 intersection traps that can leave content blank; every primary studio element must be immediately visible and interactive on load.
- Don't: Do NOT emit source maps in production builds (build.sourcemap: false) and ensure zero console errors and zero horizontal overflow at both 1440×900 desktop and 390×844 mobile.

## Motion
- Shared layoutId spring pill glides smoothly across hovered or focused nav items using configurable stiffness/damping (Soft: 260/28, Crisp: 420/32, Hyper: 620/34)
- Continuous pointer-tracking magnetic offset subtly pulls the active highlight pill (up to ±7px X, ±3px Y) and CTA button toward cursor position, scaled live by the Magnetic Pull slider
- Morphing dropdown drawer animates smoothly in container height/width and cross-slides tab contents horizontally according to panel index without unmounting between Platform and Modules
- Viewport width simulation smoothly interpolates frame width and springs cleanly between horizontal pill mode (>= 640px) and compact mobile menu capsule (< 640px)
- Optional procedural Web Audio API clicks synthesize soft filtered impulse ticks on hover detents, crisp low-pass snaps on dropdown open, and subtle chime on copy confirmation, strictly gated behind user gesture and mute toggle
- Global prefers-reduced-motion check replaces spring travel and ambient drift with instant, crisp opacity/state transitions

## Imagery
100% code-drawn vector craft: geometric inline SVG [BRAND] emblem, crisp Lucide icons (1.75px stroke), subtle CSS radial chromatic halos and 24px technical dot-grid pattern, plus an animated abstract SVG signal/latency card inside the Platform dropdown panel. Zero bitmap photos or external image URLs.

## Tone
Precision instrument studio: tactile, crisp, atmospheric, and stripped of marketing clutter so every pixel serves the interactive component.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-floating-navbar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
