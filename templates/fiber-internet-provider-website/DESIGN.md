---
name: "Fiber Internet Provider Website"
rounded: "full"
colors:
  deep_arctic_slate: "#0A1222"
  frosted_slate_glass: "#13213B"
  nordic_frost: "#F4F7FB"
  pure_porcelain: "#FFFFFF"
  architectural_hairline: "#D8E2EE"
  electric_optical_cyan: "#00B8D9"
  signal_cobalt: "#2563EB"
  optical_emerald: "#10B981"
  latency_amber: "#F59E0B"
  slate_ink: "#0F172A"
  steel_caption: "#475569"
typography:
  architectural_display_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_interface_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  telemetry_gbps_latency_specs: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Strict 8px architectural Swiss grid with 12-column desktop alignment inside a max-w-7xl (1280px) frame, 80px–96px section rhythm on desktop, 48px section spacing on mobile, and clean 20px–28px card interior padding."
radius: "Engineered architectural geometry: 16px on major glass telemetry panels and plan cards, 10px on interactive inputs and buttons, 6px on technical spec chips, and 999px pills on live status indicators."
---

# Fiber Internet Provider Website — Design System

## Overview
Build [BRAND], an architectural Nordic glass-and-slate next-generation symmetrical 10-Gbps fiber internet provider website featuring a live interactive address/ZIP fiber availability checker, a multi-device household bandwidth simulator comparing 1G / 2.5G / 10G symmetrical tiers with real-time latency and upload math, a transparent zero-hidden-fee flat-rate plan builder, an interactive code-drawn SVG optical router hardware schematic, a custom SVG metro fiber coverage map, and a live regional network status board.

- Audience: Homeowners, remote engineers, creative studios, gamers, and multi-person households comparing fiber broadband availability, symmetrical upload throughput, and transparent monthly internet pricing.
- Tone: Ultra-crisp, engineered, candid, and calm—Nordic industrial precision with zero telecom marketing fluff, zero teaser-rate tricks, and verifiable technical clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Arctic Slate** `#0A1222` — Architectural dark hero canvas, optical hardware lab backdrop, and footer shell
- **Frosted Slate Glass** `#13213B` — Translucent glass telemetry panels and hero availability console with subtle inner specular border
- **Nordic Frost** `#F4F7FB` — Crisp daylight structural background for bandwidth simulator, plan builder, and FAQ bands
- **Pure Porcelain** `#FFFFFF` — Elevated architectural cards, comparison tables, and interactive slider panels on light bands
- **Architectural Hairline** `#D8E2EE` — Crisp 1px grid rules, card edges, and technical table dividers on light surfaces
- **Electric Optical Cyan** `#00B8D9` — Primary strong chromatic accent illuminating hero fiber conduits, symmetrical throughput gauges, active schematic pins, and ready-zone highlights
- **Signal Cobalt** `#2563EB` — Secondary strong chromatic accent appearing directly in hero primary CTAs, recommended plan ribbons, and active backbone map routes
- **Optical Emerald** `#10B981` — Live node operational status dots, symmetrical availability confirmation, and zero-fee guarantee checks
- **Latency Amber** `#F59E0B` — Legacy coaxial upload bottleneck indicator and upcoming neighborhood build-out zones
- **Slate Ink** `#0F172A` — Primary high-contrast headings and body text on Nordic Frost and Porcelain surfaces
- **Steel Caption** `#475569` — Secondary descriptions and technical footnotes on light bands (paired with #94A3B8 on dark Arctic Slate)

## Typography
- **Architectural Display & Headlines** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Interface Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry, Gbps, Latency & Specs** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 8px architectural Swiss grid with 12-column desktop alignment inside a max-w-7xl (1280px) frame, 80px–96px section rhythm on desktop, 48px section spacing on mobile, and clean 20px–28px card interior padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn architectural and technical SVG visuals: bespoke geometric prism fiber mark for [BRAND], luminous animated hero optical waveguide telemetry graphic, interactive layered SVG optical gateway & XGS-PON ONT hardware schematic with clickable callout pins, code-drawn regional fiber ring coverage map for [SERVICE_REGION], and precision comparison bar graphics. Zero photographs, zero external map tiles, zero CDN URLs.

## Shapes
- Border radius: Engineered architectural geometry: 16px on major glass telemetry panels and plan cards, 10px on interactive inputs and buttons, 6px on technical spec chips, and 999px pills on live status indicators. (token: `full`)

## Components
- Sticky Nordic Glass Navigation Bar (Full-width 68px sticky bar over Deep Arctic Slate hero with 1280px max inner container and 1px subtle translucent hairline bottom border.)
- Architectural Hero & Live Address/ZIP Fiber Checker (12-column desktop split (7 columns headline + interactive checker, 5 columns luminous SVG optical telemetry visual) over a faint 32px architectural coordinate grid; stacks cleanly into a compact single column on 390px mobile.)
- Symmetrical Proof Strip (4-column desktop grid (2x2 on tablet/mobile) inside crisp Porcelain cards with 1px Architectural Hairline borders and IBM Plex Mono metric readouts.)
- Interactive Household Bandwidth & Latency Simulator (12-column split workbench (5 columns interactive controls + presets, 7 columns live telemetry readouts, headroom meters, and upload-time comparison bars), stacking neatly on mobile.)
- Transparent Flat-Rate Plan Builder (3-column equal-height plan grid above a full-width horizontal glass/porcelain summary bar with live monthly total in IBM Plex Mono; single-column cards on mobile.)
- Interactive Optical Gateway & ONT Hardware Schematic (12-column dark showcase split (7 columns interactive SVG orthographic hardware schematic with Front / Rear Port View toggle, 5 columns interactive engineering callout detail panel).)

## Do's and Don'ts
- Don't: Never mention or imitate any real telecom carrier, broadband ISP, satellite provider, or consumer networking hardware brand—use only [BRAND] and 100% invented product names.
- Don't: Never imitate recognizable commercial router patent silhouettes or use trademarked Wi-Fi Alliance logos—draw a clean, original geometric monolith schematic.
- Don't: Never load external map tiles, external speed-test APIs, CDN fonts, CDN scripts, or remote images—all lookups, maps, and loopback checks run deterministically in local TypeScript.
- Don't: Never display four-digit calendar years or real-world calendar dates anywhere in status feeds, uptime logs, FAQs, or footer lines.
- Don't: Never include promotional teaser-rate asterisks, hidden equipment fees, or dark-pattern checkout flows.
- Don't: Never render any third-party template credit badge, generator watermark, or external attribution link anywhere inside the website UI or footer—keep the storefront 100% branded to [BRAND].
- Don't: Use href='#' only on anchor links (with accessible buttons or event.preventDefault() smooth scrolling)—never include external URLs or root-relative dead routes.
- Don't: Never emit source maps in production builds or hide sections behind zero-opacity/clip-path IntersectionObserver traps.

## Motion
- Hero optical fiber light pulses stream smoothly along curved SVG glass conduits at 3.2s staggered intervals using GPU-composited stroke-dashoffset animations
- Address checker reveals simulated availability telemetry card with a crisp 220ms height/opacity transition and instant latency counter interpolation
- Bandwidth simulator bars, 10GB upload time estimates, and tier recommendation highlight recalculate synchronously on every slider or stepper change with 180ms cubic-bezier(0.22, 1, 0.36, 1) width transitions
- Optical router SVG schematic pins pulse softly in Electric Optical Cyan and highlight internal signal pathways to the selected component callout panel
- Coverage map fiber districts and backbone rings illuminate on hover or tap, dynamically filtering the adjacent peering hub latency rows

## Imagery
100% crisp code-drawn architectural and technical SVG visuals: bespoke geometric prism fiber mark for [BRAND], luminous animated hero optical waveguide telemetry graphic, interactive layered SVG optical gateway & XGS-PON ONT hardware schematic with clickable callout pins, code-drawn regional fiber ring coverage map for [SERVICE_REGION], and precision comparison bar graphics. Zero photographs, zero external map tiles, zero CDN URLs.

## Tone
Ultra-crisp, engineered, candid, and calm—Nordic industrial precision with zero telecom marketing fluff, zero teaser-rate tricks, and verifiable technical clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/fiber-internet-provider-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
