---
name: "Kinetic Typography Titles Kit"
rounded: "lg"
colors:
  monitor_obsidian: "#080B11"
  rack_panel: "#111622"
  studio_chalk: "#F8FAFC"
  timecode_mint: "#34D399"
  signal_amber: "#F59E0B"
typography:
  display: { family: "Syne", weights: [700, 800] }
  body: { family: "Space Grotesk", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Compact 3-pane NLE workstation: 260px left preset rail, fluid centered stage, 300px right inspector."
radius: "14px monitor canvas, 10px preset tiles and inspector inputs."
---

# Kinetic Typography Titles Kit — Design System

## Overview
Build an interactive **16-Block Deterministic Kinetic Typography Motion Studio** for '[STUDIO_NAME]' previewing '[HEADLINE_TEXT]' with kicker '[KICKER_TEXT]'. Studio layout features a crisp left block library (`16` kinetic openers grouped into `Mask Reveals / Swiss Grids / Editorial Serifs / Tech Decodes`), a centerpiece **60fps Deterministic Canvas Stage** (`16:9` / `9:16` / `1:1` aspect switcher + `Dark / Light / Transparent Alpha Checker` backdrop switcher + frame-accurate scrubbable timeline bar `0.00s – 3.50s` with Play/Pause/Loop & Frame Counter `000–210`), and a right inspector panel for live Headline/Kicker editing, Accent Color presets, Speed/Easing tuning, **Export 60fps WebM Video** (`MediaRecorder` on canvas), **Export 2x PNG Frame**, and a **3-Tab Code Exporter (`HTML + GSAP / HyperFrames` · `Remotion TSX` · `AI Motion Prompt`)**. Every single one of the 16 title blocks renders cleanly via a pure deterministic `renderTitleAt(ctx, width, height, progress, params)` function (zero `Date.now()`, zero unseeded random): Split-Line Curtain Rise, Editorial Serif Tracking Bloom, Swiss Crosshair Wipe, Monospace Glyph Scramble Decode, Staggered Word Stamp, Elastic Ribbon Stretch, Kinetic Mask Box Slide, Dual-Axis Mirror Flip, Film-Frame Counter Opener, Horizontal Ticker Lockup, Perspective Tilt Slam, Ink-Reveal Brush Mask, Brutalist Block Stamp, Minimal Hairline Underline, Chromatic Offset Flash, and Chapter Numeral Split.

- Audience: Video creators, motion designers, SaaS marketers, and AI video builders using HyperFrames or Remotion.
- Tone: Broadcast motion-design workstation: obsidian monitor chrome, razor-sharp display typography, frame-accurate timecode.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Monitor Obsidian** `#080B11` — Workstation frame and dark stage backdrop
- **Rack Panel** `#111622` — Sidebar and inspector panel surfaces
- **Studio Chalk** `#F8FAFC` — Primary kinetic display letters
- **Timecode Mint** `#34D399` — Active playhead scrubber and primary export CTA
- **Signal Amber** `#F59E0B` — Accent highlights and kinetic rules

## Typography
- **Display** — Syne (OFL), weights 700/800. Self-host the font files.
- **Body** — Space Grotesk (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Compact 3-pane NLE workstation: 260px left preset rail, fluid centered stage, 300px right inspector.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure procedural vector typography and crisp editorial framing on HTML5 Canvas; zero external images.

## Shapes
- Border radius: 14px monitor canvas, 10px preset tiles and inspector inputs. (token: `lg`)

## Components
- 16-Preset Kinetic Title Library (260px scrollable left rail)
- 60fps Deterministic Stage & Timeline Scrubber (Fluid centered monitor + bottom scrubber)
- Live Editor, WebM Export & GSAP/Remotion Code Panel (300px right studio inspector)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Never write CDN script tags in the code exporter; always use clean ES module imports.

## Motion
- Pure deterministic 60fps Canvas `renderAt(t)` frame rendering with zero drift
- Instant scrubbing across 0–210 frames

## Imagery
Pure procedural vector typography and crisp editorial framing on HTML5 Canvas; zero external images.

## Tone
Broadcast motion-design workstation: obsidian monitor chrome, razor-sharp display typography, frame-accurate timecode.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-typography-titles-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
