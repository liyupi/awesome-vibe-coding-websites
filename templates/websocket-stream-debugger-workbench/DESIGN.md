---
name: "WebSocket Stream Debugger Workbench"
rounded: "full"
colors:
  technical_paper: "#F5F6F3"
  sheet_surface: "#FFFFFF"
  obsidian_ink: "#11161D"
  electric_cobalt: "#0F4EE8"
  international_orange: "#E54814"
  signal_emerald: "#0D8A52"
  amber_warning: "#B4690E"
  slate_technical: "#4E5A68"
  grid_rule: "#D5DBE1"
typography:
  display_grotesque: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_sans: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  wire_monospace: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Precision 8px grid with dense 4px micro-steps inside the frame ledger and hex dump; 1px Grid Rule borders separating panes; full-bleed 1440px max-width engineering shell with 20px desktop padding and 12px mobile padding."
radius: "Crisp 2px technical panel corners, 4px buttons and filter chips, 9999px status beacons only."
---

# WebSocket Stream Debugger Workbench — Design System

## Overview
A daylight Swiss precision developer console for [BRAND] that simulates live bidirectional WebSocket and SSE event streams for [PRIMARY_DOMAIN], combining a multi-format JSON/Binary/Protobuf frame inspector, structural payload diff tree, live SVG latency waterfall with p50/p99 jitter telemetry, burst replay, custom payload emitter, and offline NDJSON export.

- Audience: Realtime systems engineers, backend and protocol developers, DevTools builders, and SRE teams who inspect event-driven sockets, diagnose tail latency, and test payload schemas.
- Tone: Daylight Swiss engineering precision: crisp, dense yet breathable, scannable, diagnostic, and completely free of marketing hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Technical Paper** `#F5F6F3` — Primary daylight Swiss workbench canvas background
- **Sheet Surface** `#FFFFFF` — Elevated console panes, frame ledger rows, and inspector panels
- **Obsidian Ink** `#11161D` — Primary text, structural headings, crisp borders, and active selection frames
- **Electric Cobalt** `#0F4EE8` — Primary hero signal color for inbound (IN) frames, live connection beacon, active tabs, and p50 latency line
- **International Orange** `#E54814` — Secondary hero signal color for outbound (OUT) frames, p99 tail-latency spikes, fault-injection alerts, and diff removals
- **Signal Emerald** `#0D8A52` — Handshake connected pill, SSE stream indicator, ACK confirmations, and diff additions
- **Amber Warning** `#B4690E` — Slow-frame markers (> 80ms), reconnect warnings, and modified diff field values
- **Slate Technical** `#4E5A68` — Secondary labels, byte sizes, relative session offsets (+00:04.218s), and wire type badges
- **Grid Rule** `#D5DBE1` — 1px architectural hairline borders dividing workbench columns and table rows

## Typography
- **Display Grotesque** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Sans** — IBM Plex Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Wire Monospace** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Precision 8px grid with dense 4px micro-steps inside the frame ledger and hex dump; 1px Grid Rule borders separating panes; full-bleed 1440px max-width engineering shell with 20px desktop padding and 12px mobile padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Swiss engineering SVG graphics: geometric pulse-frame brand emblem, multi-phase SVG latency waterfall chart with interactive bar selection and p50/p99 dashed threshold guides, live jitter distribution sparkline, and crisp technical badges. Zero external photographs or raster bitmaps.

## Shapes
- Border radius: Crisp 2px technical panel corners, 4px buttons and filter chips, 9999px status beacons only. (token: `full`)

## Components
- Console Header & Simulated Socket Toolbar (Sticky full-width daylight Swiss command strip on Sheet Surface #FFFFFF with a 1px Obsidian Ink bottom rule. Desktop spreads brand and endpoint left-center and transport/playback/export actions right; 390px mobile collapses neatly into a clean 2-row utility bar with horizontally scrollable or wrapped >= 44px controls and zero page overflow.)
- Hero Telemetry Strip & Live SVG Latency Waterfall (12-column Swiss bento telemetry band framed in crisp 1px Grid Rule cards: 5 columns for a 2x2 KPI metric matrix with bold tabular-nums JetBrains Mono figures, 7 columns for the live SVG Latency Waterfall & Jitter panel. Stacks vertically on < 1024px and 390px mobile while keeping the SVG responsive via viewBox.)
- Multi-Facet Stream Filter Ribbon & View Switcher (Single-row dense toolbar on desktop inside a Sheet Surface container with 1px rules; wraps cleanly into two compact rows on 390px mobile with full-width search field and scrollable filter chips.)
- Main Split Console: Bidirectional Frame Ledger & Multi-Format Payload Inspector (12-column desktop split console (6 columns scrollable Frame Ledger with sticky table header on left, 6 columns sticky Multi-Format Inspector on right) with crisp 1px vertical divider. On < 1024px and 390px mobile, switches smoothly between 'Stream Ledger' and 'Inspector' panels or stacks with compact card rows so zero horizontal scrolling occurs.)
- Structural Payload Diff Tree & Custom Payload Emitter Workbench (Balanced 2-column 6/6 Swiss split below the main console on desktop with 1px architectural borders; stacks cleanly to 1 column on < 1024px and 390px mobile.)
- NDJSON Export Bar & Engineering Console Footer (Full-width technical footer bar on Sheet Surface #FFFFFF separated by a 1px Obsidian Ink top rule; 3 balanced columns on desktop collapsing cleanly into stacked rows on 390px mobile.)

## Do's and Don'ts
- Don't: No real WebSocket connections, fetch calls, EventSource network dials, backend servers, databases, or external APIs; all streams, burst replays, latency timings, and server ACK responses are deterministically simulated on the client.
- Don't: Never load fonts, icons, or scripts from any external CDN (no fonts.googleapis.com, fonts.gstatic.com, cdn.jsdelivr.net, unpkg.com, or cdnjs); self-host all Fontsource packages and Lucide icons locally.
- Don't: Never emit source maps in production (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Never use href='./' or bare directory links; use href='#' for non-navigational placeholder footer links and native buttons for in-app actions.
- Don't: Never render calendar dates, real-world years, or ISO date timestamps inside frame logs or UI copy; express every frame timestamp strictly as a relative session offset such as +00:04.218s.
- Don't: Never reference real cloud vendors, observability platforms, API clients, browser DevTools brand names, or mention VibeFather inside the demo UI (except the optional [CREDIT] footer link).
- Don't: Never render an empty stream ledger or blank diff panel on first load; pre-populate 24 realistic deterministic frames and a pre-selected Frame A/B diff pair immediately on startup.
- Don't: Ensure zero horizontal overflow and zero console errors at both 1440x900 desktop and 390x844 mobile viewports, and honor prefers-reduced-motion everywhere.

## Motion
- Fast diagnostic transitions (150ms cubic-bezier(0.2, 0, 0, 1)) on frame selection, inspector tab switches, and JSON tree node expansion.
- Subtle Electric Cobalt or International Orange 400ms row-entry flash highlight as newly generated live frames prepend to the ledger.
- Smooth SVG bar-height and threshold-line updates inside the real-time latency waterfall with zero layout shift.
- Full prefers-reduced-motion compliance: disables row-entry flashes and live beacon pulse animations while keeping immediate functional updates.

## Imagery
100% code-drawn Swiss engineering SVG graphics: geometric pulse-frame brand emblem, multi-phase SVG latency waterfall chart with interactive bar selection and p50/p99 dashed threshold guides, live jitter distribution sparkline, and crisp technical badges. Zero external photographs or raster bitmaps.

## Tone
Daylight Swiss engineering precision: crisp, dense yet breathable, scannable, diagnostic, and completely free of marketing hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/websocket-stream-debugger-workbench · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
