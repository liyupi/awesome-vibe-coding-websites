---
name: "Screen Zoom Callout Spotlight FX"
rounded: "full"
colors:
  obsidian_stage: "#05070D"
  deep_navy_ambient: "#0F172A"
  slate_glass_surface: "#0B111E"
  specular_edge: "#243452"
  emerald_signal: "#10B981"
  electric_cyan: "#22D3EE"
  porcelain_ink: "#F8FAFC"
  muted_slate_text: "#94A3B8"
typography:
  display_ui_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  interface_body_callout_subtext: { family: "Inter", weights: [400, 500, 600] }
  telemetry_metrics_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100vh zero-chrome stage with zero outer margins; procedural SaaS frame maintains 16:10 internal geometry scaled proportionally with safe 6% viewport breathing margin; floating bottom-right control pill sits at exact 16px inset (bottom-4 right-4)."
radius: "18px outer SaaS shell, 12px inner metric and feature cards, 9999px pill badges, floating callout pill, and bottom-right stage control bar."
---

# Screen Zoom Callout Spotlight FX — Design System

## Overview
Build a full-viewport 100vw x 100vh cinema-grade 60fps screen-recording zoom callout spotlight motion stage for [BRAND] with procedural Canvas 2D SaaS UI art, critically damped spring camera pan/zoom, Bezier cursor glide with click ripple rings, radial backdrop dimming, floating glass callout pill, subtle Web Audio foley, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: SaaS founders, product marketers, developer advocates, and video editors producing crisp product launch reels, feature walkthroughs, and social video clips.
- Tone: Precision luminous fintech cinematography: deep obsidian studio lighting, razor-sharp UI geometry, silky physical spring easing, restrained specular highlights, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#05070D` — Full-bleed studio backdrop canvas
- **Deep Navy Ambient** `#0F172A` — Radial studio rim light and soft ambient floor reflection
- **Slate Glass Surface** `#0B111E` — Procedural SaaS application window and elevated card body
- **Specular Edge** `#243452` — Crisp 1px top bezel highlights and subtle UI dividers
- **Emerald Signal** `#10B981` — Primary luminous fintech accent for highlight glow, click ripples, and active toggle
- **Electric Cyan** `#22D3EE` — Secondary luminous accent for cursor trail, live spline gradient, and callout telemetry dot
- **Porcelain Ink** `#F8FAFC` — High-contrast primary headline and metric numerals (WCAG AAA)
- **Muted Slate Text** `#94A3B8` — Secondary labels, axis ticks, and helper captions (WCAG AA)

## Typography
- **Display & UI Headings** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Interface Body & Callout Subtext** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Telemetry Metrics & Timecode** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh zero-chrome stage with zero outer margins; procedural SaaS frame maintains 16:10 internal geometry scaled proportionally with safe 6% viewport breathing margin; floating bottom-right control pill sits at exact 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn high-DPI HTML5 Canvas 2D artwork: multi-layer atmospheric studio lighting, subtle radial floor reflection, crisp vector fintech dashboard with spline area chart, KPI cards, live routing toggle, custom geometric arrow cursor, feathered spotlight mask, and frosted callout pill. Zero external image files.

## Shapes
- Border radius: 18px outer SaaS shell, 12px inner metric and feature cards, 9999px pill badges, floating callout pill, and bottom-right stage control bar. (token: `full`)

## Components
- Full-Bleed Pure Studio Stage (Fixed full-viewport container (w-screen h-screen overflow-hidden relative bg-[#05070D]) containing a responsive Retina-scaled <canvas> (devicePixelRatio capped at 2) that seamlessly adapts layout proportions for both 1440x900 desktop and 390x844 mobile without clipping or scrollbars.)
- Procedural SaaS Workspace & Target Spotlight Engine (1160x720 virtual coordinate space centered cleanly inside the active viewport/aspect frame, transformed as a unified camera rig (translate + scale + subtle 2D perspective sheen) so every pixel scales razor-sharp even at 2.0x zoom.)
- Animated Cursor Physics & Anchored Callout Pill (Rendered natively on the same high-DPI Canvas 2D context in camera-aware screen coordinates so the callout pill stays razor-crisp and never clips outside the safe frame on desktop or mobile viewports.)
- Synthesized Web Audio Foley Engine (Headless engine controlled via a single compact speaker icon button inside the bottom-right floating stage pill.)
- Floating Bottom-Right Stage Chrome Pill, Customize Drawer & Export/Code Suite (Outer wrapper fixed bottom-4 right-4 z-50 with attribute data-vf-stage-chrome="" and max-w-[calc(100vw-32px)]. All popovers/drawers render inside this same data-vf-stage-chrome wrapper so thumbnails and hover capture hide 100% of controls automatically while live visitors get full interactivity.)

## Do's and Don'ts
- Don't: No backend, API calls, external image URLs, CDN scripts, CDN stylesheets, or analytics.
- Don't: Never place permanent top headers, navigation bars, sidebars, marketing paragraphs, or footers around the motion stage.
- Don't: Never start t=0 on a blank, black, or faded-out frame; t=0 must immediately display the crisp zoomed spotlight callout hero composition.
- Don't: Never omit the data-vf-stage-chrome attribute on the outer floating bottom-right control pill wrapper and its drawers.
- Don't: Never include real software brands, operating system trademarks, commercial hardware frames, competitor names, or calendar years/dates anywhere in the UI, code snippets, or sample data.
- Don't: Never use Math.random() inside renderScene(t); all ripples, chart pulses, and trajectories must be 100% deterministic functions of t.
- Don't: Never ship source maps (build.sourcemap must be false) and never use absolute root paths (Vite base must be './').
- Don't: Never auto-play Web Audio before user gesture; audio must start muted with an explicit toggle.

## Motion
- Deterministic 6.0s seamless loop via window.__vfRenderAt(t) at 60fps using analytical spring interpolation (stiffness 170, damping 24) and cubic Bezier cursor splines.
- Phase-aligned hero start at t=0.0s: canvas opens directly in the iconic zoomed-in 1.95x spotlight frame with glowing highlight border, subtle radial dim mask, active ripple shimmer, cursor settled beside the active toggle, and crisp floating callout pill already readable.
- 0.0s to 1.8s: Zoomed spotlight hold with subtle cinema camera micro-drift, animated live sparkline pulse, and specular edge glint gliding across the highlighted card.
- 1.8s to 2.6s: Smooth critically damped spring zoom-out to 1.0x full workspace overview while radial dim veil lifts to reveal the complete multi-card SaaS console.
- 2.6s to 3.55s: Bespoke cursor with soft velocity banking (-12deg to +8deg) and luminous cyan comet trail glides smoothly across the UI toward the selected target card.
- 3.55s to 3.85s: Tactile click detent (scale 0.86 bounce) triggers dual expanding concentric emerald-cyan ripple rings and visibly flips the target card's live status toggle with green luminous sweep.
- 3.85s to 5.3s: Spring camera accelerates into 1.95x zoom centered on the active target region while surrounding UI dims smoothly to 36% opacity and the anchored frosted callout pill springs into place with connector line and badge pulse, settling seamlessly into t=6.0s == t=0.0s.
- Respect prefers-reduced-motion by pausing auto-playback on the crisp t=0.0s spotlight hero frame while preserving manual scrubbing, Play/Pause, live customization, and exports.

## Imagery
100% procedural code-drawn high-DPI HTML5 Canvas 2D artwork: multi-layer atmospheric studio lighting, subtle radial floor reflection, crisp vector fintech dashboard with spline area chart, KPI cards, live routing toggle, custom geometric arrow cursor, feathered spotlight mask, and frosted callout pill. Zero external image files.

## Tone
Precision luminous fintech cinematography: deep obsidian studio lighting, razor-sharp UI geometry, silky physical spring easing, restrained specular highlights, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/screen-zoom-callout-spotlight-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
