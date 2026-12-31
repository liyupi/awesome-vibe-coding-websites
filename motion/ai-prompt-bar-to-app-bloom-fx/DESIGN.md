---
name: "AI Prompt Bar-to-App Bloom FX"
rounded: "full"
colors:
  deep_void_obsidian: "#060811"
  smoked_glass_panel: "#0F1422"
  fresnel_hairline_rim: "#26334D"
  aurora_sky_cyan: "#38BDF8"
  electric_aurora_indigo: "#818CF8"
  signal_mint_emerald: "#34D399"
  luminous_glass_white: "#F8FAFC"
  telemetry_slate_silver: "#94A3B8"
  frosted_studio_pearl: "#EEF2F7"
typography:
  prompt_bar_text_dashboard_headings_hero_kpi_numerals: { family: "Plus Jakarta Sans Variable", weights: [600, 700] }
  card_body_labels_status_pills_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  kpi_sub_metrics_telemetry_readouts_timecode_code_export_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). The motion composition is optically centered vertically AND horizontally inside the safe stage area above the bottom-right control pill with balanced equal top and bottom breathing margin (>= 40px top clearance, >= 72px bottom clearance above the pill). Generous spacing between the docked prompt bar and the 3D bloomed dashboard cards ensures zero badge cropping or card-text collision at both 1440x900 desktop and 390x844 mobile."
radius: "9999px luminous glass prompt bar pill and Generate CTA button, 18px primary 3D dashboard glass card, 14px angled flanking telemetry & gauge cards, 8px inner KPI micro-tiles, 9999px bottom-right dark frosted control pill, 16px upward Studio popover drawer."
---

# AI Prompt Bar-to-App Bloom FX — Design System

## Overview
A pure studio-stage 60fps deterministic AI product trailer motion studio for [BRAND] ('[PROMPT_TEXT]', workspace '[APP_TITLE]', primary KPI '[METRIC_LABEL]: [METRIC_VALUE]', aurora primary tint [AURORA_HEX]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A luminous frosted glass prompt bar is already centered, sharp, and actively typing at t=0.4s before firing a crisp concentric optical pulse that blooms smoothly into layered floating 3D-perspective dark-SaaS dashboard cards with live curves, gauges, and specular glass rims. Includes live editable prompt brief/title/metrics, 4 aurora palette presets, 16:9 / 1:1 / 9:16 switcher, Obsidian Dark / Transparent Alpha / Frosted Pearl backdrop toggle, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a single bottom-right data-vf-stage-chrome pill.

- Audience: AI product founders, developer-tool teams, SaaS marketers, and motion designers creating flagship launch videos, changelog teasers, and hero product reels.
- Tone: Precision dark SaaS optical glass: obsidian void depth, silky aurora cyan-violet dispersion, crisp 1px hairline Fresnel edges, and effortless weighted spring choreography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Void Obsidian** `#060811` — Default precision-dark SaaS studio canvas backdrop highlighting luminous aurora glass depth
- **Smoked Glass Panel** `#0F1422` — Translucent layered surface fill for the prompt bar, floating 3D dashboard cards, and frosted pill
- **Fresnel Hairline Rim** `#26334D` — Crisp 1px structural glass edges, chart gridlines, and precision SaaS dot-matrix backdrop
- **Aurora Sky Cyan** `#38BDF8` — Default [AURORA_HEX] driving the optical pulse wave, spline chart glow, typing cursor, and top Fresnel catchlight
- **Electric Aurora Indigo** `#818CF8` — Secondary aurora nebula stop, prompt bar active border sweep, and radial gauge gradient
- **Signal Mint Emerald** `#34D399` — Live `+38.4%` delta badge, healthy pipeline telemetry bars, and active system status indicators
- **Luminous Glass White** `#F8FAFC` — High-contrast prompt text, hero KPI numerals, card titles, specular top rims, and control icons
- **Telemetry Slate Silver** `#94A3B8` — Micro-labels, axis ticks (`W1`..`W6`), timecode readout, and Studio drawer secondary copy
- **Frosted Studio Pearl** `#EEF2F7` — Optional luminous light-glass stage backdrop preset alongside Obsidian Dark and Transparent Alpha

## Typography
- **Prompt Bar Text, Dashboard Headings & Hero KPI Numerals** — Plus Jakarta Sans Variable (OFL), weights 600/700. Self-host the font files.
- **Card Body Labels, Status Pills & Studio Drawer Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **KPI Sub-Metrics, Telemetry Readouts, Timecode & Code Export Tabs** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). The motion composition is optically centered vertically AND horizontally inside the safe stage area above the bottom-right control pill with balanced equal top and bottom breathing margin (>= 40px top clearance, >= 72px bottom clearance above the pill). Generous spacing between the docked prompt bar and the 3D bloomed dashboard cards ensures zero badge cropping or card-text collision at both 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D precision-dark SaaS & optical glass graphics: twin-lobe aurora nebula glow (hidden cleanly in Transparent Alpha mode), fine perspective dot grid, frosted glass prompt command bar with Fresnel specular highlight rim and Generate pill, expanding concentric optical pulse waves, and four 2.5D/3D tilted translucent glass dashboard cards featuring a glowing Bezier spline area chart, KPI micro-tiles, telemetry pipeline progress rows, and a luminous radial arc gauge. Zero external images.

## Shapes
- Border radius: 9999px luminous glass prompt bar pill and Generate CTA button, 18px primary 3D dashboard glass card, 14px angled flanking telemetry & gauge cards, 8px inner KPI micro-tiles, 9999px bottom-right dark frosted control pill, 16px upward Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Glass Prompt-to-App Bloom Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). Strict 0px horizontal overflow, balanced top/bottom safe padding, and >= 72px clearance above the corner control pill on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp frosted glass border, non-wrapping compact controls, and zero overlap with the canvas stage.)

## Do's and Don'ts
- Don't: Do NOT render a blank, black, or empty-bar frame at t = 0.0s-0.85s or across the loop seam; at t = 0.40s the centered luminous glass prompt bar must already display rich typed prompt words, active blinking cursor, Generate CTA, and soft aurora backdrop, while initial live playback opens cleanly at t = 2.65s showcasing the full bloomed 3D dashboard.
- Don't: Do NOT allow any chart stroke, glow bar, badge, or text to bleed outside its rounded glass card border; clip every single card and prompt bar strictly to its rounded rect path via `ctx.clip()`.
- Don't: Do NOT push the composition top-heavy against the upper viewport edge; center the scene vertically inside the safe area above the bottom-right control pill with balanced equal top and bottom padding (>= 40px).
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT rely on WebGL contexts that can fail or drop alpha transparency in headless Chromium; render purely on high-DPI HTML5 Canvas 2D.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), dates, or copyright years anywhere in chart axes, cards, or controls; use interval tags like `W1`..`W6`.
- Don't: Do NOT mention any real AI labs, software companies, SaaS brands, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before a user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or allow cropped badges or overlapping pills on 1440x900 desktop or 390x844 mobile.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 7.0-second AI launch trailer loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 2.65s (full luminous 3D bloomed workspace + docked glowing prompt bar) so first paint is unmistakably rich and complete. Across t = 0.0s..1.40s the sculptural glass prompt bar is ALREADY centered, luminous, and framed over a subtle aurora radial glow and faint perspective blueprint grid, actively typing `[PROMPT_TEXT]` smoothly (already 45%+ typed by `t = 0.40s` and 75%+ typed by `t = 0.80s` with crisp blinking cursor — zero blank/empty frame!) before the `Generate` pill depresses at `t = 1.38s`. When prefers-reduced-motion is active, hold statically at t = 2.65s.
- Optical pulse & weighted 3D app bloom (`t = 1.40s..2.45s`): two concentric chromatic light rings (`#38BDF8` -> `#818CF8`) expand cleanly from the Generate pill while the prompt bar glides upward into its docked crown position and the four translucent glass dashboard cards fan out in staggered spring overshoot (`center main card` at `1.52s`, `left tilted telemetry card` at `1.64s`, `right tilted gauge card` at `1.74s`, `floating live insight badge` at `1.88s`), with spline curve drawing and radial gauge arc sweeping smoothly to locked values.
- Serene 3D parallax showcase hold (`t = 2.45s..5.85s`): all bloomed glass panels float gently in subtle opposite-phase vertical breathing (`±4px`) while a diagonal translucent specular reflection band glides cleanly across each card's clipped glass surface and the spline chart's glowing signal marker traces along the curve with live readout.
- Seamless converging loop seam (`t = 5.85s..7.0s`): the floating cards gracefully retract with luminous optical trails back toward center as the prompt bar glides back to optical center (`t = 5.85s..6.65s`), already displaying the opening luminous prompt words and aurora aura across `t = 6.70s..7.0s = 0.0s` so the loop boundary is never dark or empty.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D precision-dark SaaS & optical glass graphics: twin-lobe aurora nebula glow (hidden cleanly in Transparent Alpha mode), fine perspective dot grid, frosted glass prompt command bar with Fresnel specular highlight rim and Generate pill, expanding concentric optical pulse waves, and four 2.5D/3D tilted translucent glass dashboard cards featuring a glowing Bezier spline area chart, KPI micro-tiles, telemetry pipeline progress rows, and a luminous radial arc gauge. Zero external images.

## Tone
Precision dark SaaS optical glass: obsidian void depth, silky aurora cyan-violet dispersion, crisp 1px hairline Fresnel edges, and effortless weighted spring choreography.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-prompt-bar-to-app-bloom-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
