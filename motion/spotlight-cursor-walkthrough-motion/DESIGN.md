---
name: "Spotlight Cursor Walkthrough Motion"
rounded: "full"
colors:
  obsidian_aurora_void: "#080B12"
  indigo_aurora_bloom: "#3B2F8F"
  teal_aurora_mist: "#0D9488"
  frosted_app_shell: "#111622"
  glass_panel_surface: "#182032"
  crisp_hairline_border: "#2A364F"
  spotlight_cursor_cyan: "#38BDF8"
  active_tab_indigo: "#6366F1"
  live_deployed_emerald: "#10B981"
  pure_window_ink: "#F8FAFC"
typography:
  miniature_app_window_titles_tabs_toggle_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  live_status_badges_latency_metrics_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
  popover_controls_presets_secondary_row_captions: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh obsidian-aurora (#080B12) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the frosted miniature SaaS app window sits dead-center occupying ~72% width x ~72% height at resting 1.00x scale (expanding richly to 1.45x during camera zoom with crisp margins and zero ugly edge clipping); on 390x844 mobile and 9:16 portrait mode, the miniature app window switches seamlessly to a vertical mobile-proportioned glass panel occupying ~90% width x ~76% height with generous 14px–16px UI typography, stacked workflow rows, and calibrated 1.28x camera zoom so the highlighted toggle row and emerald 'Deployed · 18ms' pill stay 100% framed and legible with zero empty dead bands. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "20px precision frosted window shell corners; 12px on inner workflow rule cards and segmented tab container; 8px on active segmented tab pill and live latency badge; 999px on the interactive pill toggle switch, status pulse dots, and bottom-right floating action capsule; 16px on the dark obsidian Controls/Export popover."
---

# Spotlight Cursor Walkthrough Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed obsidian-aurora (#080B12) 60fps deterministic SaaS feature-launch camera-zoom walkthrough motion block. Right from t = 0.00s, a finely crafted miniature frosted-glass SaaS app window ([BRAND] 'LumenFlow') is centered, illuminated, and razor-sharp at 1.00x camera scale with workspace titlebar, segmented filter tabs ('Overview' | [TAB_ACTIVE] 'Automations' | 'Metrics'), and structured automation cards while a glowing vector spotlight cursor already hovers poised near the tab bar casting soft radial glass illumination. Across an 8.0-second deterministic seamless loop exposed via window.__vfSeek(t), the cursor glides along natural Bezier paths, clicks the segmented filter tab, triggers a smooth spring camera zoom (1.00x -> 1.45x) onto the interactive automation toggle ([TOGGLE_TITLE] 'Zero-Downtime Edge Sync'), clicks it with a crisp concentric click ripple, watches live status badges flip emerald green ([STATUS_LIVE] 'Deployed · 18ms'), and pulls smoothly back out to 1.00x, accompanied by gesture-gated crisp click/pop Web Audio SFX (mute toggle). On initial load, only the live looping 60fps aurora-glass stage occupying >= 80% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, product marketers, design engineers, and launch-film creators producing sleek cursor-driven feature reveal clips without manual screen recording.
- Tone: Crisp, modern SaaS glass, luminous aurora depth, tactile spring precision, and executive clarity — frosted obsidian surfaces lit by electric cyan cursor focus and live emerald status confirmation.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Aurora Void** `#080B12` — Full-bleed 100dvh studio canvas behind the slow-drifting volumetric aurora fields
- **Indigo Aurora Bloom** `#3B2F8F` — Soft ambient radial aurora field drifting behind the upper-left quadrant of the glass window
- **Teal Aurora Mist** `#0D9488` — Complementary ambient aurora bloom glowing gently behind the lower-right corner of the app shell
- **Frosted App Shell** `#111622` — Centered miniature SaaS app window container with subtle top specular reflection and elevation shadow
- **Glass Panel Surface** `#182032` — Segmented tab track, recessed workflow rule cards, and interactive automation switch row
- **Crisp Hairline Border** `#2A364F` — Precision 1px translucent glass borders framing the app shell, tab rail, and feature rows
- **Spotlight Cursor Cyan** `#38BDF8` — Luminous vector cursor halo, radial UI hover illumination cone, and concentric click ripple rings
- **Active Tab Indigo** `#6366F1` — Highlighted segmented tab pill, focused row accent, and subtle toggle pre-activation glow
- **Live Deployed Emerald** `#10B981` — Activated spring toggle track, 'Deployed · 18ms' confirmation badge, and live latency pulse dot
- **Pure Window Ink** `#F8FAFC` — High-contrast Plus Jakarta Sans UI titles and JetBrains Mono live telemetry inside the app window

## Typography
- **Miniature App Window Titles, Tabs & Toggle Labels** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Live Status Badges, Latency Metrics & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.
- **Popover Controls, Presets & Secondary Row Captions** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh obsidian-aurora (#080B12) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the frosted miniature SaaS app window sits dead-center occupying ~72% width x ~72% height at resting 1.00x scale (expanding richly to 1.45x during camera zoom with crisp margins and zero ugly edge clipping); on 390x844 mobile and 9:16 portrait mode, the miniature app window switches seamlessly to a vertical mobile-proportioned glass panel occupying ~90% width x ~76% height with generous 14px–16px UI typography, stacked workflow rows, and calibrated 1.28x camera zoom so the highlighted toggle row and emerald 'Deployed · 18ms' pill stay 100% framed and legible with zero empty dead bands. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted-glass SaaS interface on an obsidian-aurora backdrop (#080B12): soft drifting multi-lobe Indigo/Teal aurora bokeh blooms, precision 1px glass window bezel with subtle top edge catch-light, traffic-light window dots, segmented filter control, structured automation rule cards with micro latency bars, custom sharp vector spotlight cursor with radial light cone, concentric ripple rings, spring-animated emerald toggle switch, and glowing 'Deployed · 18ms' live pill badge. Zero external screenshots, images, or trademarked UI brands.

## Shapes
- Border radius: 20px precision frosted window shell corners; 12px on inner workflow rule cards and segmented tab container; 8px on active segmented tab pill and live latency badge; 999px on the interactive pill toggle switch, status pulse dots, and bottom-right floating action capsule; 16px on the dark obsidian Controls/Export popover. (token: `full`)

## Components
- Full-Bleed Aurora-Glass 60fps Cursor Walkthrough Stage (Fixed 100vw x 100dvh obsidian-aurora (#080B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas frosted app window at >= 80% focal dominance across 1440x900 desktop and 390x844 portrait mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Walkthrough Copy, Zoom & Export Popover (Fixed bottom-16 right-4 z-40 dark frosted obsidian panel (bg-[#111622]/95 backdrop-blur-2xl border border-[#2A364F] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0E17]/96 backdrop-blur-2xl border-l border-[#2A364F] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed obsidian-aurora (#080B12) 100dvh stage must center the miniature frosted-glass product walkthrough at >= 80% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on a blank, dark, or empty stage at t = 0.00s–0.80s: the miniature frosted-glass SaaS app window ([BRAND] 'LumenFlow'), segmented tabs, workflow cards, and glowing vector spotlight cursor MUST ALREADY be centered, luminous, and sharp from frame 0.
- Don't: NEVER display ANY calendar dates or years (no 2024/2025/2026) anywhere inside the miniature app window, status badges, or copy.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real SaaS, OS, or competitor brand names (no Linear, Raycast, Vercel, Stripe, Notion, Figma, Slack, Apple).
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee crisp legible UI typography (>= 12px effective even at resting scale on 390x844 mobile), calibrated zoom framing without clipping the emerald toggle row, zero console errors, and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 8.0-second product-tour cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderWalkthroughFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so camera zoom/pan matrices, cubic-Bezier cursor coordinates, click ripple radii, toggle spring physics, and status badge color transitions are 100% reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): The obsidian-aurora backdrop and miniature frosted-glass SaaS window ([BRAND] 'LumenFlow / Production') open IMMEDIATELY centered, crisp, and luminous at 1.00x scale—displaying the segmented tab bar ('Overview' | 'Automations' | 'Metrics'), 3 finely detailed glass workflow rows, and the glowing vector spotlight cursor already hovering gracefully over the upper window casting a soft radial cyan light pool so frame 0 looks like a polished launch keynote frame.
- Tab Glide & Concentric Click (0.00s–1.60s): The luminous vector pointer traces a natural cubic-Bezier arc directly onto the [TAB_ACTIVE] ('Automations') segmented tab, triggers a tactile pointer press scale (1.00 -> 0.86 -> 1.00) paired with an expanding concentric Spotlight Cursor Cyan (#38BDF8) click ripple at t = 1.05s, slides the frosted indigo segmented pill crisply beneath 'Automations', and smoothly cross-fades the workflow list to spotlight [TOGGLE_TITLE] ('Zero-Downtime Edge Sync').
- Spring Camera Zoom & Toggle Activation (1.60s–4.80s): Between 1.60s and 2.95s, the virtual camera rig applies a smooth overdamped spring zoom (1.00x -> 1.45x on desktop, 1.00x -> 1.28x on portrait mobile) and eased focal pan centering directly on the [TOGGLE_TITLE] row while subtly dimming peripheral window rows by 28% for cinema spotlight clarity; the cursor arcs naturally onto the pill toggle switch and clicks decisively at t = 3.25s with a second concentric cyan-emerald click ripple. The switch thumb springs cleanly right into Live Deployed Emerald (#10B981), the row border catches an emerald rim glint, and the live status badge flips crisply from 'Standby · --' to [STATUS_LIVE] ('Deployed · 18ms') alongside a miniature green latency sparkbar.
- Camera Pullback, Hold & Seamless Loop (4.80s–8.00s): From 4.80s–6.20s, the camera glides smoothly back out from 1.45x to 1.00x while the glowing emerald 'Deployed · 18ms' badge and active toggle stay prominently visible across the full frosted window; from 6.20s–8.00s, the cursor glides gracefully back to its opening hover origin and resets tab/toggle cleanly at the boundary so frame 8.00s aligns seamlessly with t = 0.00s. Under prefers-reduced-motion: reduce, pause deterministically at the crisp zoomed-in emerald-deployed hero frame (t = 4.35s) while keeping live inputs, scrubbing, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted-glass SaaS interface on an obsidian-aurora backdrop (#080B12): soft drifting multi-lobe Indigo/Teal aurora bokeh blooms, precision 1px glass window bezel with subtle top edge catch-light, traffic-light window dots, segmented filter control, structured automation rule cards with micro latency bars, custom sharp vector spotlight cursor with radial light cone, concentric ripple rings, spring-animated emerald toggle switch, and glowing 'Deployed · 18ms' live pill badge. Zero external screenshots, images, or trademarked UI brands.

## Tone
Crisp, modern SaaS glass, luminous aurora depth, tactile spring precision, and executive clarity — frosted obsidian surfaces lit by electric cyan cursor focus and live emerald status confirmation.

---
— Prompt by VibeFather · https://vibefather.ai/t/spotlight-cursor-walkthrough-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
