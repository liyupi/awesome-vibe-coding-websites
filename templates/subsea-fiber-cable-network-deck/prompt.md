# Subsea Fiber Cable Network Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A viewport-locked 16:9 interactive subsea fiber-optic cable consortium pitch deck ([BRAND], corridor '[CORRIDOR]', design capacity '[CAPACITY]', span '[ROUTE_KM]', headline RTT '[RTT_MS]'). Combines abyssal hydrographic Swiss aesthetics with interactive SVG route telemetry, a live optical latency/IRU calculator, and clickable armored cable layer diagrams.

- Audience: Infrastructure private equity investors, hyperscale network architects, telecom consortium partners, and sovereign digital ministries.
- Goal: Present a complex multi-hundred-million-dollar subsea cable engineering and commercial IRU thesis with unmistakable technical authority inside an interactive browser deck.
- Tone: Hydrographic Swiss engineering monograph — deep abyssal slate canvas paired with crisp chart-white analytical slides, marine cyan optical rays, and vermilion repeater markers.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a true 16:9 widescreen slide engine with zero vertical overflow on desktop (1440x900) and graceful stacked card presentation on mobile (390x844), supporting ArrowLeft/ArrowRight, Space, G (9-slide overview grid modal), N (presenter speaker notes drawer), F (fullscreen), and clickable progress pips.
  - Craft all visualizations in deterministic precision SVG: bathymetric depth-contour profile + interactive trans-oceanic landing-station map, clickable concentric subsea cable armor cross-section, interactive Fiber-Pair / Wavelength / IRU Term revenue & latency simulator, and capex waterfall chart.

## Variables
- [BRAND] — Subsea cable consortium name (default: "PelagicNet"). Invented subsea telecom infrastructure brand
- [CORRIDOR] — Primary trans-oceanic route corridor (default: "Lisbon — Azores — Halifax — Dublin"). Landing stations along the subsea trunk
- [CAPACITY] — Total cable design capacity (default: "480 Tbps"). Headline optical throughput metric
- [ROUTE_KM] — Total subsea route length (default: "7,640 km"). Trunk plus branching unit kilometers
- [RTT_MS] — Express low-latency round-trip time (default: "52.4 ms"). Headline optical propagation RTT
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/subsea-fiber-cable-network-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/subsea-fiber-cable-network-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/subsea-fiber-cable-network-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
