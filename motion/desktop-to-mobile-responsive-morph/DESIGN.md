---
name: "Desktop to Mobile Responsive Morph"
rounded: "full"
colors:
  obsidian_slate_stage: "#090C13"
  viewport_glass_shell: "#101624"
  bento_tile_surface: "#151D30"
  glass_hairline_border: "#26334D"
  electric_cobalt_primary: "#3B82F6"
  luminous_violet_accent: "#8B5CF6"
  mint_emerald_signal: "#10B981"
  warm_coral_highlight: "#F97316"
  studio_crisp_white: "#F8FAFC"
  slate_muted_ink: "#94A3B8"
typography:
  saas_bento_hero_kpis_workspace_app_brand: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  bento_card_labels_navigation_items_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  live_tabular_pixel_width_ticker_1440px_768px_390px_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh obsidian-slate (#090C13) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the centered floating viewport spans up to ~82% stage width in Desktop 1440px mode, smoothly contracting to ~50% width in Tablet 768px mode and ~28% width (tall sleek portrait) in Mobile 390px mode while the live pixel-width caliper line tracks its exact edges above the frame; on 9:16 and 390x844 mobile, the canvas dynamically zooms and frames the morphing viewport + width ticker badge + breakpoint pills comfortably across ~90% width with >= 12px effective typography and >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "Continuously interpolated outer viewport corner radius: 16px (Desktop 1440px) -> 22px (Tablet 768px) -> 28px (Mobile 390px); 14px on internal bento tiles; 999px full-pill corners on the live pixel-width ticker badge, breakpoint switcher pills, '[DELTA_BADGE]', and bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs."
---

# Desktop to Mobile Responsive Morph — Design System

## Overview
A pure-stage, zero-chrome full-bleed obsidian-slate (#090C13) 60fps deterministic SaaS responsive showcase motion block centering a sleek abstract frosted-glass floating viewport (strictly zero commercial hardware silhouettes, notches, or Dynamic Island cutouts) that starts ALREADY vibrant, crisp, and populated in 1440px Desktop 3-column bento layout right at t = 0.00s. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the outer glass frame, corner radii, adaptive navigation chrome (sidebar rail -> compact top header -> mobile bottom tab bar), and all internal bento cards smoothly spring-interpolate across three breakpoints: Desktop (1440px) -> Tablet (768px) -> Mobile (390px) -> back to Desktop (1440px). Above the morphing frame sits a razor-sharp live tabular pixel-width ticker badge ('DESKTOP · 1440px' -> 'TABLET · 768px' -> 'MOBILE · 390px') tethered to subtle architectural width caliper hairlines and three clean breakpoint indicator pills. Paired with gesture-gated tactile click Web Audio SFX on breakpoint lock-in, 3 SaaS bento presets, 4 dark glass palettes, live brand/KPI customization, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code tabs. On initial load, only the live 60fps responsive morph stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear.

- Audience: SaaS founders, design-system engineers, product designers, and agency creative directors showcasing fluid cross-breakpoint responsiveness in hero loops, launch films, and social reels.
- Tone: Minimal, frosted-glass architectural precision, tactile bento fluidity — deep obsidian slate contrasted with crisp cobalt-violet specular edges, glowing emerald live metrics, and effortless layout geometry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Slate Stage** `#090C13` — Full-bleed 100dvh studio backdrop surrounding the morphing responsive viewport
- **Viewport Glass Shell** `#101624` — Floating abstract frosted-glass outer device frame with subtle top specular sheen
- **Bento Tile Surface** `#151D30` — Internal elevated SaaS bento cards (sparkline hero, KPI tiles, segmented bar, live feed)
- **Glass Hairline Border** `#26334D` — Crisp 1px frosted borders framing the outer viewport bezel, bento tiles, and dimension calipers
- **Electric Cobalt Primary** `#3B82F6` — Primary sparkline curve, active Desktop/Tablet/Mobile indicator highlight, and caliper ticks
- **Luminous Violet Accent** `#8B5CF6` — Secondary chart area gradient, radial allocation ring, and active hover highlight
- **Mint Emerald Signal** `#10B981` — Live '[DELTA_BADGE]' pill ('+18.4% live'), active health dots, and Code Drawer copied confirmation
- **Warm Coral Highlight** `#F97316` — Secondary bento bar highlight and conversion latency callout indicator
- **Studio Crisp White** `#F8FAFC` — Tabular pixel-width ticker ('1440px'), primary KPI figures, and app workspace title
- **Slate Muted Ink** `#94A3B8` — Secondary card labels, navigation rail captions, grid column readouts, and axis ticks

## Typography
- **SaaS Bento Hero KPIs & Workspace App Brand** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Bento Card Labels, Navigation Items & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live Tabular Pixel-Width Ticker (1440px / 768px / 390px) & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh obsidian-slate (#090C13) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the centered floating viewport spans up to ~82% stage width in Desktop 1440px mode, smoothly contracting to ~50% width in Tablet 768px mode and ~28% width (tall sleek portrait) in Mobile 390px mode while the live pixel-width caliper line tracks its exact edges above the frame; on 9:16 and 390x844 mobile, the canvas dynamically zooms and frames the morphing viewport + width ticker badge + breakpoint pills comfortably across ~90% width with >= 12px effective typography and >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted obsidian-glass responsive SaaS viewport on #090C13: architectural micro-grid and caliper dimension hairlines, original minimalist abstract glass device shell (zero real phone/laptop hardware silhouettes), 5 smoothly morphing glass bento UI tiles (glowing cobalt-violet sparkline area chart, dual tabular KPI metric cards, mini segmented bar chart, live status stream), adaptive navigation rail/bottom-tab chrome, and crisp floating tabular pixel-width ticker badge. Zero external screenshots, mockups, or hardware trademarks.

## Shapes
- Border radius: Continuously interpolated outer viewport corner radius: 16px (Desktop 1440px) -> 22px (Tablet 768px) -> 28px (Mobile 390px); 14px on internal bento tiles; 999px full-pill corners on the live pixel-width ticker badge, breakpoint switcher pills, '[DELTA_BADGE]', and bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Obsidian-Slate 60fps Responsive Bento Morph Stage (Fixed 100vw x 100dvh obsidian-slate (#090C13) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 mobile (cleanly scaled framing with >= 12px ticker/KPI typography and >= 72px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Layout Presets, Scrubber & Export Popover (Fixed bottom-16 right-4 z-40 frosted slate glass panel (bg-[#101624]/96 backdrop-blur-2xl border border-[#26334D] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0B0F19]/96 backdrop-blur-2xl border-l border-[#26334D] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed obsidian-slate (#090C13) 100dvh stage must center the morphing responsive viewport at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty wireframe or blank frame during t = 0.00s–0.80s: at t = 0.00s, the floating glass viewport MUST already be brightly populated in vibrant 1440px Desktop 3-column bento layout with crisp sparkline, KPI tiles, and live 'DESKTOP · 1440px' ticker.
- Don't: NEVER draw commercial trademarked hardware silhouettes (no iPhone notch, no Dynamic Island pill, no MacBook lid cutout, no real OS logos); keep the morphing viewport bezel a pure original abstract frosted-glass architectural frame.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real SaaS, analytics, or hardware brand names (no Apple, iPhone, iPad, MacBook, Figma, Framer, Linear, Stripe, Vercel, Datadog), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp non-overlapping bento tile text across every breakpoint and on 390x844 mobile with >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second 3-breakpoint cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderResponsiveMorphFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every outer frame dimension, corner radius, bento tile rect (x, y, w, h), opacity crossfade, and pixel-width ticker digit is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.10s): NEVER open on an empty wireframe or blank dark stage! At t = 0.00s, the abstract frosted-glass floating viewport is ALREADY brightly lit, crisp, and fully populated in vibrant 1440px Desktop 3-column bento layout—showing the left navigation rail, hero revenue sparkline tile ('[HERO_METRIC]' '$84,920' + '[DELTA_BADGE]' '+18.4% live' + glowing animated Bezier area curve), dual KPI stat tiles ('2.4ms p99', '94.2% score'), regional bar distribution card, and compact live activity card—crowned by the glowing tabular caliper ticker 'DESKTOP · 1440px · 12-COL'.
- Desktop 1440px -> Tablet 768px Spring Morph (1.10s–2.45s, hold 2.45s–3.55s): Driven by an underdamped-subtle spring easing curve (crisp ~2% settle overshoot with zero jitter), the outer glass frame smoothly contracts horizontally and deepens slightly in corner radius; the left sidebar rail folds cleanly into a compact top icon header bar; the 5 bento tiles glide seamlessly along interpolated FLIP rect trajectories into a crisp 2-column Tablet grid; and the caliper ticker counts continuously down to 'TABLET · 768px · 8-COL' with active pill handoff.
- Tablet 768px -> Mobile 390px Spring Morph (3.55s–4.95s, hold 4.95s–6.25s): The glass bezel narrows smoothly into sleek tall portrait proportions (28px corners, minimalist bottom 4-icon tab bar fading up cleanly, zero commercial phone notch or Dynamic Island); bento tiles flow effortlessly into a crisp single-column vertical mobile stack with dynamically clipped and scaled copy so zero labels ever collide; the tabular width ticker locks onto 'MOBILE · 390px · 4-COL' with luminous violet-cobalt accent glow.
- Mobile 390px -> Desktop 1440px Elastic Expansion & Reduced Motion (6.25s–8.00s): From 6.25s–7.65s the viewport springs smoothly back to full 1440px Desktop width as the sidebar rail re-expands and bento tiles glide gracefully back into their 3-column grid, settling seamlessly from 7.65s–8.00s into exact t = 0.00s. Under prefers-reduced-motion: reduce, pause deterministically at the signature Desktop-to-Tablet dynamic showcase frame (t = 1.85s, or clean Desktop 1440px hero at t = 0.35s) while breakpoint pills, presets, live copy inputs, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted obsidian-glass responsive SaaS viewport on #090C13: architectural micro-grid and caliper dimension hairlines, original minimalist abstract glass device shell (zero real phone/laptop hardware silhouettes), 5 smoothly morphing glass bento UI tiles (glowing cobalt-violet sparkline area chart, dual tabular KPI metric cards, mini segmented bar chart, live status stream), adaptive navigation rail/bottom-tab chrome, and crisp floating tabular pixel-width ticker badge. Zero external screenshots, mockups, or hardware trademarks.

## Tone
Minimal, frosted-glass architectural precision, tactile bento fluidity — deep obsidian slate contrasted with crisp cobalt-violet specular edges, glowing emerald live metrics, and effortless layout geometry.

---
— Prompt by VibeFather · https://vibefather.ai/t/desktop-to-mobile-responsive-morph · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
