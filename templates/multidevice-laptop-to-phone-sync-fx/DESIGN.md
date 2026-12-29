---
name: "Multidevice Laptop-to-Phone Sync FX"
rounded: "full"
colors:
  deep_obsidian_stage: "#06080F"
  frosted_midnight_stage: "#0D1322"
  smoked_glass_chassis: "#111827"
  luminous_ice_cyan: "#38BDF8"
  sync_check_emerald: "#2DD4BF"
  glass_specular_edge: "#E2E8F0"
  pure_crisp_white: "#F8FAFC"
  slate_telemetry_muted: "#8B9BB4"
  subtle_rim_hairline: "#1E293B"
typography:
  handoff_headline_brand_wordmark_completion_pill: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  ui_card_rows_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  payload_metadata_latency_status_sync_counter_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Adapts cleanly across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. In wide landscape / square viewports, the desktop workspace frame (~46% width) and handheld mobile frame (~22% width) sit cleanly side-by-side with a generous ~14% central air gap spanned by the elevated glowing bezier bridge. On narrow portrait / 390px mobile viewports, both devices reflow cleanly into an upper-to-lower staggered vertical composition connected by a smooth S-curve bezier arc so every label and check pulse stays crisp, generous, and zero-clipped."
radius: "16px stylized desktop workspace glass frame, 22px stylized handheld mobile glass frame, 10px inner payload cards, 9999px glowing data packet capsules, sync check rings, and bottom-right dark frosted control pill, 16px Studio drawer."
---

# Multidevice Laptop-to-Phone Sync FX — Design System

## Overview
A pure studio-stage 60fps deterministic cross-device handoff & cloud sync motion studio for [BRAND] ('[SYNC_TITLE]', payload '[PAYLOAD_LABEL]', confirmation '[SYNC_STATUS]', luminous accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Stylized, trademark-free frosted glass silhouettes of a desktop workspace and handheld mobile frame are already crisply composed side-by-side by t=0.45s, streaming five luminous comet-tailed data packets along an elevated glowing cubic bezier arc into the handheld frame with live progress bars and an instant radial sync check pulse. Includes live editing, Obsidian Dark / Transparent Alpha / Frosted Midnight stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: SaaS product founders, mobile/desktop cross-platform teams, product marketers, and motion designers creating cloud handoff visuals, feature reveal reels, and alpha-transparent UI overlays.
- Tone: Precision dark glass SaaS: obsidian translucent planes, razor-thin specular aluminum bevels, luminous electric cyan data currents, emerald confirmation clarity, and weightless architectural symmetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#06080F` — Default dark studio canvas allowing translucent frosted glass silhouettes and glowing cyan arcs to radiate cleanly
- **Frosted Midnight Stage** `#0D1322` — Optional deep slate-indigo architectural backdrop preset and Studio popover surface
- **Smoked Glass Chassis** `#111827` — Translucent body fill for the stylized desktop workspace and handheld mobile frames
- **Luminous Ice Cyan** `#38BDF8` — Default [ACCENT_COLOR] powering the glowing cubic bezier light bridge, streaming packet comets, and active transmit nodes
- **Sync Check Emerald** `#2DD4BF` — Crisp teal-emerald radial shockwave ring and checkmark confirmation glow on instant mobile sync completion
- **Glass Specular Edge** `#E2E8F0` — Crisp 1px frosted aluminum bevel highlights, diagonal screen reflection sweeps, and comet bright cores
- **Pure Crisp White** `#F8FAFC` — High-contrast workspace header title, sync progress numerals, and checkmark glyph
- **Slate Telemetry Muted** `#8B9BB4` — Subtle payload subtitles, abstract UI skeleton rows, timecode scrubber, and Studio drawer helper text
- **Subtle Rim Hairline** `#1E293B` — Fine 1px device inner dividers, subtle coordinate grid dots, and inactive progress tracks

## Typography
- **Handoff Headline, Brand Wordmark & Completion Pill** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **UI Card Rows & Studio Drawer Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Payload Metadata, Latency Status, Sync Counter, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Adapts cleanly across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. In wide landscape / square viewports, the desktop workspace frame (~46% width) and handheld mobile frame (~22% width) sit cleanly side-by-side with a generous ~14% central air gap spanned by the elevated glowing bezier bridge. On narrow portrait / 390px mobile viewports, both devices reflow cleanly into an upper-to-lower staggered vertical composition connected by a smooth S-curve bezier arc so every label and check pulse stays crisp, generous, and zero-clipped.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D precision dark glass SaaS motion graphics: abstract trademark-free frosted desktop workspace and handheld mobile silhouettes, subtle hairline bevel glints, diagonal glass sheen reflections, elevated double-strand glowing cubic bezier light bridge with midpoint relay ring, five comet-tailed data packets with deterministic trailing sparks, animated mobile receiver cards, and radial emerald-cyan sync check pulse. Zero external images.

## Shapes
- Border radius: 16px stylized desktop workspace glass frame, 22px stylized handheld mobile glass frame, 10px inner payload cards, 9999px glowing data packet capsules, sync check rings, and bottom-right dark frosted control pill, 16px Studio drawer. (token: `full`)

## Components
- Full-Viewport Cross-Device Sync Motion Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Zero horizontal scrollbars, zero clipped device edges, and zero overlapping pills on 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px glass edge border, compact non-wrapping controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, dark, or uncomposed frame between t = 0.0s and t = 0.85s or at the loop seam; both stylized devices must already be crisply composed and luminous by t = 0.45s with active data packets streaming along the glowing bezier arc.
- Don't: Do NOT copy recognizable commercial hardware silhouettes (no trademarked laptop notches, no Dynamic Island or branded triple-lens camera bumps, no real OS red/yellow/green traffic-light buttons, and no hardware brand marks); keep both device frames abstract, geometric frosted-glass silhouettes.
- Don't: Do NOT rely on WebGL; build the deterministic 60fps engine purely on high-DPI HTML5 Canvas 2D so alpha-transparent WebM and 2x PNG exports work 100% reliably.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow device frames, status badges, or bezier bridge arcs to crop or collide with the bottom-right control pill on 1440x900 desktop or 390x844 mobile.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), sync dates, or copyright years anywhere on the devices or controls; use neutral latency labels like `SYNCED · 12MS`.
- Don't: Do NOT mention any real device manufacturers, cloud sync providers, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load begins smoothly at t = 0.70s so both frosted glass devices are already crisply composed side-by-side with the glowing cubic bezier bridge illuminated and luminous data packets visibly streaking mid-arc into the handheld receiver (ZERO blank or empty intro frames!). When prefers-reduced-motion is active, hold cleanly at t = 3.85s (synchronized hero composition with active sync check pulse).
- Phase 1 (t = 0.00s to 0.45s — Ready Composition & Arc Ignition): Both the stylized frosted desktop workspace and handheld mobile frame are already fully present and cleanly framed from t = 0.00s (subtle buoyant micro-settle `4px -> 0px` completing by t = 0.40s) while the glowing double-strand bezier light arc traces rapidly across the air gap from the desktop transmit port into the handheld receive node.
- Phase 2 (t = 0.45s to 3.40s — Luminous Packet Stream & Live Handoff): Five glowing data packet capsules (each with a tapered luminous comet tail and micro trailing sparkles) launch at staggered intervals (`t = 0.35s, 0.90s, 1.45s, 2.00s, 2.55s`), arcing gracefully along the cubic bezier bridge through a subtle frosted midpoint relay ring into the handheld mobile frame; each docking impact triggers a crisp concentric port ping, springs a new frosted synced card row cleanly into the mobile screen, and advances the tabular sync progress bar (`0% -> 100%`) smoothly.
- Phase 3 (t = 3.40s to 4.45s — Instant Sync Check Pulse): At t = 3.45s when the fifth packet docks, a crisp luminous teal-emerald radial check wave expands from the handheld frame's animated SVG-style vector checkmark badge (`[SYNC_STATUS]`), sweeping a synchronized specular glass reflection highlight across both device bevels and firing a gentle two-tone Web Audio harmonic chime when unmuted.
- Phase 4 (t = 4.45s to 6.00s — Harmonic Hold & Seamless Reset Glide): Holds the crisp synchronized confirmation glow until t = 5.25s with gentle ambient levitation (`3px * sin(...)`), then glides a soft translucent glass refresh shimmer across the mobile receiver rows across t = 5.25s-6.00s back into the ready handoff state at t = 6.00s === 0.00s with zero dark or empty gap.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D precision dark glass SaaS motion graphics: abstract trademark-free frosted desktop workspace and handheld mobile silhouettes, subtle hairline bevel glints, diagonal glass sheen reflections, elevated double-strand glowing cubic bezier light bridge with midpoint relay ring, five comet-tailed data packets with deterministic trailing sparks, animated mobile receiver cards, and radial emerald-cyan sync check pulse. Zero external images.

## Tone
Precision dark glass SaaS: obsidian translucent planes, razor-thin specular aluminum bevels, luminous electric cyan data currents, emerald confirmation clarity, and weightless architectural symmetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/multidevice-laptop-to-phone-sync-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
