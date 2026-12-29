# Bento Live System Status Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#070A10) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sleek bento service-health uptime telemetry card featuring a glowing pulsing emerald operational beacon ('[STATUS_HEADLINE] · [UPTIME_VALUE]'), segmented region tab pills (US-East, EU-Central, AP-Tokyo) switching live regional metrics, an interactive 60-day status pill bar where hovering or focusing any day reveals a floating tooltip card with exact latency and incident detail (using relative day offsets only, zero calendar years), a compact 3-cell tabular telemetry strip, an expandable recent incident log row nested cleanly at the card footer, and subtle gesture-gated Web Audio telemetry ping feedback. Mute toggle, status-simulation Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend engineers, SaaS founders, and developer-tools design teams building high-trust observability and service-status bento widgets in React and Tailwind CSS.
- Goal: Showcase one iconic dark bento system-status telemetry card centered on a pure obsidian studio stage where the glowing emerald beacon, 60-day hoverable pill bar with floating latency tooltip, region switching, expandable incident drawer, and tactile Web Audio pings feel crisp, instantaneous, and production-ready.
- Tone: Surgical, calm, dark-mode obsidian precision, quiet operational trust, and clean bento minimalism.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/status.ts, src/lib/telemetryAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/UptimePillBar.tsx, src/components/BentoSystemStatusBar.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #070A10 with zero viewport-wide radial gradients, wide ambient blobs, or edge vignettes! Keep the subtle emerald beacon glow strictly tight around the 10px status indicator inside the card.
  - Build src/content.ts with deterministic, rich 60-day telemetry arrays for 3 selectable regions: 'US-East' (default, 99.98% uptime, 18ms p95, 99.994% success, 14/14 PoPs, 2 amber minor latency days + 1 subtle rose brief routing blip), 'EU-Central' (99.99% uptime, 22ms p95, 99.997% success, 11/11 PoPs, 1 amber cache warmup day), and 'AP-Tokyo' (99.96% uptime, 27ms p95, 99.989% success, 9/9 PoPs, 3 amber days + 1 rose failover drill). Use ONLY relative day offsets ('Today', '1d ago', ..., '59d ago') and relative durations ('6m', '11m') — NEVER calendar dates or years.
  - Build src/components/UptimePillBar.tsx rendering 60 sculpted vertical rounded capsule bars across the bento inset track (zero horizontal overflow at 390px mobile and 1440px desktop). Hovering, focusing, or tapping any day bar smoothly elevates that bar and displays a floating precision dark tooltip card positioned directly above the bar (horizontally clamped inside the card bounds so it never clips) showing relative day offset, status dot/badge, uptime %, exact p95 latency in ms, and 1-line incident detail.
  - Include interactive region tab pills ('US-East', 'EU-Central', 'AP-Tokyo') with a smooth sliding active highlight capsule that updates the live beacon metrics, 60-day pill bar, 3 micro-KPI bento tiles, and recent incident log instantly.
  - Include an expandable recent incident log row at the bottom of the bento card showing the most recent resolved event summary in its collapsed bar and smoothly accordion-expanding (240ms cubic-bezier) to reveal 3 region-specific resolved incidents with severity dot, relative timestamp, duration pill, and concise resolution note.
  - Build src/lib/telemetryAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user click/key/pointerdown): synthesize a crisp soft harmonic telemetry ping when switching regions (distinct subtle interval per region), an ultra-soft damped tick when hovering degraded/incident day pills (throttled >=70ms so sweeping feels musical and never harsh), and a delicate mechanical detent click on incident drawer toggle.
  - Keep BentoSystemStatusBar.tsx cleanly decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Cloud Platform Name (default: "Vektor Cloud"). Invented infrastructure brand used in page title and exported TSX header.
- [STATUS_HEADLINE] — Operational Status Headline (default: "All Systems Operational"). Primary live health message paired beside the pulsing emerald beacon.
- [UPTIME_VALUE] — Default 60-Day Uptime Percentage (default: "99.98%"). Headline tabular uptime figure displayed for the default US-East region.
- [SERVICE_LABEL] — Monitored Service Scope Label (default: "Edge Compute & Telemetry API"). Compact secondary scope caption underneath the main operational headline.
- [INCIDENT_HEADING] — Expandable Incident Log Heading (default: "Recent Incident Log"). Title of the collapsible incident history row in the bento card footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-live-system-status-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Obsidian Stage `#070A10` — Default uniform 100dvh pure solid studio canvas backdrop
- Bento Graphite Shell `#0E131D` — Primary centered status card enclosure and floating tooltip background
- Bento Inset Cell `#131A27` — Recessed 60-day bar panel, micro-KPI bento tiles, and region segmented rail
- Slate Hairline Border `#212B3D` — Crisp 1px structural bento borders, active tab rings, and divider lines
- Telemetry Frost Ink `#F1F5F9` — Status headline, tabular metric figures, active region pill text (>15:1 contrast)
- Instrument Mist Slate `#8A96AC` — Service subtitle, 60-day axis captions, latency units, and inactive tabs (>6:1 contrast)
- Live Emerald Beacon `#10B981` — Pulsing operational status beacon, healthy 60-day status pills, and live pulse ring
- Mint Telemetry Highlight `#34D399` — Hovered operational capsule illumination and active uptime badge highlight
- Degraded Amber Signal `#F59E0B` — Elevated latency day capsules and minor degradation badges
- Incident Rose Signal `#F43F5E` — Brief partial-disruption capsule highlight and simulated fault state

### Typography
- Operational headline, region tabs & drawer headers: Plus Jakarta Sans (OFL), weights 500/600/700
- Service scope caption, tooltip incident summary & incident log body: Inter (OFL), weights 400/500/600
- Tabular uptime %, p95 latency, relative day offsets & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage placing ONE compact dark bento telemetry card dead-center over generous #070A10 obsidian margin. Desktop card width clamp(500px, 44vw, 592px) with 20px outer padding, 12px bento cell gutters, 14px inset cell padding, and >=40px accessible button/tab targets. Mobile 390x844 spans calc(100vw - 24px) with 14px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 22px outer bento shell with 1px hairline border; 14px inner bento sub-cells (60-day bar panel, KPI tiles, incident drawer); 12px floating hover tooltip card; 9999px full capsule for the 60 day pills, status beacon, region tab switcher, and bottom-right corner chrome pill.
- Motion: Glowing emerald operational beacon: smooth 2.4s radial ring pulse strictly localized within 20px of the status dot (static solid glow under prefers-reduced-motion).
- Motion: 60-day pill hover & floating tooltip: 150ms spring-crisp vertical scale-y lift (1.0 -> 1.14) and brightness bloom on the active day capsule paired with a 140ms smooth sliding precision tooltip card.
- Motion: Region tab switching: 220ms cubic-bezier(0.22, 1, 0.36, 1) sliding active pill highlight with smooth numeric/bar state transition across US-East, EU-Central, and AP-Tokyo.
- Motion: Expandable incident log drawer: 240ms smooth CSS grid-row accordion reveal inside the bento card footer with rotating chevron detent.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, disables beacon ping animation and switches transitions to clean instant cross-fades.
- Imagery: 100% pure code bento card surfaces, sculpted 60-day CSS/SVG health capsules, pulsing emerald beacon, and crisp Lucide icons — zero raster images, external fonts, or remote URLs.

## Pages & Sections
### [BRAND] — Bento Live System Status Bar (`index.html`)
1. **Pure Obsidian Studio Stage** — Full-viewport uniform solid pure obsidian canvas (#070A10) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Bento Live System Status Bar cleanly with generous dark studio margin.
   Layout: min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #070A10 canvas with zero viewport-wide gradients or edge halos.
2. **Bento Header, Emerald Beacon & Region Tab Switcher** — Top row of the centered #0E131D bento shell housing a softly pulsing emerald status beacon next to '[STATUS_HEADLINE] · [UPTIME_VALUE]' in crisp tabular typography and '[SERVICE_LABEL]' below, paired with an interactive segmented region tab rail ('US-East', 'EU-Central', 'AP-Tokyo') that switches regional uptime, latency, 60-day pill history, and incident records while triggering a soft Web Audio telemetry ping.
   Layout: flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-4 border-b border-[#212B3D]/80.
   Motion: Localized 2.4s emerald beacon ping and 220ms sliding active region tab pill.
3. **Interactive 60-Day Status Pill Bar & Floating Latency Tooltip** — Primary inset bento panel (#131A27) showcasing 60 sculpted vertical capsule bars representing the past 60 days of service health (emerald operational, amber elevated latency, rose brief partial disruption). Hovering, focusing, or tapping any capsule illuminates it and opens a precision floating tooltip card right above the bar with relative day offset ('Today', '4d ago', '19d ago' — zero calendar years), status badge, exact uptime %, p95 latency in ms, and 1-line incident summary. Beneath the capsules sit axis labels ('60 days ago', regional uptime summary, 'Today') followed by a crisp 3-column bento micro-KPI strip displaying p95 Latency, Success Rate, and Active PoPs.
   Layout: mt-4 rounded-[14px] bg-[#131A27] border border-[#212B3D] p-3.5 sm:p-4 relative; 60-pill flex/grid row h-9 gap-[2px] sm:gap-[3px] items-stretch; 3-column KPI bento grid mt-3 grid-cols-3 gap-2.5.
   Motion: 150ms hovered capsule lift + smooth horizontally clamped floating tooltip reveal.
4. **Expandable Recent Incident Log Footer Row** — Integrated bento footer cell inside the card displaying '[INCIDENT_HEADING]', the latest resolved incident headline pill ('Edge cache rebalance · 4d ago · 6m'), and a crisp chevron trigger. Clicking smoothly expands the accordion inside the card to list 3 region-specific resolved incidents with severity dot, relative time marker, duration pill, and concise technical resolution note.
   Layout: mt-3 rounded-[14px] bg-[#131A27] border border-[#212B3D] overflow-hidden; clickable full-width header button min-h-[44px] px-3.5 py-2.5.
   Motion: 240ms cubic-bezier(0.22, 1, 0.36, 1) accordion expansion and 180deg chevron rotation.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal dark obsidian capsule pill (height 38px, border #212B3D, bg-[#0E131D]/95 backdrop-blur-md) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a compact dark popover allowing live state simulation ('Operational', 'Degraded Latency', 'Incident Alert'), toggling the 3-cell KPI strip visibility, expanding/collapsing the incident drawer, or resetting to defaults. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (BentoSystemStatusBar.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for telemetry status and corner chrome controls (Activity, CheckCircle2, AlertTriangle, ChevronDown, Globe, Clock, Zap, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, RotateCcw, X).
- font: Self-hosted via @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing copy, full multi-page status site, sidebar, or page footer outside the centered bento status card.
- Do NOT paint viewport-wide radial gradients, background glow halos, or colored vignettes touching the edges of the #070A10 pure obsidian stage; keep the outer viewport perimeter strictly uniform solid #070A10.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (2024, 2025, 2026) or absolute calendar dates anywhere in tooltips, axis labels, or incident logs; use strictly relative offsets like 'Today', '4d ago', '60 days ago'.
- Do NOT use real cloud vendor, monitoring company, or status-page brand names.
- Do NOT load external audio files, CDN fonts, or external network requests; synthesize telemetry pings purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never clip the 60-day hover tooltip outside the card or viewport.
- Do NOT import demo chrome inside BentoSystemStatusBar.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-live-system-status-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
