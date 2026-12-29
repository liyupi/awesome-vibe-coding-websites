---
name: "Minimal Chapter Title Card Wipe FX"
rounded: "none"
colors:
  swiss_alabaster_paper: "#F4F3EF"
  stark_carbon_ink: "#0E0F11"
  international_signal_vermilion: "#E5321C"
  architectural_hairline_gray: "#D6D4CE"
  drafting_slate_ink: "#52555B"
  carbon_grid_graphite: "#24262B"
  porcelain_high_ink: "#F7F6F2"
typography:
  swiss_oversized_index_tight_tracked_headline: { family: "Archivo", weights: [600, 700, 800] }
  clean_subtitle_studio_controls: { family: "Inter", weights: [400, 500, 600] }
  grid_coordinates_series_kicker_timecode_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The Swiss chapter title card canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe padding and >= 12px mobile safe padding, ensuring zero clipped numerals, registration crosshairs, or text at 1440x900 or 390x844."
radius: "0px razor-sharp Swiss poster card, geometric curtain blades, and structural grid frame; 9999px compact bottom-right floating control pill; 12px collapsible Studio drawer; 6px color swatches and inputs."
---

# Minimal Chapter Title Card Wipe FX — Design System

## Overview
A pure studio-stage 60fps Swiss International Typographic Style chapter title card & geometric curtain wipe motion studio occupying 85%+ of the viewport, featuring razor-sharp dual-blade curtain sweeps, an architectural 12-column hairline coordinate grid with corner registration marks, an oversized neo-grotesque chapter numeral, vermilion hairline rule, tight-tracked display headline and subtitle, synthesized minimalist Web Audio percussion, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Video essayists, motion designers, documentary editors, architectural studios, and product storytellers building crisp editorial chapter dividers.
- Tone: Disciplined Zurich modernist precision: razor-sharp hairline grids, stark ink contrast, signal-vermilion geometric punctuation, crisp percussive timing, and zero decorative noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Swiss Alabaster Paper** `#F4F3EF` — Default warm-cool archival studio canvas surface and clean poster field
- **Stark Carbon Ink** `#0E0F11` — Oversized chapter numeral, primary tight-tracked headline, leading geometric wipe blade, and dark Carbon Monolith backdrop preset
- **International Signal Vermilion** `#E5321C` — Trailing razor-sharp geometric wipe strip, central horizontal hairline rule, chapter index square registration dot, and active progress tick
- **Architectural Hairline Gray** `#D6D4CE` — Subtle 12-column Swiss grid guide lines, outer frame border, and millimeter ruler edge marks on light backdrop
- **Drafting Slate Ink** `#52555B` — Tracked [BRAND] series kicker, [SUBTITLE] descriptor, grid coordinate labels ('COL 01'–'COL 12'), and secondary registration crosshairs
- **Carbon Grid Graphite** `#24262B` — Subtle architectural grid rules and control drawer dividers in Carbon Monolith dark theme
- **Porcelain High Ink** `#F7F6F2` — Inverted primary display typography and crisp icons on Carbon Monolith dark backdrop and floating dark pill

## Typography
- **Swiss Oversized Index & Tight-Tracked Headline** — Archivo (OFL), weights 600/700/800. Self-host the font files.
- **Clean Subtitle & Studio Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Grid Coordinates, Series Kicker & Timecode Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The Swiss chapter title card canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe padding and >= 12px mobile safe padding, ensuring zero clipped numerals, registration crosshairs, or text at 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic procedural Swiss graphic composition rendered in high-DPI HTML5 Canvas 2D: twelve-column hairline grid, four corner registration crosshairs, millimeter edge tick ruler, dual-blade solid geometric curtain wipe geometry, masked kinetic typography layers, signal-accent index square, and subtle archival grain toggle. Zero external images.

## Shapes
- Border radius: 0px razor-sharp Swiss poster card, geometric curtain blades, and structural grid frame; 9999px compact bottom-right floating control pill; 12px collapsible Studio drawer; 6px color swatches and inputs. (token: `none`)

## Components
- Full-Viewport Swiss Chapter Wipe Canvas Stage (Fixed full-viewport centered studio stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-5`). Canvas container maintains exact chosen aspect ratio (16:9 default, 1:1, or 9:16) filling 85%+ of viewport cleanly on both 1440x900 desktop and 390x844 mobile with zero overflow or clipped text.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 left-3 right-3 sm:left-auto z-30` on 390x844 mobile with compact spacing, 40px+ touch targets, and zero viewport clipping.)

## Do's and Don'ts
- Don't: Do not include any backend, external API requests, CDN fonts, CDN scripts, or external image/audio files.
- Don't: Do not reference or imitate any real publishing house, film studio, broadcast network, or commercial video editing software names.
- Don't: Do not display any calendar dates, years, or dated issue stamps anywhere on the title card or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); every wipe position, typography mask, and grid element must be a pure function of t so scrubbing, 2x PNG export, and 60fps WebM capture match frame for frame.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, explanatory paragraphs, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating control pill and drawer wrapper.
- Don't: Do not display the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Controls drawer footer.
- Don't: Do not leave the canvas blank or obscured by a curtain at t = 0.8s–1.5s; ensure the chapter numeral, hairline rule, and title card are already crisp and legible during that window.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped typography, or unscrollable clipped drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not start Web Audio before an explicit user interaction; keep audio muted by default with an obvious unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline looping cleanly over 6.0 seconds; initial load starts at t = 0.90s advancing live at 60fps so the razor-sharp vermilion blade exit, oversized '02' chapter numeral, architectural grid, hairline rule, and bold headline are already crisp and legible between t = 0.8s and 1.5s (holds statically at t = 2.40s when prefers-reduced-motion is enabled).
- Dual-blade geometric curtain wipe (0.00s to 0.72s): a stark Carbon Ink primary curtain followed closely by a vibrant [ACCENT_COLOR] trailing razor band sweeps swiftly across the frame with exponential quartic deceleration (Horizontal Blade left-to-right default, switchable to Vertical Shutter top-to-bottom or Split Curtain center-out), uncovering the 12-column hairline grid and corner registration crosshairs.
- Typographic baseline rise & hairline lock (0.28s to 1.15s): oversized chapter index ('02') glides upward from a clipped architectural baseline mask with subtle micro-settle; a precision 2px [ACCENT_COLOR] hairline rule shoots cleanly across the focal row while [BRAND], tight-tracked [CHAPTER_TITLE], and [SUBTITLE] reveal in crisp masked increments.
- Precision editorial hold & telemetry cadence (1.15s to 4.85s): crisp readable hold with calibrated micro-motion—a thin bottom hairline progress bar tracks chapter dwell time, corner registration crosshairs settle with crisp contrast, and a tiny coordinate marker ('SEC / 02') ticks cleanly along the upper grid rail.
- Clean reverse curtain reset (4.85s to 6.00s): a crisp trailing [ACCENT_COLOR] + Carbon Ink geometric curtain sweeps back across the composition to wipe the typography cleanly into the seamless loop boundary.

## Imagery
100% deterministic procedural Swiss graphic composition rendered in high-DPI HTML5 Canvas 2D: twelve-column hairline grid, four corner registration crosshairs, millimeter edge tick ruler, dual-blade solid geometric curtain wipe geometry, masked kinetic typography layers, signal-accent index square, and subtle archival grain toggle. Zero external images.

## Tone
Disciplined Zurich modernist precision: razor-sharp hairline grids, stark ink contrast, signal-vermilion geometric punctuation, crisp percussive timing, and zero decorative noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/minimal-chapter-title-card-wipe-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
