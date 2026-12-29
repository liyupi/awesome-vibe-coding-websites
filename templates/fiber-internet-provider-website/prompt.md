# Fiber Internet Provider Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an architectural Nordic glass-and-slate next-generation symmetrical 10-Gbps fiber internet provider website featuring a live interactive address/ZIP fiber availability checker, a multi-device household bandwidth simulator comparing 1G / 2.5G / 10G symmetrical tiers with real-time latency and upload math, a transparent zero-hidden-fee flat-rate plan builder, an interactive code-drawn SVG optical router hardware schematic, a custom SVG metro fiber coverage map, and a live regional network status board.

- Audience: Homeowners, remote engineers, creative studios, gamers, and multi-person households comparing fiber broadband availability, symmetrical upload throughput, and transparent monthly internet pricing.
- Goal: Convert local visitors by proving fiber readiness at their address, demonstrating why symmetrical low-latency fiber outperforms asymmetric cable via interactive calculations, and letting them configure a flat-rate install slot in under a minute.
- Tone: Ultra-crisp, engineered, candid, and calm—Nordic industrial precision with zero telecom marketing fluff, zero teaser-rate tricks, and verifiable technical clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false } so static output runs cleanly at any relative subpath with zero source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and define Tailwind CSS 4 @theme tokens in src/index.css.
  - Structure the codebase into 18+ focused modular TypeScript and TSX files: src/content.ts (all editable copy, neighborhoods, ZIP lookup database, plan tiers, hardware callouts, peering hubs, and FAQs), src/types.ts, src/lib/availability.ts (deterministic local address/ZIP fiber readiness & hub latency lookup), src/lib/bandwidth.ts (live household download, upload, file-transfer, and loaded-latency calculation engine across 1G / 2.5G / 10G vs. legacy coax), src/lib/pricing.ts (flat-rate plan builder math with zero hidden fees), src/components/Navbar.tsx, src/components/HeroSection.tsx, src/components/AddressChecker.tsx, src/components/OpticalPulseVisual.tsx, src/components/MetricsRibbon.tsx, src/components/BandwidthSimulator.tsx, src/components/PlanBuilder.tsx, src/components/RouterSchematic.tsx, src/components/CoverageMap.tsx, src/components/NetworkStatusBoard.tsx, src/components/InstallTimeline.tsx, src/components/FaqAccordion.tsx, src/components/ReservationDrawer.tsx, and src/components/SiteFooter.tsx.
  - Persist the user's configured plan, checked address, and simulator preset in localStorage so refreshing keeps their customized quote ready.
  - Ensure all smooth scroll navigation uses accessible button controls or href='#' with event.preventDefault(), never external URLs or broken root paths.
  - Wrap every SVG pulse, optical fiber particle flow, and panel transition in prefers-reduced-motion support with all sections visible by default.

## Variables
- [BRAND] — Fiber ISP brand name (default: "Aetherline Fiber"). Invented fiber telecom brand name used in the header, hero, schematics, and footer. Never a real ISP.
- [SERVICE_REGION] — Primary coverage metro area (default: "Northbridge Metro"). Invented metro region shown in the coverage map, availability checker, and regional peering status board.
- [FLAGSHIP_SPEED] — Top symmetrical speed tier (default: "10 Gbps Symmetrical"). Headline optical throughput displayed in the hero badge and flagship plan card.
- [STARTING_PRICE] — Entry flat-rate monthly price (default: "$55/mo"). Transparent starting monthly rate for the 1 Gbps tier with zero equipment rental.
- [SUPPORT_HOURS] — Local engineering support promise (default: "24/7 Local Fiber Desk"). Short operational promise displayed in the trust strip and network status section.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fiber-internet-provider-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Arctic Slate `#0A1222` — Architectural dark hero canvas, optical hardware lab backdrop, and footer shell
- Frosted Slate Glass `#13213B` — Translucent glass telemetry panels and hero availability console with subtle inner specular border
- Nordic Frost `#F4F7FB` — Crisp daylight structural background for bandwidth simulator, plan builder, and FAQ bands
- Pure Porcelain `#FFFFFF` — Elevated architectural cards, comparison tables, and interactive slider panels on light bands
- Architectural Hairline `#D8E2EE` — Crisp 1px grid rules, card edges, and technical table dividers on light surfaces
- Electric Optical Cyan `#00B8D9` — Primary strong chromatic accent illuminating hero fiber conduits, symmetrical throughput gauges, active schematic pins, and ready-zone highlights
- Signal Cobalt `#2563EB` — Secondary strong chromatic accent appearing directly in hero primary CTAs, recommended plan ribbons, and active backbone map routes
- Optical Emerald `#10B981` — Live node operational status dots, symmetrical availability confirmation, and zero-fee guarantee checks
- Latency Amber `#F59E0B` — Legacy coaxial upload bottleneck indicator and upcoming neighborhood build-out zones
- Slate Ink `#0F172A` — Primary high-contrast headings and body text on Nordic Frost and Porcelain surfaces
- Steel Caption `#475569` — Secondary descriptions and technical footnotes on light bands (paired with #94A3B8 on dark Arctic Slate)

### Typography
- Architectural Display & Headlines: Space Grotesk (OFL), weights 500/600/700
- Body Copy & Interface Controls: Inter (OFL), weights 400/500/600/700
- Telemetry, Gbps, Latency & Specs: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Strict 8px architectural Swiss grid with 12-column desktop alignment inside a max-w-7xl (1280px) frame, 80px–96px section rhythm on desktop, 48px section spacing on mobile, and clean 20px–28px card interior padding.
- Radius: Engineered architectural geometry: 16px on major glass telemetry panels and plan cards, 10px on interactive inputs and buttons, 6px on technical spec chips, and 999px pills on live status indicators.
- Motion: Hero optical fiber light pulses stream smoothly along curved SVG glass conduits at 3.2s staggered intervals using GPU-composited stroke-dashoffset animations
- Motion: Address checker reveals simulated availability telemetry card with a crisp 220ms height/opacity transition and instant latency counter interpolation
- Motion: Bandwidth simulator bars, 10GB upload time estimates, and tier recommendation highlight recalculate synchronously on every slider or stepper change with 180ms cubic-bezier(0.22, 1, 0.36, 1) width transitions
- Motion: Optical router SVG schematic pins pulse softly in Electric Optical Cyan and highlight internal signal pathways to the selected component callout panel
- Motion: Coverage map fiber districts and backbone rings illuminate on hover or tap, dynamically filtering the adjacent peering hub latency rows
- Imagery: 100% crisp code-drawn architectural and technical SVG visuals: bespoke geometric prism fiber mark for [BRAND], luminous animated hero optical waveguide telemetry graphic, interactive layered SVG optical gateway & XGS-PON ONT hardware schematic with clickable callout pins, code-drawn regional fiber ring coverage map for [SERVICE_REGION], and precision comparison bar graphics. Zero photographs, zero external map tiles, zero CDN URLs.

## Pages & Sections
### Home (`index.html`)
1. **Sticky Nordic Glass Navigation Bar** — Fixed translucent slate-glass header (`backdrop-filter: blur(16px)`) featuring the geometric [BRAND] optical prism SVG mark, crisp navigation buttons that smooth-scroll to Speed Estimator, Plans, Hardware, Coverage, and Network Status, a compact live network health pill ('All 6 [SERVICE_REGION] Rings Operational · 1.8 ms median'), and a Signal Cobalt 'Check Address' CTA button. Mobile viewport collapses nav links into a clean accessible slide-down glass menu with >= 44px touch targets.
   Layout: Full-width 68px sticky bar over Deep Arctic Slate hero with 1280px max inner container and 1px subtle translucent hairline bottom border.
   Motion: Increases backdrop opacity slightly on scroll; live operational emerald indicator breathes gently.
2. **Architectural Hero & Live Address/ZIP Fiber Checker** — High-impact dark Deep Arctic Slate (#0A1222) split hero anchored by both Electric Optical Cyan (#00B8D9) and Signal Cobalt (#2563EB). Left column features an eyebrow pill ('XGS-PON PURE FIBER · [SERVICE_REGION]'), Space Grotesk headline ('Pure glass to your desk. [FLAGSHIP_SPEED] without fine print.'), concise subtitle highlighting true 1:1 upload/download, sub-2ms regional peering, and flat-rate pricing starting at [STARTING_PRICE], followed immediately by the interactive Address & ZIP Availability Checker console: text input for street address or 5-digit ZIP, 'Check Fiber' submit button, and three one-tap sample address chips ('418 Alder Ridge · 40110 — 10G Ready', '92 Harborview Terrace · 40118 — 2.5G Ready', '1405 Cedar Crest · 40129 — Next Phase'). Submitting instantly reveals a frosted-glass telemetry result card showing Fiber Readiness badge, Max Symmetrical Speed, Nearest Optical Hub & simulated ping (e.g., '1.6 ms to NB-Core-02'), and a 'Lock This Tier' CTA that jumps straight to the Plan Builder with that tier selected. Right column hosts an ultra-crisp code-drawn SVG Optical Waveguide & Live Telemetry Visual showing parallel cyan/cobalt glass fibers converging into a translucent home telemetry card comparing 10,000 Mbps Down / 10,000 Mbps Up / 1.6 ms Jitter against congested legacy coax.
   Layout: 12-column desktop split (7 columns headline + interactive checker, 5 columns luminous SVG optical telemetry visual) over a faint 32px architectural coordinate grid; stacks cleanly into a compact single column on 390px mobile.
   Motion: Animated optical photon pulses glide continuously along SVG fiber paths; checking an address smoothly expands the telemetry result card.
3. **Symmetrical Proof Strip** — Four crisp architectural stat cards bridging the dark hero into the Nordic Frost daylight workspace: '1:1 Upload Ratio' (identical upload & download on every tier), '1.8 ms Median Ping' (direct metro IXP fiber peering), '$0 Equipment Fee' (XGS-PON optical gateway included), and '[SUPPORT_HOURS]' (real network engineers, zero outsourced scripts).
   Layout: 4-column desktop grid (2x2 on tablet/mobile) inside crisp Porcelain cards with 1px Architectural Hairline borders and IBM Plex Mono metric readouts.
   Motion: Subtle border tint to Electric Optical Cyan on hover.
4. **Interactive Household Bandwidth & Latency Simulator** — 'What speed do I need?' interactive engineering workbench on Nordic Frost (#F4F7FB). Left panel provides five tactile interactive sliders/steppers plus three quick household presets ('Remote Duo', '4K Creator Loft', 'Pro Studio & Gaming House'): Connected Devices (2–60), Simultaneous 4K HDR Streams (0–8), Active HD Video Calls (0–10), Cloud Backups / Raw Video Uploads (Light / Heavy / Studio 4K), and Competitive Low-Latency Gaming Sessions (0–6). Right panel recalculates live in real time: Peak Concurrent Downlink & Uplink Demand (Mbps), Simulated Loaded Latency under full household load (ms), 25 GB RAW Project Upload Time comparison (e.g., '21s on 10G Fiber vs. 1m 24s on 2.5G vs. 3m 28s on 1G vs. 58m on Legacy Coax'), and three side-by-side comparison meters for 1 Gbps, 2.5 Gbps, and 10 Gbps symmetrical tiers with an animated Signal Cobalt 'Recommended Fit' badge and a 'Select Recommended Plan' button.
   Layout: 12-column split workbench (5 columns interactive controls + presets, 7 columns live telemetry readouts, headroom meters, and upload-time comparison bars), stacking neatly on mobile.
   Motion: Horizontal throughput meters and upload-time bars interpolate smoothly as controls move; recommended tier card elevates with a crisp cobalt ring.
5. **Transparent Flat-Rate Plan Builder** — Zero-hidden-fee pricing section contrasting three symmetrical flat-rate plans side by side: Fiber 1G ([STARTING_PRICE] flat — 1,000 Mbps up/down, 1x Wi-Fi 7 Optical Gateway included, ideal for 1–3 residents), Fiber 2.5G ($75/mo flat — 2,500 Mbps up/down, 2.5GbE wired ports, prioritized creator & remote-work headroom, tagged 'Most Popular' in Signal Cobalt), and Fiber 10G ($115/mo flat — 10,000 Mbps up/down, dual 10GbE SFP+/RJ45 ports, 99.99% uptime credit guarantee). Clicking any plan selects it in the live Flat-Rate Quote Bar below, where users toggle transparent add-ons: Extra Tri-Band Wi-Fi 7 Mesh Node (+$8/mo each, 0–3 nodes), Dedicated Static IPv4 Block (+$10/mo), and Whole-Home Battery Backup Mini-UPS (+$6/mo). A crisp itemized breakdown shows '$0 Router Rental · $0 Data Cap · $0 Annual Contract · $0 Surprise Promo Cliff' and opens the interactive Install Slot Reservation Drawer.
   Layout: 3-column equal-height plan grid above a full-width horizontal glass/porcelain summary bar with live monthly total in IBM Plex Mono; single-column cards on mobile.
   Motion: Selecting a tier shifts the active Signal Cobalt border and updates the itemized monthly total immediately.
6. **Interactive Optical Gateway & ONT Hardware Schematic** — Dedicated dark Deep Arctic Slate (#0A1222) industrial-design showcase featuring a large, precision code-drawn orthographic SVG hardware schematic of the original invented '[BRAND] X10' integrated optical router (clean geometric anodized slate monolith—never imitating any commercial brand router silhouette). Five numbered interactive Electric Optical Cyan callout pins sit on the schematic: (1) Direct XGS-PON Fiber Intake (SC/APC glass termination up to 10 Gbps symmetrical), (2) Quad-Band Wi-Fi 7 Antenna Array (320 MHz channels, Multi-Link Operation), (3) Dual 10GbE Wired Ports (1x SFP+ optical cage + 1x 10GBASE-T RJ45), (4) Passive Vapor-Chamber Aluminum Fin (whisper-quiet 0 dBA fanless acoustics), and (5) Open Local Telemetry Panel (zero cloud lock-in, bridge-mode ready). Clicking any pin or spec tab highlights its optical path on the SVG and updates the detailed engineering spec card beside it.
   Layout: 12-column dark showcase split (7 columns interactive SVG orthographic hardware schematic with Front / Rear Port View toggle, 5 columns interactive engineering callout detail panel).
   Motion: Switching between Front Architecture and Rear I/O Port views cross-fades cleanly; selected pin triggers an animated cyan trace along the schematic circuit line.
7. **Code-Drawn Metro Coverage Map & Live Service Status Board** — Two-column technical infrastructure section on Nordic Frost. Left side renders a crisp custom SVG Fiber Backbone & Neighborhood Coverage Map of [SERVICE_REGION] showing six invented districts (Alder Ridge, Harborview, Midvale Tech Quarter, South Quay, Birchwood Heights, Cedar Crest) connected by luminous Signal Cobalt & Cyan metro fiber rings and optical POP nodes. Clicking any district on the SVG map highlights its fiber ring, status ('10G Live', '2.5G Live', or 'Splicing in Progress'), active optical capacity, and typical install lead time. Right side presents a Live Regional Service Status & Peering Widget showing real-time simulated status for 5 core infrastructure relays ('NB-Core-01 Optical Ring — 99.998% uptime · 1.4 ms', 'Regional IXP Direct Peering — 1.9 ms', 'DNS Anycast Resolvers — 0.9 ms', 'XGS-PON Access Shelf East — Operational', 'Field Fiber Splicing Queue — Next-Day Slots Open') with a 'Run Simulated Loopback Check' button that runs a 1.5-second animated optical pulse test returning fresh simulated latency and 0.00% packet loss.
   Layout: 12-column split (7 columns interactive SVG metro ring map with legend, 5 columns live service status table + loopback diagnostic card), stacking cleanly on mobile.
   Motion: Selected neighborhood ring illuminates in bright cyan; simulated loopback test animates a sleek progress trace before displaying fresh millisecond diagnostics.
8. **Zero-Friction Install Process, Candid FAQ & Architectural Footer** — Three-step horizontal installation timeline ('1. Address & Optical Drop Survey', '2. Clean 45-Minute Wall-Plate Termination', '3. Instant Multi-Gig Activation — Test Before We Leave'), followed by an interactive 6-item candid FAQ accordion addressing real homeowner questions (bridge mode / bring-your-own-router, symmetrical upload difference, no promo-year price hikes, fiber wall entry aesthetics, static IPv4 & IPv6 /56 delegation, cancellation with zero early termination fees). Closes with a clean Deep Arctic Slate architectural footer containing [BRAND] prism mark, [SERVICE_REGION] fiber coverage summary, [SUPPORT_HOURS] badge, three clean navigation columns using href='#' links (with interactive Install Reservation Drawer trigger), and zero third-party credit badges.
   Layout: 3-step numbered horizontal rail, centered 840px FAQ accordion on Porcelain cards, and a 4-column Deep Arctic Slate footer collapsing cleanly on 390px mobile.
   Motion: FAQ rows expand smoothly with rotating chevron indicator; Install Reservation Drawer slides cleanly from the right (bottom sheet on mobile) with simulated slot confirmation.

## Assets
- icon: Install lucide-react (ISC) for crisp 1.5px architectural engineering icons (zap, wifi, server, shield-check, map-pin, activity, cpu, check, sliders, chevron-down, arrow-right, gauge, layers).
- image: All visuals are crisp code-drawn SVG and CSS graphics: geometric optical prism brand mark, animated hero fiber waveguide and telemetry visual, interactive orthographic SVG optical gateway & rear-port hardware schematic, interactive SVG metro fiber backbone coverage map, and bandwidth comparison meters. Zero photographs, zero stock images, zero external map tiles. List bundled dependencies and fonts in ASSETS.md.
- font: Self-host Space Grotesk (OFL-1.1), Inter (OFL-1.1), and IBM Plex Mono (OFL-1.1) via @fontsource packages bundled into dist/. Zero Google Fonts or external CDN links.

## Don'ts
- Never mention or imitate any real telecom carrier, broadband ISP, satellite provider, or consumer networking hardware brand—use only [BRAND] and 100% invented product names.
- Never imitate recognizable commercial router patent silhouettes or use trademarked Wi-Fi Alliance logos—draw a clean, original geometric monolith schematic.
- Never load external map tiles, external speed-test APIs, CDN fonts, CDN scripts, or remote images—all lookups, maps, and loopback checks run deterministically in local TypeScript.
- Never display four-digit calendar years or real-world calendar dates anywhere in status feeds, uptime logs, FAQs, or footer lines.
- Never include promotional teaser-rate asterisks, hidden equipment fees, or dark-pattern checkout flows.
- Never render any third-party template credit badge, generator watermark, or external attribution link anywhere inside the website UI or footer—keep the storefront 100% branded to [BRAND].
- Use href='#' only on anchor links (with accessible buttons or event.preventDefault() smooth scrolling)—never include external URLs or root-relative dead routes.
- Never emit source maps in production builds or hide sections behind zero-opacity/clip-path IntersectionObserver traps.

---
— Prompt by VibeFather · https://vibefather.ai/t/fiber-internet-provider-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
