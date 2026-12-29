## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure deep pitch obsidian black (#040507) so the luminous hairline spotlight border and telemetry micro-diagram glow with museum-grade contrast.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).
- **Drop-In Reusable Code First**: Keep the standalone component cleanly isolated in its own exported module so developers and AI agents can drop it straight into any codebase without ripping out demo scaffolding.

---

# Spotlight Border Bento Feature Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic UI component studio showcasing one generously scaled, centered interactive bento feature card for [BRAND]: a smooth cursor-tracking radial spotlight border paired with a subtle multi-plane parallax SVG routing micro-diagram, clickable node telemetry inspection, 4 curated dark and light material themes in a single finish bar, live spotlight tuning controls, optional synthesized Web Audio tactile ticks, and 1-click Copy TSX export.

- Audience: [AUDIENCE] and product designers crafting refined dark and light bento feature cards in React and Tailwind CSS.
- Goal: Present a single optical-grade spotlight border card above the fold on desktop and mobile so visitors immediately experience pointer tracking, inner SVG parallax, node inspection, and material switching, then copy clean self-contained React + Tailwind TSX in one click.
- Tone: Optical, precision-engineered, calm, and tactile — reminiscent of machined instrumentation rather than flashy marketing gradients.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/sora (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @tailwindcss/vite plugin, and build.sourcemap: false so all assets resolve cleanly under static deployment with zero source maps.
  - Import @fontsource/sora (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx; never load fonts from external CDNs.
  - Organize the codebase into at least 15 modular TypeScript files: src/content.ts, src/types/spotlight.ts, src/lib/materials.ts, src/lib/telemetryData.ts, src/lib/soundEngine.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/hooks/useSpotlightTracker.ts, src/components/StudioHeader.tsx, src/components/MaterialBar.tsx, src/components/SpotlightCard.tsx, src/components/EdgeRoutingDiagram.tsx, src/components/TuningDock.tsx, src/components/CodeDrawer.tsx, src/components/ClusterSpecStrip.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Bind all four material finishes (obsidian, slate, porcelain, bronze) via CSS custom properties under a single root [data-material] attribute in src/index.css so canvas, card shell, spotlight beam peak, hairline border, diagram conduits, and ink contrast stay synchronized with zero duplicate theme controls.
  - Update spotlight coordinates (--spot-x, --spot-y) and parallax offsets (--px-x, --px-y) directly on the card DOM element via requestAnimationFrame linear interpolation (lerp 0.18) in useSpotlightTracker.ts so pointer motion stays silky at 60fps without React render churn.
  - Add @media (hover: none), (pointer: coarse) rules in src/index.css to hide all keyboard keycap badges (.kbd-hint) on touch devices, and honor @media (prefers-reduced-motion: reduce) by freezing ambient orbit and parallax transforms.
  - Keep all copy, node telemetry specs, and default values centralized in src/content.ts and src/lib/telemetryData.ts so variable swaps flow automatically into both the live card and the exported TSX source.

## Variables
- [BRAND] — Studio / Platform Brand Name (default: "Helios Mesh"). Invented infrastructure or software brand shown in the studio header and schematic.
- [FEATURE_TITLE] — Bento Feature Card Heading (default: "Zero-Hop Edge Routing"). Concise 2–4 word feature title displayed inside the spotlight card.
- [FEATURE_SUMMARY] — Bento Feature Card Description (default: "Sub-millisecond ingress steering with deterministic failover across isolated regional PoPs."). Crisp 1–2 line technical summary below the feature title.
- [CARD_METRIC] — Default Highlighted Metric (default: "0.84 ms p99"). Primary tabular telemetry readout displayed for the default focused node.
- [AUDIENCE] — Target Builder Audience (default: "Frontend engineers and design systems teams"). Describes the intended reader in brief and specification copy.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spotlight-border-bento-feature-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Carbon Studio Stage `#090B10` — Default Obsidian studio backdrop with subtle 4% hairline calibration ticks and gentle top studio wash
- Obsidian Card Interior `#11151F` — Default matte card interior masked inside the 1.5px radial spotlight border frame
- Optical Cyan Beam `#38BDF8` — Primary radial spotlight border peak illumination and animated SVG packet pulses
- Amber Signal Node `#F59E0B` — Secondary optical accent highlighting focused regional node rings and failover telemetry badges
- Brushed Slate Body `#1E2534` — Brushed Slate material card interior paired with cool titanium #CBD5E1 spotlight rim and #121722 canvas
- Frosted Porcelain Stage `#F4F6F9` — Light Frosted Porcelain studio canvas paired with #FFFFFF card interior, #0F172A deep ink, and #0284C7 azure spotlight border
- Anodized Bronze Body `#241D18` — Warm Anodized Bronze material card interior paired with #16120F canvas and #E5A96F champagne-copper radial spotlight border
- Crisp Optical Ink `#F1F5F9` — High-contrast primary headline and metric text on dark material surfaces (>14:1 contrast)
- Cool Steel Subtext `#94A3B8` — Secondary descriptions, diagram labels, and pointer telemetry metadata (>6:1 WCAG AA contrast)

### Typography
- Display & Card Heading: Sora (OFL), weights 500/600/700
- Body & Studio Controls: Inter (OFL), weights 400/500/600
- Schematic, Metrics & Code: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Centered studio composition inside max-w-5xl; compact top bar 56px tall desktop (52px mobile); hero stage centers one generously scaled 520px-max-width SpotlightCard with 24px internal padding (18px on mobile) and restrained outer margins so the card, inner micro-diagram, live telemetry, and 1-click Copy TSX header action fit cleanly above the fold at both 1440x900 and 390x844.
- Radius: Outer spotlight border wrapper 24px (rounded-3xl) with 1.5px border ring and 22.5px inner masked surface; schematic chamber 16px (rounded-2xl); material chips and tuning controls 10px–12px; metric and coordinate badges 999px.
- Motion: Cursor-tracking radial spotlight border interpolates pointer coordinates via requestAnimationFrame (lerp 0.18) with configurable radius (180px–420px, default 280px) and border opacity intensity (40%–100%, default 85%), maintaining silky 60fps optical tracking.
- Motion: Ambient Lissajous orbit gently sweeps the spotlight along the card perimeter over a 12s loop before pointer entry or on touch devices, smoothly yielding to pointer/touch coordinates on hover or touch-drag.
- Motion: Three-plane micro-parallax inside the SVG routing schematic shifts the calibration grid (±2px), Bezier conduits (±5px), and interactive node chips (±9px) smoothly opposite pointer travel (adjustable via Off / Subtle / Deep presets; automatically zeroed when prefers-reduced-motion is active).
- Motion: Animated SVG stroke-dashoffset light pulses glide along active routing conduits every 2.4s, switching emphasis cleanly to the clicked node's path within 220ms.
- Motion: Optional Web Audio API optical tick synthesizer (subtle 14ms bandpass impulse on node inspection, material change, and Copy TSX confirmation) initialized strictly after first user gesture with a visible top-bar mute toggle.
- Motion: Full prefers-reduced-motion: reduce compliance freezes ambient orbit, SVG packet motion, and parallax offsets while keeping the crisp spotlight border responsive on pointer focus and material switches instant.
- Imagery: 100% bespoke vector craft: inline SVG EdgeRoutingDiagram schematic with precision Bezier paths, glowing node waypoints, and hairline coordinate ticks; custom 24px geometric prism SVG emblem for [BRAND]; subtle CSS calibration dot/crosshair canvas texture at <= 4% opacity (zero external images, zero competing background orbs or hard-edged ribbons).

## Pages & Sections
### [BRAND] — Spotlight Border Bento Feature Card Studio (`index.html`)
1. **Minimal Studio Top Bar** — Left side shows a 24px inline SVG optical prism emblem next to [BRAND] and a compact mono chip reading 'Bento Primitive'. Right side houses the ONLY theme/material control on the page — a single crisp 4-material MaterialBar ('Obsidian', 'Brushed Slate', 'Frosted Porcelain', 'Anodized Bronze') rendered as named tactile pills on desktop and compact color-finish swatches on 390px mobile — followed by a Web Audio sound toggle icon (Volume2/VolumeX) and a primary 1-click 'Copy TSX' button that copies the live-configured standalone component immediately and displays a 1.8s 'Copied' confirmation.
   Layout: Sticky header bar, 56px height desktop / 52px mobile, max-w-5xl centered container with 16px–24px padding, hairline 1px bottom border, single crisp row on both desktop and mobile with zero duplicated dark/light buttons.
   Motion: Active material indicator transitions smoothly over 220ms; Copy TSX button features a 100ms scale(0.96) press detent.
2. **Centered Spotlight Bento Card Stage** — The primary above-the-fold studio stage showcasing one generously scaled interactive SpotlightCard (max-w-[520px] desktop, full-bleed with 16px gutters on mobile). A restrained single-line mono eyebrow ('Cursor-Tracking Spotlight Border · Interactive Micro-Diagram') sits lightly above the card. The card itself consists of: (1) Dual-layer radial spotlight border wrapper (1.5px precision perimeter glow + subtle interior specular wash calibrated for both dark and light finishes); (2) Framed SVG EdgeRoutingDiagram chamber (aspect-[16/9], ~215px tall on desktop, ~180px tall on mobile) rendering a central Ingress Core connected via curved conduits to four clickable regional PoP nodes with exact reconciled metrics: 'POP-CORE' (default, matches [CARD_METRIC] '0.84 ms p99', p50 0.31 ms, 42.6k req/s), 'POP-WEST' (0.62 ms p99, p50 0.24 ms, 38.4k req/s), 'POP-NORTH' (0.91 ms p99, p50 0.35 ms, 29.8k req/s), and 'POP-EAST' (0.78 ms p99, p50 0.29 ms, 34.2k req/s) — clicking or tapping any node focuses its route, illuminates its conduit, and updates the live card metric readout smoothly; (3) Card Content Body with active node badge ('POP-CORE · Active Route'), tabular live latency readout, [FEATURE_TITLE] heading ('Zero-Hop Edge Routing'), concise [FEATURE_SUMMARY] copy, and a clean bottom status row showing an interactive 'Cycle Route' trigger (href='#' prevented default, steps through the 4 PoPs) alongside a live tabular mono coordinate pill ('X 240 · Y 112' during pointer hover, or 'Ambient Orbit' when idle/touch).
   Layout: Flex-centered stage filling min-h-[calc(100svh-140px)] on desktop and compact vertical padding (pt-4 pb-5) on 390px mobile so the entire hero bento card, interactive schematic, metric readout, and header Copy TSX button sit cleanly above the fold on 390x844 with zero clipping or horizontal scroll.
   Motion: 60fps rAF-smoothed radial spotlight tracking, gentle ambient orbit fallback when pointer is outside or on touch devices, three-layer subtle SVG parallax on pointer move, animated SVG packet pulses along active conduit, and crisp active-node ring transition.
3. **Compact Optical Tuning Dock** — A refined single-row control strip positioned 20px beneath the hero card allowing real-time inspection of the spotlight primitive: (1) Spotlight Radius compact slider (180px to 420px, default 280px, live px value); (2) Border Intensity compact slider (40% to 100%, default 85%, live % value); (3) Parallax Depth 3-way pill ('Off', 'Subtle', 'Deep', default 'Subtle'); and (4) 'Inspect TSX' button opening the CodeDrawer with the exact component source reflecting active material, radius, intensity, and parallax settings. Desktop displays quiet .kbd-hint shortcuts ('1–4 Material · Space Orbit · C Copy TSX') automatically hidden on touch devices.
   Layout: Centered control dock (max-w-[680px]) arranged in a single crisp horizontal bar on desktop and a clean, breathable 2x2 grid with >=44px touch targets on 390px mobile.
   Motion: Range thumbs show a subtle accent focus ring; toggling parallax or orbit fires a soft optical click via Web Audio when unmuted.
4. **Reconciled Telemetry Ledger & Props API** — A clean below-the-fold engineering reference strip with two balanced panels: (1) Cluster Telemetry Breakdown — lists all four schematic nodes with exact reconciled totals ('Combined Throughput: 145.0k req/s' = 42.6 + 38.4 + 29.8 + 34.2, 'Mean Cluster p99: 0.79 ms' = (0.84 + 0.62 + 0.91 + 0.78) / 4, 'Packet Loss: 0.00%'), where clicking any table row also focuses that node inside the hero SVG diagram; and (2) Component Props & Surface Tokens — concise specification of exported props (material, spotlightRadius, borderIntensity, parallaxDepth, ambientOrbit, activeNodeId, onNodeSelect) and a button to launch the TSX drawer. Concludes with a minimal single-row white-label footer showing only [BRAND], 'MIT Component Spec', and three placeholder anchor links (href='#' for 'Surface Tokens', 'Props API', 'Reduced Motion').
   Layout: Max-w-5xl centered container with 1px top hairline border, responsive 2-column grid on md+ stacking smoothly on mobile, followed by a quiet single-row footer with zero calendar dates or third-party attribution.
   Motion: Clicking a telemetry ledger row smoothly scrolls/syncs focus highlight with the corresponding node in the hero card.
5. **Interactive Copy TSX Code Drawer** — An accessible slide-over code panel (role='dialog', Escape and backdrop dismiss) toggled by 'Inspect TSX', offering two tabs: 'SpotlightFeatureCard.tsx' (clean, self-contained React + TypeScript + Tailwind CSS v4 component with the rAF spotlight hook, 4 material presets, and inline SVG micro-diagram — zero external CDN links and zero third-party brand mentions) and 'spotlight.css' (the exact custom properties, radial border mask rules, and prefers-reduced-motion styles). Includes a 1-click 'Copy Code' action with animated confirmation and character/line telemetry.
   Layout: Right-aligned slide-over sheet (max-w-2xl desktop, full-bleed mobile sheet on 390px) with sticky header, JetBrains Mono scrollable code viewer, and zero page overflow.
   Motion: Drawer glides smoothly in 260ms with cubic-bezier(0.16, 1, 0.3, 1) and dimmed backdrop overlay.

## Assets
- icon: Install lucide-react (ISC license) for crisp 16px–20px UI icons (Copy, Check, Code2, Volume2, VolumeX, Sparkles, Sliders, Compass, Activity, X, RotateCw) plus a custom 24px inline SVG prism emblem for [BRAND].
- font: Self-host Sora (weights 500, 600, 700), Inter (weights 400, 500, 600), and IBM Plex Mono (weights 400, 500, 600) via @fontsource npm packages (OFL-1.1), imported in src/main.tsx with zero CDN font requests.
- image: Zero external photographs or bitmaps required; draw the interactive EdgeRoutingDiagram topology, radial spotlight border gradients, and subtle studio calibration backdrop purely in local inline SVG and CSS.

## Don'ts
- Do NOT render 'VibeFather', 'Template by VibeFather', or any third-party template attribution anywhere in the visible UI, header, footer, or exported TSX code (omit the optional [CREDIT] footer link so the studio remains 100% white-label for [BRAND]).
- Do NOT include any calendar dates, copyright years, version release dates, or real-world company/brand names anywhere in the visible UI, telemetry data, or copyable code strings.
- Do NOT reference any external CDN URLs (no fonts.googleapis.com, unpkg, jsdelivr, external icons, or remote images) anywhere in index.html, CSS, TypeScript, OR inside copyable TSX code drawer strings.
- Do NOT add a second dark/light toggle alongside the 4-material MaterialBar: keep ONLY one single unified material/finish switcher.
- Do NOT place loud hard-edged blue-purple gradient ribbons, distracting aurora blobs, or giant competing glowing orbs behind the hero card; keep the studio backdrop refined and <= 4–6% ambient opacity.
- Do NOT show keyboard shortcut keycaps (<kbd>) on touch devices: hide all .kbd-hint badges cleanly via @media (hover: none), (pointer: coarse).
- Do NOT allow telemetry math inconsistencies: the four PoP node throughputs (42.6 + 38.4 + 29.8 + 34.2) must reconcile exactly to 145.0k req/s and the four p99 latencies (0.84, 0.62, 0.91, 0.78) to 0.79 ms mean across card and ledger.
- Do NOT push the hero bento card or 1-click Copy TSX trigger below the fold on 390x844 mobile with oversized headers or stacked clutter.
- Do NOT use bare directory links or external hrefs for placeholder links; use href='#' only, zero backend/API requests, zero source maps in dist/, and set base: './' in vite.config.ts.
- Do NOT copy source code or shaders from restricted UI kits (such as Aceternity UI or Tailwind Plus); author the rAF spotlight tracker, parallax micro-diagram, and Web Audio synthesizer from scratch.

---
— Prompt by VibeFather · https://vibefather.ai/t/spotlight-border-bento-feature-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
