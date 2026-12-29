---
name: "SaaS Changelog Release Card Motion FX"
rounded: "full"
colors:
  obsidian_void_stage: "#06080D"
  carbon_release_surface: "#0D1119"
  emerald_shipped_glow: "#10B981"
  luminous_cyan_beam: "#38BDF8"
  spectral_indigo_aura: "#818CF8"
  titanium_white_ink: "#F8FAFC"
  slate_telemetry_ink: "#94A3B8"
  precision_hairline: "#1E293B"
typography:
  release_display_heading: { family: "Space Grotesk", weights: [500, 600, 700] }
  feature_body_sans: { family: "Inter", weights: [400, 500, 600] }
  version_telemetry_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh studio canvas with zero page scroll; changelog composition occupies 85%+ of viewport cleanly (16:9 default, switchable to 1:1 and 9:16) with >= 24px desktop margin and >= 12px mobile margin so zero edges crop on 1440x900 or 390x844."
radius: "24px outer release card, 14px feature shipping rows, 10px micro-demo telemetry panels, 9999px version odometer badge and floating studio pill, 16px collapsible drawer."
---

# SaaS Changelog Release Card Motion FX — Design System

## Overview
A pure studio-stage 60fps dark SaaS product changelog and version release announcement motion generator featuring a mechanical version badge odometer, travelling luminous perimeter border beam, 3 staggered shipped feature rows with emerald checkmarks and animated procedural micro-demos, Web Audio chimes, transparent/solid backdrop toggles, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: SaaS founders, indie hackers, developer relations teams, and product engineers announcing new software releases.
- Tone: Razor-sharp, high-craft dark SaaS engineering precision with luminous fintech mesh energy and emerald verification clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void Stage** `#06080D` — Default full-viewport precision dark SaaS canvas background
- **Carbon Release Surface** `#0D1119` — Main changelog card fill with 1px hairline border and subtle top light sheen
- **Emerald Shipped Glow** `#10B981` — Primary verified shipped accent for animated checkmarks, live status dot, and micro-demo telemetry
- **Luminous Cyan Beam** `#38BDF8` — Travelling perimeter border beam highlight and luminous mesh glow
- **Spectral Indigo Aura** `#818CF8` — Secondary luminous fintech mesh bloom and border beam gradient tail
- **Titanium White Ink** `#F8FAFC` — Crisp high-contrast headline, version odometer digits, and shipped item titles
- **Slate Telemetry Ink** `#94A3B8` — Subtle feature metadata tags, channel badge, and inactive row labels
- **Precision Hairline** `#1E293B` — 1px structural grid lines, card divider rules, and micro-demo borders

## Typography
- **Release Display Heading** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Feature Body Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Version & Telemetry Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh studio canvas with zero page scroll; changelog composition occupies 85%+ of viewport cleanly (16:9 default, switchable to 1:1 and 9:16) with >= 24px desktop margin and >= 12px mobile margin so zero edges crop on 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn high-DPI HTML5 Canvas dark engineering artwork: subtle luminous radial mesh bloom, calibrated architectural dot-grid sheen, procedural geometric product emblem, continuous rounded-rect luminous perimeter beam, and 3 animated micro-demo telemetry panels. Zero external images.

## Shapes
- Border radius: 24px outer release card, 14px feature shipping rows, 10px micro-demo telemetry panels, 9999px version odometer badge and floating studio pill, 16px collapsible drawer. (token: `full`)

## Components
- Full-Viewport Deterministic Changelog Release Canvas Stage (Fixed full-viewport centered flex stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Canvas dynamically scales for 16:9 (default), 1:1, or 9:16 within safe viewport bounds at full devicePixelRatio so 1440x900 desktop and 390x844 mobile stay crisp with zero clipping or overflow.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390px mobile with crisp 1px hairline border and dark translucent surface.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not include any real SaaS, fintech, or developer-tool brand names, logos, or copied changelog layouts.
- Don't: Do not display any calendar dates, publication years, or dated release timestamps anywhere in the UI.
- Don't: Do not surround the release stage with permanent sidebars, marketing headers, copy paragraphs, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cropped canvas edges, or clipped controls on 390x844 mobile or 1440x900 desktop.
- Don't: Do not start Web Audio automatically before a user gesture; keep sound muted by default with an obvious mute/unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline over an 8.5s seamless release choreography loop (paused in full illuminated state at t = 6.2s when prefers-reduced-motion is active).
- Continuous luminous travelling perimeter border beam (#38BDF8 -> #818CF8 -> #10B981) smoothly orbits the rounded rectangle edge of the release card at 0.25 revolutions/sec with soft radial bloom.
- Version badge odometer rolls vertically with spring overshoot (0.2s–1.6s) through preceding semantic numerals into [VERSION], triggering a crisp specular sweep upon lock-in.
- Three shipped feature rows stagger in at 1.9s, 3.2s, and 4.5s with spring translate-Y + opacity reveal, animated SVG-like canvas checkmark stroke draw, emerald ripple pulse, and live looping procedural micro-demos.
- Compact drawer transitions with 220ms cubic-bezier(0.22, 1, 0.36, 1) anchored from bottom-right.

## Imagery
100% code-drawn high-DPI HTML5 Canvas dark engineering artwork: subtle luminous radial mesh bloom, calibrated architectural dot-grid sheen, procedural geometric product emblem, continuous rounded-rect luminous perimeter beam, and 3 animated micro-demo telemetry panels. Zero external images.

## Tone
Razor-sharp, high-craft dark SaaS engineering precision with luminous fintech mesh energy and emerald verification clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/saas-changelog-release-card-motion-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
