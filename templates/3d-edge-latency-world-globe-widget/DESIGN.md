---
name: "3D Edge Latency World Globe Widget"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#080A0F"
  carbon_card_surface: "#0E131D"
  elevated_slate_surface: "#141B29"
  architectural_hairline: "#1F293D"
  electric_cyan_signal: "#22D3EE"
  signal_emerald: "#34D399"
  pure_porcelain_ink: "#F1F5F9"
  cool_slate_muted: "#94A3B8"
typography:
  component_heading_metric_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_labels_controls: { family: "Inter", weights: [400, 500, 600] }
  latency_numbers_pop_codes_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Pure centered stage with min-h-screen flex items-center justify-center p-4 sm:p-8. Standalone card constrained to max-w-[680px] w-full with 20px–24px internal padding, 12px–16px internal rhythm, and zero outer clutter."
radius: "20px outer card radius, 12px inner telemetry sub-cards, 9999px pill radius on region selectors, latency badges, and the bottom-right corner chrome pill."
---

# 3D Edge Latency World Globe Widget — Design System

## Overview
Build a museum-grade standalone UI component for [BRAND]: a compact interactive 3D dotted-matrix edge network globe widget showcasing [POP_COUNT] global PoPs, animated great-circle packet arcs, clickable region camera focus pills, and live sub-30ms latency badges. Present ONLY this single centered component on a pure uniform deep obsidian studio canvas (#080A0F) with zero headers, navigation bars, marketing copy blocks, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Frontend engineers, developer-tool founders, and product designers who want a drop-in dark infrastructure telemetry card demonstrating global low-latency reach.
- Tone: Architectural, precision-engineered, high-contrast, quiet confidence.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Backdrop** `#080A0F` — Flat uniform full-viewport studio canvas behind the centered component
- **Carbon Card Surface** `#0E131D` — Primary standalone component card shell and telemetry panels
- **Elevated Slate Surface** `#141B29` — Interactive region pills, metric tiles, and corner chrome pill fill
- **Architectural Hairline** `#1F293D` — 1px precision borders, dividers, and subtle grid accents
- **Electric Cyan Signal** `#22D3EE` — Active globe packet arcs, selected region highlight, and primary PoP beacon rings
- **Signal Emerald** `#34D399` — Sub-30ms latency badges, live healthy indicator pulse, and secondary packet arc trails
- **Pure Porcelain Ink** `#F1F5F9` — Primary titles, active latency numbers, and selected pill text
- **Cool Slate Muted** `#94A3B8` — Secondary labels, inactive region buttons, and unit descriptors (WCAG AA compliant on dark surfaces)

## Typography
- **Component Heading & Metric Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Labels & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Latency Numbers, PoP Codes & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure centered stage with min-h-screen flex items-center justify-center p-4 sm:p-8. Standalone card constrained to max-w-[680px] w-full with 20px–24px internal padding, 12px–16px internal rhythm, and zero outer clutter.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn precision visuals: high-DPI HTML5 2D Canvas rendering a 3D projected dotted-matrix Earth with accurate procedural continent land dots, ocean graticule hints, radial atmospheric rim glow, luminous packet arcs, and custom inline Lucide icons. Zero external images or map tiles.

## Shapes
- Border radius: 20px outer card radius, 12px inner telemetry sub-cards, 9999px pill radius on region selectors, latency badges, and the bottom-right corner chrome pill. (token: `full`)

## Components
- Pure Studio Stage Canvas (Full viewport flex container (min-h-screen w-full flex items-center justify-center bg-[#080A0F] p-4 sm:p-8 overflow-x-hidden). The standalone component card wraps inside a clean container marked data-vf-component-root with max-w-[680px] w-full.)
- Widget Header & Live Status Strip (Horizontal flex row with 1px bottom hairline divider (#1F293D), px-5 py-3.5 on desktop and px-4 py-3 on 390px mobile, flex-wrap gap-2 so nothing clips or overflows on narrow screens.)
- Interactive 3D Dotted-Matrix Globe Stage (Responsive aspect-square / fixed-height canvas container (340px tall on desktop, 270px tall on 390px mobile) spanning full card width with radial vignette blending seamlessly into #0E131D card walls. Callout badges clamp inside canvas bounds so no label ever clips.)
- Region Focus Selector Bar (Clean single-row pill strip on desktop and horizontally wrapping compact pill grid on 390px mobile inside px-5 py-3 border-t border-[#1F293D], keeping every touch target at least 36px high with crisp focus rings.)
- Live Sub-30ms PoP Telemetry Strip (3-column grid (grid-cols-1 sm:grid-cols-3 gap-2.5) inside px-5 pb-5 pt-2, each tile styled with #141B29 surface, 1px #1F293D border, rounded-xl, and tabular-nums alignment so numbers never jitter.)
- Corner Stage Chrome & TSX Code Drawer (Outer wrapper fixed bottom-4 right-4 z-50 with data-vf-stage-chrome attribute. Pill stays under 220px wide and 36px tall so it never overlaps the centered component on desktop or mobile; when Code drawer opens, it renders as a crisp dark panel (max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh]) anchored above the bottom-right pill with scrollable syntax-tinted code.)

## Do's and Don'ts
- Don't: Do NOT render any page header, top navbar, marketing headline, explanatory paragraph, or page footer outside the centered standalone component.
- Don't: Do NOT omit data-vf-stage-chrome on the outer wrapper containing the bottom-right floating controls pill and its collapsible TSX code drawer.
- Don't: Do NOT distort the component to fill 1440px width; keep the card within realistic drop-in proportions (max-w-[680px]).
- Don't: Do NOT use WebGL contexts that can fail or render blank in headless Chromium; use deterministic high-DPI HTML5 2D Canvas 3D projection and draw frame 1 synchronously on mount.
- Don't: Do NOT include any real cloud, CDN, infrastructure, or SaaS brand names, trademarks, or competitor names anywhere in copy, PoP labels, or code.
- Don't: Do NOT display any calendar dates or 4-digit years anywhere in the UI or sample telemetry.
- Don't: Do NOT make external network requests, load CDN fonts/scripts, load external map tiles, or emit source maps in dist/.
- Don't: Do NOT hide the component or any section with opacity: 0 or clip-path awaiting scroll observers.

## Motion
- Continuous 60fps 3D globe auto-rotation (0.14 rad/s) pausing smoothly during pointer drag and gliding with damped angular velocity inertia (0.94 decay per frame) on release
- Smooth quaternion/spherical interpolation (650ms cubic ease-out) rotating the globe to center the clicked region's primary PoP cluster whenever a region pill is selected
- Animated great-circle packet arcs flowing continuously along elevated 3D quadratic arcs with luminous leading photon dots and expanding arrival ripple rings every 1.8s–2.6s
- Spring pill selection transition (240ms cubic-bezier(0.22, 1, 0.36, 1)) on active region tabs and metric value refresh
- Full prefers-reduced-motion compliance: freezes auto-spin and packet animation at an iconic crisp mid-flight arc composition while keeping click-to-rotate and region inspection fully responsive

## Imagery
100% code-drawn precision visuals: high-DPI HTML5 2D Canvas rendering a 3D projected dotted-matrix Earth with accurate procedural continent land dots, ocean graticule hints, radial atmospheric rim glow, luminous packet arcs, and custom inline Lucide icons. Zero external images or map tiles.

## Tone
Architectural, precision-engineered, high-contrast, quiet confidence.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-edge-latency-world-globe-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
