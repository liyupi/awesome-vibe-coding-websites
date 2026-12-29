---
name: "Interactive Funnel Metric Cascade"
rounded: "full"
colors:
  deep_obsidian_canvas: "#070B12"
  bento_chamber_slate: "#0D1422"
  blueprint_hairline: "#1A253B"
  stage_1_electric_cyan: "#22D3EE"
  stage_2_luminous_cobalt: "#3B82F6"
  stage_3_electric_indigo: "#8B5CF6"
  stage_4_signal_emerald: "#10B981"
  metric_pure_white: "#F8FAFC"
  telemetry_slate_mist: "#94A3B8"
typography:
  funnel_heading_stage_names_brand_tag: { family: "Space Grotesk", weights: [600, 700] }
  primary_stage_volume_metrics_conversion_rate_badges_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
  controls_popover_labels_presets_capsule_buttons: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian (#070B12) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, a generous bento-framed dark technical chamber sits dead-center occupying ~84% width x ~76% height: compact top header strip ([BRAND] · [FUNNEL_TITLE] + overall '2.3% END-TO-END' pill), four symmetrical glowing tapered funnel trapezoids stacked vertically with crisp 18px connector throats (width tapering cleanly from 94% -> 72% -> 52% -> 36% of funnel column) displaying stage label + huge crisp JetBrains Mono value ('120K', '18.4K', '9.2K', '2.8K'), paired along a clean right-hand technical rail with three luminous conversion-rate badges ('15.3%', '50.0%', '30.4%') wired by hairline orthogonal leader lines to each inter-stage throat with zero collision. On 9:16 and 390x844 mobile portrait, the funnel reflows cleanly into a tall centered technical card (~92% width, >= 72px bottom safe clearance above the compact capsule) placing each conversion-rate pill cleanly centered inside each tapered throat connector between stages so every number stays >= 16px and zero text overlaps. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "22px crisp technical corners on the outer obsidian bento chamber (16px on mobile); 10px subtle bevels on funnel tier plates; 999px full pill on conversion-rate badges ('15.3%', '50.0%', '30.4%'), end-to-end summary pill, and bottom-right floating capsule; 14px on the Controls/Export popover; 8px on inputs and palette swatches."
---

# Interactive Funnel Metric Cascade — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian (#070B12) 60fps deterministic SaaS conversion funnel motion block for fictional growth platform [BRAND] ('Kestrel Metrics'). At t = 0.00s, the complete 4-stage glowing geometric funnel inside a subtle bento-framed technical chamber is ALREADY populated, illuminated, and razor-sharp—showing Traffic 120K, Signups 18.4K, Activated 9.2K, and Paid Pro 2.8K with mathematically exact stage-to-stage conversion badges (15.3%, 50.0%, 30.4%), overall 2.3% yield readout, and luminous micro-particles actively streaming downward through each tapered geometric throat. Across a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), an energy pulse cascades gracefully from Traffic down through Paid Pro, gently intensifying particle velocity and pulsing each conversion-rate pill badge in sequence while keeping all four tiers vivid and legible on every single frame. On initial load, only the centered 60fps funnel stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, growth marketers, revenue leaders, and pitch-deck designers creating crisp animated conversion funnel visuals for presentations and launch videos.
- Tone: Precision technical bento clarity — deep obsidian glass, crisp cyan-to-emerald luminous geometry, disciplined monospace numbers, and executive pitch-deck authority.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Canvas** `#070B12` — Full-bleed 100dvh studio backdrop with subtle blueprint dot matrix
- **Bento Chamber Slate** `#0D1422` — Centered technical dark-glass bento frame holding the 4-stage funnel and right-side conversion badges
- **Blueprint Hairline** `#1A253B` — Precision 1px bento dividers, funnel stage guide rails, and horizontal metric rules
- **Stage 1 Electric Cyan** `#22D3EE` — Top Traffic tier glow, primary incoming particle stream, and active accent ring
- **Stage 2 Luminous Cobalt** `#3B82F6` — Signups tier trapezoid border glow and 15.3% conversion rate badge illumination
- **Stage 3 Electric Indigo** `#8B5CF6` — Activated tier trapezoid fill sheen and 50.0% conversion rate badge highlight
- **Stage 4 Signal Emerald** `#10B981` — Paid Pro bottom conversion tier glow, 30.4% badge highlight, and Code copied confirmation
- **Metric Pure White** `#F8FAFC` — Razor-sharp funnel numeric readouts (120K, 18.4K, 9.2K, 2.8K) and stage titles
- **Telemetry Slate Mist** `#94A3B8` — Secondary stage index codes (01–04), throughput sublabels, and hairline annotations

## Typography
- **Funnel Heading, Stage Names & Brand Tag** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Primary Stage Volume Metrics, Conversion Rate Badges & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.
- **Controls Popover Labels, Presets & Capsule Buttons** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian (#070B12) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, a generous bento-framed dark technical chamber sits dead-center occupying ~84% width x ~76% height: compact top header strip ([BRAND] · [FUNNEL_TITLE] + overall '2.3% END-TO-END' pill), four symmetrical glowing tapered funnel trapezoids stacked vertically with crisp 18px connector throats (width tapering cleanly from 94% -> 72% -> 52% -> 36% of funnel column) displaying stage label + huge crisp JetBrains Mono value ('120K', '18.4K', '9.2K', '2.8K'), paired along a clean right-hand technical rail with three luminous conversion-rate badges ('15.3%', '50.0%', '30.4%') wired by hairline orthogonal leader lines to each inter-stage throat with zero collision. On 9:16 and 390x844 mobile portrait, the funnel reflows cleanly into a tall centered technical card (~92% width, >= 72px bottom safe clearance above the compact capsule) placing each conversion-rate pill cleanly centered inside each tapered throat connector between stages so every number stays >= 16px and zero text overlaps. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D deep-obsidian (#070B12) technical SaaS conversion funnel visualization: faint blueprint coordinate grid, beveled translucent bento chamber with subtle specular top edge, 4-stage luminous tapered funnel trapezoids with internal horizontal glass sheen, 96 streaming micro-particles with gradient tails, orthogonal leader hairlines, and glowing conversion-rate pills. Zero external images or third-party logos.

## Shapes
- Border radius: 22px crisp technical corners on the outer obsidian bento chamber (16px on mobile); 10px subtle bevels on funnel tier plates; 999px full pill on conversion-rate badges ('15.3%', '50.0%', '30.4%'), end-to-end summary pill, and bottom-right floating capsule; 14px on the Controls/Export popover; 8px on inputs and palette swatches. (token: `full`)

## Components
- Full-Bleed Obsidian 60fps Conversion Funnel Stage (Fixed 100vw x 100dvh deep obsidian (#070B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop and 390x844 portrait mobile (vertical funnel stack with centered throat conversion pills, >= 16px metric numerals, and >= 72px bottom safe clearance above the collapsed capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Funnel Metrics, Presets & Export Popover (Fixed bottom-16 right-4 z-40 frosted obsidian panel (bg-[#0D1422]/96 backdrop-blur-2xl border border-[#22D3EE]/20 rounded-2xl p-4 shadow-2xl text-[#F8FAFC]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080D17]/97 backdrop-blur-2xl border-l border-[#22D3EE]/18 text-[#F8FAFC] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian (#070B12) 100dvh stage must center the 4-stage conversion funnel at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty slate, unlit funnel tiers, or zeroed counters during t = 0.00s–1.20s: at t = 0.00s, ALL FOUR stages (Traffic 120K, Signups 18.4K, Activated 9.2K, Paid Pro 2.8K), ALL THREE exact conversion-rate badges (15.3%, 50.0%, 30.4%), and streaming micro-particles MUST already be vividly populated and crystal clear.
- Don't: ALWAYS keep conversion percentages 100% mathematically consistent with the displayed stage numbers (18.4K/120K = 15.3%, 9.2K/18.4K = 50.0%, 2.8K/9.2K = 30.4%, 2.8K/120K = 2.3%) and recalculate automatically whenever presets or inputs change.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never mention real analytics or SaaS brands (no Mixpanel, Amplitude, Stripe, Linear, PostHog) and never display any calendar dates or fiscal years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean vertical mobile framing at 390x844 with zero badge-text collisions and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.2-second cycle (432 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderFunnelFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every particle position, glowing wave highlight, and conversion badge pulse is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.90s): NEVER open on empty tiers, dimmed bars, or zeroed counters! At t = 0.00s, ALL FOUR glowing geometric funnel stages (Traffic 120K, Signups 18.4K, Activated 9.2K, Paid Pro 2.8K), ALL THREE conversion-rate badges (15.3%, 50.0%, 30.4%), and >= 90 luminous micro-particles are ALREADY fully illuminated, crisp, and streaming downward through every throat.
- Downward Micro-Particle Cascade Physics: 96 deterministic micro-particles follow curved bezier funnel flowlines whose horizontal spread smoothly narrows proportionally to each stage's tapered geometry; each particle carries a short translucent light tail colored by smooth interpolation across Cyan (#22D3EE) -> Cobalt (#3B82F6) -> Indigo (#8B5CF6) -> Emerald (#10B981) and wraps identically with integer periods across t = 7.20s -> 0.00s.
- Sequential Conversion-Rate Pulse Wave: A luminous energy sweep glides cleanly downward across the 4 tiers over the 7.2s loop (Stage 1 peak at t = 0.9s, Throat 1 / 15.3% badge pulse at t = 2.1s, Throat 2 / 50.0% badge pulse at t = 3.9s, Throat 3 / 30.4% badge pulse at t = 5.5s, Paid Pro Emerald bloom at t = 6.3s), briefly expanding a crisp concentric ring halo and +6% luminance boost on each badge while maintaining strong baseline illumination on all tiers at every instant.
- Reduced-motion & interactive affordance: Clicking anywhere on the funnel stage cycles cleanly between the 3 curated SaaS growth presets ('PLG SaaS', 'Enterprise Demo', 'Developer API') with automatic conversion-rate math recalculation, and Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 2.10s (vibrant balanced showcase frame with all particles and conversion badges crisp) while live edits, scrubbing, and exports remain fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D deep-obsidian (#070B12) technical SaaS conversion funnel visualization: faint blueprint coordinate grid, beveled translucent bento chamber with subtle specular top edge, 4-stage luminous tapered funnel trapezoids with internal horizontal glass sheen, 96 streaming micro-particles with gradient tails, orthogonal leader hairlines, and glowing conversion-rate pills. Zero external images or third-party logos.

## Tone
Precision technical bento clarity — deep obsidian glass, crisp cyan-to-emerald luminous geometry, disciplined monospace numbers, and executive pitch-deck authority.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-funnel-metric-cascade · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
