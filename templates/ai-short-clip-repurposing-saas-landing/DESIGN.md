---
name: "AI Short Clip Repurposing SaaS Landing"
rounded: "full"
colors:
  obsidian_void_canvas: "#07080C"
  precision_slate_surface: "#0E1118"
  graphite_control_well: "#151924"
  hairline_glass_border: "#242B3D"
  pure_signal_white: "#F4F6FB"
  cool_steel_slate: "#94A0B8"
  electric_violet_pulse: "#7C5CFF"
  luminous_cyan_signal: "#22D3EE"
  virality_mint: "#34D399"
  signal_amber: "#F59E0B"
typography:
  hero_display_precision_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_body_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  timecodes_virality_scores_roi_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp high-density SaaS grid inside a max-w-[1280px] container with px-5 sm:px-8 gutters and py-16 lg:py-24 vertical section bands. Workbench sub-panes use compact p-4 to p-6 interiors with clean 12px-20px gaps."
radius: "Precision glass hardware aesthetic: 20px (rounded-2xl) for the hero studio window and pricing cards, 12px (rounded-xl) for clip queue items and bento cards, 8px (rounded-lg) for control buttons and segmented aspect switches, and full pill (rounded-full) for score badges."
---

# AI Short Clip Repurposing SaaS Landing — Design System

## Overview
Build a high-conversion precision-dark SaaS commercial landing page for [BRAND], an AI long-form video-to-short-clip and dynamic auto-captioning studio tailored for [PRODUCT_FOCUS]. The hero centers on a fully interactive browser clipping workbench where visitors pick from 3 sample episodes (or simulate dropping a local recording), watch AI highlight peaks light up an HTML5 Canvas waveform, switch between 3 generated short clips with live animated word-pop captions and active-speaker reframing, toggle aspect ratios (9:16, 1:1, 16:9) and caption styles, and inspect a 4-dimension virality score breakdown. Follow with a 4-card interactive feature bento, a live time-saved & cost-reduction ROI calculator, a 6-card creator production testimonial wall, a 3-tier Monthly/Annual pricing table ([PRO_PRICE_MONTHLY]/mo monthly vs [PRO_PRICE_ANNUAL]/mo annual for Creator Pro), technical FAQs, and an interactive trial workspace setup modal.

- Audience: Podcast producers, independent video educators, media agencies, B2B content teams, and SaaS founders evaluating an automated short-form clipping and captioning pipeline.
- Tone: Razor-sharp, technical, high-velocity, and credible — like a precision developer and video-engineering tool built for daily production teams, never bloated marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void Canvas** `#07080C` — Primary razor-sharp dark background canvas
- **Precision Slate Surface** `#0E1118` — Elevated clipping studio frame, bento modules, ROI calculator console, and pricing cards
- **Graphite Control Well** `#151924` — Waveform track bed, clip queue rows, inactive pills, and slider tracks
- **Hairline Glass Border** `#242B3D` — Crisp 1px structural borders and luminous card outlines
- **Pure Signal White** `#F4F6FB` — Primary headlines, active clip captions, and key numerical readouts
- **Cool Steel Slate** `#94A0B8` — Secondary body copy, sublabels, and descriptive metadata with high AA contrast
- **Electric Violet Pulse** `#7C5CFF` — Primary luminous accent in hero radial light mesh, active clip brackets, and primary CTAs
- **Luminous Cyan Signal** `#22D3EE` — Secondary high-contrast luminous accent in active speaker reticle, word-pop caption highlights, and ROI curve
- **Virality Mint** `#34D399` — Clip virality score badges, hook meters, and annual savings callouts
- **Signal Amber** `#F59E0B` — Waveform energy peak spikes, cut markers, and caption emphasis highlights

## Typography
- **Hero Display & Precision Section Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Controls & Body Copy** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Timecodes, Virality Scores & ROI Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp high-density SaaS grid inside a max-w-[1280px] container with px-5 sm:px-8 gutters and py-16 lg:py-24 vertical section bands. Workbench sub-panes use compact p-4 to p-6 interiors with clean 12px-20px gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn visuals rendered locally with zero external files: high-DPI HTML5 Canvas animated dual-speaker studio scenes (abstract architectural studio lighting, moving speaker silhouettes with dynamic luminous cyan auto-tracking face reticles, animated audio waveform scrubber with glowing AI highlight spans, real-time word-pop caption renderer) plus crisp custom SVG icons, gauges, and safe-zone wireframes.

## Shapes
- Border radius: Precision glass hardware aesthetic: 20px (rounded-2xl) for the hero studio window and pricing cards, 12px (rounded-xl) for clip queue items and bento cards, 8px (rounded-lg) for control buttons and segmented aspect switches, and full pill (rounded-full) for score badges. (token: `full`)

## Components
- Sticky Precision Navigation & SFX Control (Sticky top-0 z-40 h-16 bg-[#07080C]/88 backdrop-blur-xl border-b border-[#242B3D]/80. Centered flex bar max-w-[1280px] mx-auto px-5 sm:px-8 items-center justify-between.)
- Hero Header & Live Interactive Browser Clipping Studio (Centered hero headline block (max-w-3xl mx-auto text-center) immediately above the full-width max-w-[1240px] studio console window. Inside the studio, desktop uses a 12-column split (lg:col-span-3 clip queue, lg:col-span-5 aspect-ratio canvas preview, lg:col-span-4 virality breakdown & transcript). On 390px mobile, stacks vertically with compact horizontal clip pills and zero horizontal overflow.)
- Four-Pillar Precision Capabilities Bento (2-column bento grid (grid-cols-1 md:grid-cols-2 gap-6) with generous card padding and clear visual hierarchy.)
- Interactive Time-Saved & Editing ROI Calculator (12-column split panel (lg:col-span-6 slider controls, lg:col-span-6 live KPI readout & comparison chart) inside a rounded-2xl dark slate container.)
- Creator & Studio Production Wall (3-column balanced card grid (grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5).)
- Monthly / Annual Pro Pricing Table (3-column pricing grid (grid-cols-1 lg:grid-cols-3 gap-6 items-stretch) with aligned feature checklists and prominent Creator Pro elevation.)

## Do's and Don'ts
- Don't: No backend, server routes, real file uploads, external video processing APIs, or payment gateways; sample drop scan, PNG snapshot export, and workspace trial creation run 100% client-side.
- Don't: No external network requests of any kind — no CDN scripts, no Google Fonts links, no external stock imagery, no external video embeds, and no external audio files.
- Don't: No real AI clipping competitors, social media platform names, or real creator/podcast names anywhere in titles, copy, sample episodes, testimonials, or code comments.
- Don't: No visible calendar dates, months, release years, or copyright years anywhere on the frontend UI.
- Don't: No source maps in production build (build.sourcemap: false) and always configure base: './' in vite.config.ts.
- Don't: Never hide sections with clip-path or zero opacity waiting for IntersectionObserver triggers; all page content must render visible by default.
- Don't: Never auto-play Web Audio on initial load; start AudioContext strictly after an explicit user gesture and keep the SFX toggle visible in the top navigation bar.
- Don't: Ensure zero horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, with clean contrast and >= 44px touch targets on mobile controls.
- Don't: Respect prefers-reduced-motion across all Canvas loops, scan sweeps, and kinetic caption pops.
- Don't: Do not mention VibeFather anywhere in site content outside the optional [CREDIT] footer slot.

## Motion
- Hero browser clipping workbench renders live 60fps HTML5 Canvas playback with smooth speaker-tracking reticle interpolation, audio-reactive EQ pulse, and synchronized word-by-word kinetic caption pop transitions.
- Simulated AI episode drop triggers a crisp 1100ms luminous cyan-violet scan beam sweeping left-to-right across the waveform canvas before snapping onto the highest-scoring highlight peak.
- Switching between 9:16, 1:1, and 16:9 aspect ratios smoothly animates the preview viewport container dimensions in 260ms cubic-bezier(0.22, 1, 0.36, 1) while maintaining centered speaker framing.
- Virality score gauge rings and ROI comparison bars animate smoothly on state updates; all sections remain visible by default with zero scroll-hiding clip-paths and clean prefers-reduced-motion degradation.

## Imagery
100% bespoke code-drawn visuals rendered locally with zero external files: high-DPI HTML5 Canvas animated dual-speaker studio scenes (abstract architectural studio lighting, moving speaker silhouettes with dynamic luminous cyan auto-tracking face reticles, animated audio waveform scrubber with glowing AI highlight spans, real-time word-pop caption renderer) plus crisp custom SVG icons, gauges, and safe-zone wireframes.

## Tone
Razor-sharp, technical, high-velocity, and credible — like a precision developer and video-engineering tool built for daily production teams, never bloated marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-short-clip-repurposing-saas-landing · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
