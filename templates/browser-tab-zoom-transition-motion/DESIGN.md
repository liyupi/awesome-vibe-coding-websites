---
name: "Browser Tab Zoom Transition Motion"
rounded: "full"
colors:
  obsidian_slate_void: "#080B12"
  frosted_browser_shell: "#101624"
  bento_card_surface: "#161E31"
  glass_hairline_border: "#27334C"
  electric_indigo: "#6366F1"
  luminous_sky_cyan: "#38BDF8"
  signal_emerald: "#10B981"
  crisp_snow_ink: "#F8FAFC"
  muted_slate_ink: "#94A3B8"
typography:
  browser_tab_labels_dashboard_kpis_card_headings_controls_popover: { family: "Inter", weights: [400, 500, 600, 700] }
  morphing_url_address_bar_commit_hashes_latency_readouts_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh sleek obsidian-slate (#080B12) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the floating frosted-glass browser window sits dead-center at ~74% width x ~70% height at 1.00x base zoom so that during the dramatic 1.18x camera punch-in (~87% width x ~83% height) all four rounded browser corners, tab labels, URL bar, and miniature bento cards remain 100% cleanly framed inside the viewport with zero edge clipping. On 9:16 and 390x844 portrait mobile, the browser window adapts into a crisp vertical app-browser card (~90% width x ~72% height at 1.00x, smoothly capping punch-in zoom to 1.07x on narrow viewports so zero tabs or cards clip horizontally), displaying 3 clean equal-width tabs (>= 12px), a compact URL strip, a clean 2-card KPI row + focal bento module below, and >= 72px bottom safe clearance above the compact capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "18px sleek rounded browser window bezel with crisp 1px specular top edge; 10px gliding active tab pill and URL address capsule; 12px rounded miniature bento dashboard cards; 999px full-pill status badges and bottom-right floating action capsule; 16px dark glass Controls/Export popover."
---

# Browser Tab Zoom Transition Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed sleek obsidian-slate (#080B12) 60fps deterministic SaaS product-demo browser tab zoom transition showcasing a razor-sharp floating frosted-glass browser window with 3 clean tabs ('[TAB_1]', '[TAB_2]', '[TAB_3]', defaults 'Analytics', 'Automations', 'Deployments') and a live synced URL address bar ('[APP_DOMAIN]/analytics' -> '/automations' -> '/deployments'). At t = 0.00s, the floating glass browser window sits dead-center at 1.00x scale in crisp focus with Tab 1 ('Analytics') active and its miniature dark bento dashboard fully rendered with mathematically consistent metrics, area sparkline, and breakdown bars—never blank, faded, or skeleton-loaded. Across a seamless 7.5-second deterministic loop exposed via window.__vfSeek(t), the virtual camera smoothly punches in from 1.00x to 1.18x on each tab switch while keeping all browser edges cleanly framed inside the viewport, the active tab pill glides smoothly with spring physics, the URL bar path morphs accurately in sync, and each tab's distinct miniature bento layout (Analytics KPI spline, Automations 3-node live flow graph, Deployments healthy release roster) cross-swipes cleanly with elastic spring motion. On initial load, only the live 60fps browser stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, product marketers, developer-tool teams, and indie makers producing crisp feature walkthroughs and launch trailers.
- Tone: Ultra-clean modern SaaS product-demo craft — obsidian-slate ambient depth, frosted hairline glass chrome, disciplined electric indigo/sky/emerald workflow accents, and elastic tactile spring polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Slate Void** `#080B12` — Full-bleed 100dvh sleek obsidian-slate studio backdrop with soft ambient aura
- **Frosted Browser Shell** `#101624` — Floating glass browser window frame, top tab strip, and subtle elevated drop shadow
- **Bento Card Surface** `#161E31` — Crisp miniature dashboard KPI tiles, spline chart card, workflow nodes, and release rows
- **Glass Hairline Border** `#27334C` — Precision 1px frosted browser window bezel, address bar outline, and subtle bento card dividers
- **Electric Indigo** `#6366F1` — Tab 1 (Analytics) active indicator accent, smooth revenue spline stroke, and primary Controls highlight
- **Luminous Sky Cyan** `#38BDF8` — Tab 2 (Automations) active workflow pipeline connectors, live signal pulses, and active tab sheen
- **Signal Emerald** `#10B981` — Tab 3 (Deployments) healthy live status badges, uptime pills, and Code Drawer copied check
- **Crisp Snow Ink** `#F8FAFC` — High-contrast active tab label, miniature dashboard KPI figures, and workspace titles
- **Muted Slate Ink** `#94A3B8` — Inactive tab labels, URL domain prefix, axis labels, and secondary metric captions

## Typography
- **Browser Tab Labels, Dashboard KPIs, Card Headings & Controls Popover** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Morphing URL Address Bar, Commit Hashes, Latency Readouts & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh sleek obsidian-slate (#080B12) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the floating frosted-glass browser window sits dead-center at ~74% width x ~70% height at 1.00x base zoom so that during the dramatic 1.18x camera punch-in (~87% width x ~83% height) all four rounded browser corners, tab labels, URL bar, and miniature bento cards remain 100% cleanly framed inside the viewport with zero edge clipping. On 9:16 and 390x844 portrait mobile, the browser window adapts into a crisp vertical app-browser card (~90% width x ~72% height at 1.00x, smoothly capping punch-in zoom to 1.07x on narrow viewports so zero tabs or cards clip horizontally), displaying 3 clean equal-width tabs (>= 12px), a compact URL strip, a clean 2-card KPI row + focal bento module below, and >= 72px bottom safe clearance above the compact capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D floating frosted-glass SaaS browser frame on sleek obsidian-slate (#080B12): subtle ambient radial tint adapting softly to the active tab accent (indigo/sky/emerald), crisp 1px specular top window highlight, 3 minimal circular chrome dots, 3 clean tabs with gliding glass pill, live morphing monospace URL bar, and three richly detailed miniature dark bento dashboard views (Analytics area chart, Automations node graph, Deployments release feed). Zero real browser logos, commercial laptop bezels, or external screenshots.

## Shapes
- Border radius: 18px sleek rounded browser window bezel with crisp 1px specular top edge; 10px gliding active tab pill and URL address capsule; 12px rounded miniature bento dashboard cards; 999px full-pill status badges and bottom-right floating action capsule; 16px dark glass Controls/Export popover. (token: `full`)

## Components
- Full-Bleed Obsidian-Slate Browser Tab Zoom Stage (Fixed 100vw x 100dvh sleek obsidian-slate (#080B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (clean vertical browser card with 3 equal tabs >= 12px, zero horizontal clipping on zoom, and >= 72px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Theme, Tab Labels & Export Popover (Fixed bottom-16 right-4 z-40 dark glass panel (bg-[#101624]/96 backdrop-blur-2xl border border-[#94A3B8]/20 rounded-2xl p-4 shadow-2xl text-[#F8FAFC]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0B101C]/97 backdrop-blur-2xl border-l border-[#94A3B8]/18 text-[#F8FAFC] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed obsidian-slate (#080B12) 100dvh stage must center the floating browser window at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty browser frame, loading skeleton, or faded-out blank stage during t = 0.00s–0.80s: the floating glass browser window, 3 clean tabs ('Analytics', 'Automations', 'Deployments'), synced URL bar, and full Analytics miniature bento dashboard MUST already be sharp and crystal-clear at frame 0.
- Don't: NEVER allow the 1.18x camera punch-in zoom to clip browser tabs, URL text, or outer rounded corners off-screen on 1440x900 desktop or 390x844 mobile (cap zoom smoothly at <= 1.07x on narrow portrait mobile), and ensure URL bar path and active tab indicator stay 100% synchronized with the visible bento view with zero duplicated or contradictory metrics.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real browser brands, real SaaS company names, or identifiable commercial laptop hardware bezels, and never display any calendar dates or years anywhere in dashboard timestamps or release rows.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp vertical browser card layout on 390x844 mobile with >= 12px tab/URL text and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderBrowserZoomFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), using analytical critically-damped and lightly underdamped elastic spring curves so every zoom punch, tab pill glide, and view cross-swipe feels silky and 100% reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.55s): NEVER open blank or zoomed-out empty! At t = 0.00s, the floating glass browser window is ALREADY centered in razor-sharp clarity at 1.00x scale showing all 3 clean tabs ('Analytics' active, 'Automations', 'Deployments'), crisp URL bar ('app.meridian.io/analytics'), and the complete miniature Analytics bento dashboard (3 consistent KPI cards + smooth indigo spline chart + 3 acquisition channel bars).
- Zoom Punch-In & Transition 1 — Analytics to Automations (1.55s–2.65s): Virtual camera smoothly punches in from 1.00x to 1.18x focused on the browser stage (clamped to 1.07x on portrait mobile), while the glowing active tab indicator glides elastically from 'Analytics' to 'Automations', the URL address bar path cleanly cross-morphs ('/analytics' -> '/automations'), and the Automations miniature bento view (3-node live workflow 'Webhook Trigger -> Enrich Lead -> Sync CRM' + consistent '99.94% Success' and '14 Active Flows' cards) cross-swipes smoothly from right with elastic spring overshoot <= 2%.
- Automations Hold & Transition 2 — Automations to Deployments (2.65s–5.20s): Automations holds crisply from 2.65s–4.10s as subtle sky-cyan signal packets glide smoothly along the node connector paths while camera eases gently to 1.12x; at 4.10s–5.20s the camera punches cleanly back to 1.18x as the active tab pill glides to 'Deployments', URL morphs to '/deployments', and the Deployments miniature bento view ('v2.8.4 · Production Live', 'Build 18s', '24 / 24 Regions', and 3 clean green release rows with short commit hashes and zero calendar dates) springs smoothly into frame.
- Deployments Hold & Seamless Return to Analytics (5.20s–7.50s): Deployments holds crisply from 5.20s–6.45s easing gracefully to 1.06x; from 6.45s–7.50s the camera smoothly pulls back to 1.00x as the tab pill glides cleanly back to 'Analytics', URL morphs back to '/analytics', and Tab 1's bento dashboard settles precisely into its t = 0.00s frame for an invisible seamless loop. Under prefers-reduced-motion: reduce, pause deterministically at t = 0.00s (centered 1.00x Analytics browser window) while clicking tabs directly on the stage, scrubbing, inputs, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D floating frosted-glass SaaS browser frame on sleek obsidian-slate (#080B12): subtle ambient radial tint adapting softly to the active tab accent (indigo/sky/emerald), crisp 1px specular top window highlight, 3 minimal circular chrome dots, 3 clean tabs with gliding glass pill, live morphing monospace URL bar, and three richly detailed miniature dark bento dashboard views (Analytics area chart, Automations node graph, Deployments release feed). Zero real browser logos, commercial laptop bezels, or external screenshots.

## Tone
Ultra-clean modern SaaS product-demo craft — obsidian-slate ambient depth, frosted hairline glass chrome, disciplined electric indigo/sky/emerald workflow accents, and elastic tactile spring polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-tab-zoom-transition-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
