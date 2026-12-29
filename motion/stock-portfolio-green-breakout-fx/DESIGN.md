---
name: "Stock Portfolio Green Breakout FX"
rounded: "full"
colors:
  void_obsidian_stage: "#05070B"
  telemetry_glass_surface: "#0B1018"
  carbon_grid_backdrop: "#111722"
  electric_volt_emerald: "#10F5A0"
  deep_emerald_glow: "#059669"
  resistance_amber_pulse: "#F59E0B"
  pure_specular_white: "#F8FAFC"
  precision_slate_muted: "#7C8BA1"
  hairline_steel_border: "#1E293B"
typography:
  ticker_badge_card_header_breakout_callout_labels: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  subtitle_copy_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  rolling_roi_odometer_price_readout_axis_ticks_timecode_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Full-viewport locked zero-scroll studio stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The canvas scales responsively to fit the chosen aspect ratio (`16:9`, `1:1`, `9:16`) while guaranteeing >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the focal telemetry chart card occupies ~84% width x ~78% height on desktop 16:9 and adapts seamlessly to compact proportions on 390px mobile with generous internal card padding (`>= 6%` of card width) so header odometers, resistance tags, and floating milestone tooltips never clip or collide."
radius: "20px precision fintech telemetry card with 1px luminous edge highlight, 10px frosted floating milestone tooltip callouts, 9999px breakout status badges and bottom-right dark frosted control pill, 16px Studio popover drawer."
---

# Stock Portfolio Green Breakout FX — Design System

## Overview
A pure studio-stage 60fps deterministic fintech & SaaS growth chart breakout motion studio for [BRAND] ('[TICKER]', '[CHART_LABEL]', target ROI '[GAIN_TARGET]', target readout '[PRICE_TARGET]', volt accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A glowing emerald equity curve is already crisp, illuminated, and surging visibly by t=0.45s inside a sleek precision-dark telemetry card, piercing a dashed horizontal resistance line with a concentric breakout shockwave, floating milestone tooltips, glowing comet trail head, and rolling tabular ROI odometer. Includes live editing, Obsidian Dark / Transparent Alpha / Carbon Slate stage toggle, 16:9 / 1:1 / 9:16 aspect switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside one bottom-right data-vf-stage-chrome pill.

- Audience: Fintech founders, SaaS marketers, motion designers, and financial video creators needing transparent 60fps breakout chart overlays, milestone rally graphics, and investor reel assets.
- Tone: High-voltage precision dark fintech: obsidian glass surfaces, razor-thin telemetry gridlines, luminous emerald-volt energy, crisp tabular numerals, and institutional kinetic confidence.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian Stage** `#05070B` — Default pitch-dark studio canvas showcasing high-voltage emerald bloom and razor-sharp telemetry precision
- **Telemetry Glass Surface** `#0B1018` — Centered chamfered-precision fintech chart card backdrop with crisp hairline border and subtle depth sheen
- **Carbon Grid Backdrop** `#111722` — Optional dark architectural carbon-slate stage mode and collapsible Studio drawer surface
- **Electric Volt Emerald** `#10F5A0` — Default [ACCENT_COLOR] powering the glowing breakout equity line, comet trail head, shockwave ring, and live gain pill
- **Deep Emerald Glow** `#059669` — Rich translucent area fill gradient beneath the surging equity curve
- **Resistance Amber Pulse** `#F59E0B` — Dashed horizontal resistance line accent before breakout crossover and subtle threshold tag highlight
- **Pure Specular White** `#F8FAFC` — Primary ticker wordmark, rolling price odometer figures, comet hot core, and crisp card headings
- **Precision Slate Muted** `#7C8BA1` — Subtle chart axis ticks, coordinate grid markers, micro-captions, and secondary Studio labels
- **Hairline Steel Border** `#1E293B` — 1px precision telemetry frame dividers, horizontal grid hairlines, and frosted tooltip strokes

## Typography
- **Ticker Badge, Card Header & Breakout Callout Labels** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Subtitle Copy & Studio Drawer Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Rolling ROI Odometer, Price Readout, Axis Ticks, Timecode & Code Snippets** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The canvas scales responsively to fit the chosen aspect ratio (`16:9`, `1:1`, `9:16`) while guaranteeing >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the focal telemetry chart card occupies ~84% width x ~78% height on desktop 16:9 and adapts seamlessly to compact proportions on 390px mobile with generous internal card padding (`>= 6%` of card width) so header odometers, resistance tags, and floating milestone tooltips never clip or collide.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D precision fintech telemetry artwork: chamfered-border obsidian chart card, fine coordinate gridlines with tabular Y-axis scale ticks, glowing multi-pass emerald spline equity curve with vertical gradient area fill, dashed horizontal resistance threshold with illuminated breakout badge, expanding concentric crossover shockwave rings, spring-animated frosted milestone tooltips with crisp leader stems, comet trail head with deterministic spark particles, and live rolling tabular ROI odometer. Zero external images.

## Shapes
- Border radius: 20px precision fintech telemetry card with 1px luminous edge highlight, 10px frosted floating milestone tooltip callouts, 9999px breakout status badges and bottom-right dark frosted control pill, 16px Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Breakout Chart Motion Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Zero horizontal scrollbars, zero clipped tooltips, and zero overlapping pills on 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px slate border, compact non-wrapping controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, dark, or flat empty chart between t = 0.0s and t = 0.85s or at the loop boundary; by t = 0.45s the glowing emerald equity curve, ticker header, resistance line, and rolling ROI odometer must already be crisp, centered, and visibly surging.
- Don't: Do NOT rely on WebGL or external charting libraries; build the deterministic 60fps chart engine purely on high-DPI HTML5 Canvas 2D so alpha-transparent WebM and 2x PNG exports work 100% reliably in headless and desktop browsers.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow floating milestone tooltips, resistance pills, or ROI odometer figures to overlap each other or clip outside the chart card on either 1440x900 desktop or 390x844 mobile.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), trading dates, or copyright years anywhere on the chart axis, tooltips, or controls; use interval steps like T1-T6 or relative milestone labels.
- Don't: Do NOT mention any real brokerages, stock tickers (no AAPL/NVDA/TSLA/SPY/BTC), financial institutions, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live mount begins smoothly at t = 0.65s so visitors and automated captures immediately see the glowing emerald equity curve visibly surging upward toward the dashed resistance line with active comet bloom and live rolling ROI digits (ZERO blank, dark, or unpopulated intro frames!). When prefers-reduced-motion is active, hold cleanly at t = 2.85s (full breakout hero composition).
- Phase 1 (t = 0.00s to 0.95s — High-Velocity Approach): At t = 0.00s, the telemetry frame, gridlines, resistance threshold, header ticker/odometer, and the initial 42% of the glowing emerald curve are already crisply rendered; across 0.00s-0.95s the curve climbs smoothly from 42% to 66% x-progress with an energized glowing trail head and rising live ROI readout.
- Phase 2 (t = 0.95s to 1.55s — Resistance Breakout Impact): At t = 1.05s the equity curve pierces decisively above the dashed horizontal resistance threshold; an expanding dual concentric shockwave ring (`radius 8px -> 54px`, alpha easing cleanly to 0) bursts from the crossover vertex, the resistance line shifts from amber to glowing volt-emerald with a crisp 'BREAKOUT' badge pill, and an optional user-gesture-gated Web Audio upward chime triggers.
- Phase 3 (t = 1.55s to 4.65s — Parabolic Surge & Milestone Tooltips): The curve accelerates smoothly to 100% progress across the upper breakout channel while two compact frosted glass milestone callout tooltips ('MOMENTUM +64%' at ~74% x and 'PEAK [GAIN_TARGET]' near ~92% x) spring-scale open cleanly (`cubic-bezier(0.22, 1, 0.36, 1)`) with pixel-clamped bounds so they never overlap each other, the header, or the card edges; 14 deterministic radial spark particles drift off the glowing comet head and the tabular ROI odometer smoothly locks onto [GAIN_TARGET] and [PRICE_TARGET].
- Phase 4 (t = 4.65s to 6.00s — Peak Radiance & Seamless Reset Sweep): Holds the triumphant breakout curve with a soft traveling specular sheen wave along the stroke and pulsing terminal beacon until t = 5.35s, then glides a smooth translucent phosphor scanline sweep across t = 5.35s-6.00s blending directly back into the 42% surging entry state at t = 6.00s === 0.00s with zero dark or blank gap.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D precision fintech telemetry artwork: chamfered-border obsidian chart card, fine coordinate gridlines with tabular Y-axis scale ticks, glowing multi-pass emerald spline equity curve with vertical gradient area fill, dashed horizontal resistance threshold with illuminated breakout badge, expanding concentric crossover shockwave rings, spring-animated frosted milestone tooltips with crisp leader stems, comet trail head with deterministic spark particles, and live rolling tabular ROI odometer. Zero external images.

## Tone
High-voltage precision dark fintech: obsidian glass surfaces, razor-thin telemetry gridlines, luminous emerald-volt energy, crisp tabular numerals, and institutional kinetic confidence.

---
— Prompt by VibeFather · https://vibefather.ai/t/stock-portfolio-green-breakout-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
