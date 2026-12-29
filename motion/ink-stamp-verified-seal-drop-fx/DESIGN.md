---
name: "Ink Stamp Verified Seal Drop FX"
rounded: "none"
colors:
  warm_archival_cotton: "#F4EFE4"
  dossier_specimen_card: "#FBF8F1"
  vermilion_press_ink: "#C8281E"
  cobalt_archive_ink: "#1D4ED8"
  brutalist_graphite_ink: "#1A1917"
  archival_charcoal_stage: "#121210"
  aged_rule_taupe: "#C7BDA8"
  muted_proof_slate: "#6B6559"
typography:
  bold_impact_stamp_wordmark_geometric_seal_header: { family: "Space Grotesk Variable", weights: [600, 700] }
  studio_drawer_controls_helper_labels: { family: "Inter Variable", weights: [400, 500, 600] }
  stamp_subtitle_authority_band_serial_reference_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The canvas adapts proportionally across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the geometric ink seal is optically centered and dynamically scaled (`sealWidth = min(width * 0.72, height * 0.96)`, rotated `-7.5deg`) so even during peak impact scale and camera shake its entire notched double-ruled border and radial ink splatter stay cleanly inside safe margins with zero clipped corners."
radius: "Sharp brutalist 4px outer stamp frame with crisp 2px inner double rule and optional notched corner cutouts, 9999px dark archival floating control pill, 16px frosted graphite Studio drawer."
---

# Ink Stamp Verified Seal Drop FX — Design System

## Overview
A pure studio-stage 60fps deterministic tactile ink-seal impact motion overlay for [BRAND] ('[STAMP_LABEL]', '[SUBTITLE]', '[SERIAL_CODE]', ink hue [INK_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A bold double-ruled geometric ink seal slams decisively onto a tactile warm-paper or dark-charcoal canvas with damped camera shake, crisp procedural halftone letterpress ink grain, and radial micro-splatter droplets clearly landed by t=0.75s with punchy synthesized Web Audio thud sound. Includes live stamp label/subtitle/hue editing, Warm Paper / Transparent Alpha / Dark Archival stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: Editorial video editors, product reviewers, brand designers, indie founders, and creative engineers who need punchy, authentic rubber-ink verification stamps as transparent 60fps video overlays or crisp PNG assets.
- Tone: Tactile Swiss-brutalist archival editorial: heavy cotton rag warmth, saturated vermilion press ink, razor-sharp double-rule geometry, honest letterpress grain, and decisive mechanical punch.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Cotton** `#F4EFE4` — Default warm-paper editorial studio canvas layered with subtle procedural cotton fiber grain
- **Dossier Specimen Card** `#FBF8F1` — Subtle inner archival specimen sheet framing the stamped seal with blind-ruled registration guides
- **Vermilion Press Ink** `#C8281E` — Default [INK_COLOR] powering the bold geometric seal frame, headline lettering, halftone stippling, and impact spatter
- **Cobalt Archive Ink** `#1D4ED8` — Alternative institutional blue press ink preset inside the Studio customization swatches
- **Brutalist Graphite Ink** `#1A1917` — Crisp registration crosshairs, dossier specimen metadata rules, and high-contrast floating control pill surface
- **Archival Charcoal Stage** `#121210` — Optional dark editorial backdrop preset contrasting bright vermilion or bone-white ink impressions
- **Aged Rule Taupe** `#C7BDA8` — Hairline editorial layout grid lines, corner registration marks, and dotted landing target guides
- **Muted Proof Slate** `#6B6559` — Subtle archival sheet corner indices, inspection ticks, and Studio helper copy

## Typography
- **Bold Impact Stamp Wordmark & Geometric Seal Header** — Space Grotesk Variable (OFL), weights 600/700. Self-host the font files.
- **Studio Drawer Controls & Helper Labels** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Stamp Subtitle, Authority Band, Serial Reference, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The canvas adapts proportionally across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the geometric ink seal is optically centered and dynamically scaled (`sealWidth = min(width * 0.72, height * 0.96)`, rotated `-7.5deg`) so even during peak impact scale and camera shake its entire notched double-ruled border and radial ink splatter stay cleanly inside safe margins with zero clipped corners.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D tactile letterpress & archival artwork: warm cotton paper fiber grain, brutalist corner registration crosshairs, double-ruled geometric verification seal with notched corner accents, procedural halftone dot & letterpress stipple distress mask, 26 deterministic radial ink micro-spatter droplets, and dynamic impact drop shadow. Zero external images.

## Shapes
- Border radius: Sharp brutalist 4px outer stamp frame with crisp 2px inner double rule and optional notched corner cutouts, 9999px dark archival floating control pill, 16px frosted graphite Studio drawer. (token: `none`)

## Components
- Full-Viewport Tactile Ink Stamp Impact Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Zero horizontal scrollbars, zero cropped seal corners, and zero overlapping pills on 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp border, compact non-wrapping controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, empty, or invisible frame between t = 0.40s and t = 0.85s or at the loop reset; the geometric ink seal must descend visibly by t = 0.40s, strike at t = 0.48s with damped shake, and sit cleanly landed and 100% legible by t = 0.75s.
- Don't: Do NOT rely on external grunge PNG textures or WebGL; synthesize the cotton paper grain, halftone letterpress distress mask, and ink spatter droplets purely in deterministic HTML5 Canvas 2D so Transparent Alpha WebM and 2x PNG exports work reliably offline.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow rotated stamp corners, edited long labels, or spatter rings to clip outside the canvas or collide with the bottom-right control pill on 1440x900 desktop or 390x844 mobile.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), postmark dates, or copyright years anywhere on the stamp seal or archival dossier; use neutral serial codes like `REF-8402` or `SPEC-319`.
- Don't: Do NOT mention any real government agencies, postal carriers, certification bodies, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 5.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 0.75s so the bold geometric vermilion ink seal is immediately seen cleanly landed at full crispness with rich halftone grain and radial ink spatter (ZERO blank or empty initial frames!). When prefers-reduced-motion is active, hold statically at t = 0.85s.
- Phase 1 (t = 0.00s to 0.46s — Overhead Slam Descent): The archival cotton specimen frame and crisp brutalist registration crosshair target are already brightly composed from t = 0.00s while the bold geometric stamp plunges straight down toward the paper (`scale` easing sharply with cubic acceleration from 1.95 -> 1.03, `opacity` 0.65 -> 1.0, soft dynamic drop shadow shrinking tightly toward the surface) so by t = 0.40s the seal is already massive, vivid, centered, and unmistakably descending.
- Phase 2 (t = 0.46s to 0.75s — Tactile Impact & Damped Camera Shake): At t = 0.48s the stamp hits the paper dead-on (`scale` snaps 1.03 -> 0.95 -> 1.00 damped overshoot), driving a crisp exponential damped two-axis camera shake (`amplitude = 8.5px * exp(-11 * dt) * sin(58 * dt)` settling cleanly to 0px by t = 0.74s), a deterministic burst of 26 halftone ink micro-spatter droplets radiating outward from the corners, a faint expanding dry-pressure shock halo, and a punchy Web Audio rubber-stamp thud when unmuted.
- Phase 3 (t = 0.75s to 4.25s — Crisp Landed Archival Hold): The double-ruled geometric ink seal sits razor-sharp and 100% legible at rest, revealing subtle deterministic letterpress halftone distress perforations, crisp inner star/diamond punchmarks, and gentle ink-absorption contrast settling while corner registration indices remain crisp and balanced.
- Phase 4 (t = 4.25s to 5.00s — Tactile Sheet Advance Reset): A clean archival editorial slip-wipe glides across the specimen sheet (in Warm Paper / Dark mode) or dissolves cleanly with a diagonal halftone mask (in Transparent mode), seamlessly transitioning back into the descending seal at t = 5.00s === 0.00s with zero dark or blank flash.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D tactile letterpress & archival artwork: warm cotton paper fiber grain, brutalist corner registration crosshairs, double-ruled geometric verification seal with notched corner accents, procedural halftone dot & letterpress stipple distress mask, 26 deterministic radial ink micro-spatter droplets, and dynamic impact drop shadow. Zero external images.

## Tone
Tactile Swiss-brutalist archival editorial: heavy cotton rag warmth, saturated vermilion press ink, razor-sharp double-rule geometry, honest letterpress grain, and decisive mechanical punch.

---
— Prompt by VibeFather · https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
