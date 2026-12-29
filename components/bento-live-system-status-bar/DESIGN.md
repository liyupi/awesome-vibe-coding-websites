---
name: "Bento Live System Status Bar"
rounded: "full"
colors:
  pure_obsidian_stage: "#070A10"
  bento_graphite_shell: "#0E131D"
  bento_inset_cell: "#131A27"
  slate_hairline_border: "#212B3D"
  telemetry_frost_ink: "#F1F5F9"
  instrument_mist_slate: "#8A96AC"
  live_emerald_beacon: "#10B981"
  mint_telemetry_highlight: "#34D399"
  degraded_amber_signal: "#F59E0B"
  incident_rose_signal: "#F43F5E"
typography:
  operational_headline_region_tabs_drawer_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  service_scope_caption_tooltip_incident_summary_incident_log_body: { family: "Inter", weights: [400, 500, 600] }
  tabular_uptime_p95_latency_relative_day_offsets_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE compact dark bento telemetry card dead-center over generous #070A10 obsidian margin. Desktop card width clamp(500px, 44vw, 592px) with 20px outer padding, 12px bento cell gutters, 14px inset cell padding, and >=40px accessible button/tab targets. Mobile 390x844 spans calc(100vw - 24px) with 14px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "22px outer bento shell with 1px hairline border; 14px inner bento sub-cells (60-day bar panel, KPI tiles, incident drawer); 12px floating hover tooltip card; 9999px full capsule for the 60 day pills, status beacon, region tab switcher, and bottom-right corner chrome pill."
---

# Bento Live System Status Bar — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#070A10) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sleek bento service-health uptime telemetry card featuring a glowing pulsing emerald operational beacon ('[STATUS_HEADLINE] · [UPTIME_VALUE]'), segmented region tab pills (US-East, EU-Central, AP-Tokyo) switching live regional metrics, an interactive 60-day status pill bar where hovering or focusing any day reveals a floating tooltip card with exact latency and incident detail (using relative day offsets only, zero calendar years), a compact 3-cell tabular telemetry strip, an expandable recent incident log row nested cleanly at the card footer, and subtle gesture-gated Web Audio telemetry ping feedback. Mute toggle, status-simulation Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend engineers, SaaS founders, and developer-tools design teams building high-trust observability and service-status bento widgets in React and Tailwind CSS.
- Tone: Surgical, calm, dark-mode obsidian precision, quiet operational trust, and clean bento minimalism.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Obsidian Stage** `#070A10` — Default uniform 100dvh pure solid studio canvas backdrop
- **Bento Graphite Shell** `#0E131D` — Primary centered status card enclosure and floating tooltip background
- **Bento Inset Cell** `#131A27` — Recessed 60-day bar panel, micro-KPI bento tiles, and region segmented rail
- **Slate Hairline Border** `#212B3D` — Crisp 1px structural bento borders, active tab rings, and divider lines
- **Telemetry Frost Ink** `#F1F5F9` — Status headline, tabular metric figures, active region pill text (>15:1 contrast)
- **Instrument Mist Slate** `#8A96AC` — Service subtitle, 60-day axis captions, latency units, and inactive tabs (>6:1 contrast)
- **Live Emerald Beacon** `#10B981` — Pulsing operational status beacon, healthy 60-day status pills, and live pulse ring
- **Mint Telemetry Highlight** `#34D399` — Hovered operational capsule illumination and active uptime badge highlight
- **Degraded Amber Signal** `#F59E0B` — Elevated latency day capsules and minor degradation badges
- **Incident Rose Signal** `#F43F5E` — Brief partial-disruption capsule highlight and simulated fault state

## Typography
- **Operational headline, region tabs & drawer headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Service scope caption, tooltip incident summary & incident log body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular uptime %, p95 latency, relative day offsets & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE compact dark bento telemetry card dead-center over generous #070A10 obsidian margin. Desktop card width clamp(500px, 44vw, 592px) with 20px outer padding, 12px bento cell gutters, 14px inset cell padding, and >=40px accessible button/tab targets. Mobile 390x844 spans calc(100vw - 24px) with 14px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code bento card surfaces, sculpted 60-day CSS/SVG health capsules, pulsing emerald beacon, and crisp Lucide icons — zero raster images, external fonts, or remote URLs.

## Shapes
- Border radius: 22px outer bento shell with 1px hairline border; 14px inner bento sub-cells (60-day bar panel, KPI tiles, incident drawer); 12px floating hover tooltip card; 9999px full capsule for the 60 day pills, status beacon, region tab switcher, and bottom-right corner chrome pill. (token: `full`)

## Components
- Pure Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Bento Header, Emerald Beacon & Region Tab Switcher (flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-4 border-b border-[#212B3D]/80.)
- Interactive 60-Day Status Pill Bar & Floating Latency Tooltip (mt-4 rounded-[14px] bg-[#131A27] border border-[#212B3D] p-3.5 sm:p-4 relative; 60-pill flex/grid row h-9 gap-[2px] sm:gap-[3px] items-stretch; 3-column KPI bento grid mt-3 grid-cols-3 gap-2.5.)
- Expandable Recent Incident Log Footer Row (mt-3 rounded-[14px] bg-[#131A27] border border-[#212B3D] overflow-hidden; clickable full-width header button min-h-[44px] px-3.5 py-2.5.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing copy, full multi-page status site, sidebar, or page footer outside the centered bento status card.
- Don't: Do NOT paint viewport-wide radial gradients, background glow halos, or colored vignettes touching the edges of the #070A10 pure obsidian stage; keep the outer viewport perimeter strictly uniform solid #070A10.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (2024, 2025, 2026) or absolute calendar dates anywhere in tooltips, axis labels, or incident logs; use strictly relative offsets like 'Today', '4d ago', '60 days ago'.
- Don't: Do NOT use real cloud vendor, monitoring company, or status-page brand names.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize telemetry pings purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never clip the 60-day hover tooltip outside the card or viewport.
- Don't: Do NOT import demo chrome inside BentoSystemStatusBar.tsx or the exported Copy TSX snippet.

## Motion
- Glowing emerald operational beacon: smooth 2.4s radial ring pulse strictly localized within 20px of the status dot (static solid glow under prefers-reduced-motion).
- 60-day pill hover & floating tooltip: 150ms spring-crisp vertical scale-y lift (1.0 -> 1.14) and brightness bloom on the active day capsule paired with a 140ms smooth sliding precision tooltip card.
- Region tab switching: 220ms cubic-bezier(0.22, 1, 0.36, 1) sliding active pill highlight with smooth numeric/bar state transition across US-East, EU-Central, and AP-Tokyo.
- Expandable incident log drawer: 240ms smooth CSS grid-row accordion reveal inside the bento card footer with rotating chevron detent.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, disables beacon ping animation and switches transitions to clean instant cross-fades.

## Imagery
100% pure code bento card surfaces, sculpted 60-day CSS/SVG health capsules, pulsing emerald beacon, and crisp Lucide icons — zero raster images, external fonts, or remote URLs.

## Tone
Surgical, calm, dark-mode obsidian precision, quiet operational trust, and clean bento minimalism.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-system-status-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
