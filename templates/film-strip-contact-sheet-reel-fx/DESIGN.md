---
name: "Film Strip Contact Sheet Reel FX"
rounded: "full"
colors:
  darkroom_obsidian: "#0A0A0C"
  celluloid_base_black: "#141418"
  silver_paper_white: "#F5F3EE"
  platinum_midtone: "#A8A49C"
  amber_rebate_stamp: "#E5A93B"
  grease_pencil_crimson: "#E11D48"
  light_table_warm_glow: "#EAE6DF"
  darkroom_graphite_hairline: "#27272C"
typography:
  editorial_hero_display_serif: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  studio_controls_clean_sans: { family: "Inter", weights: [400, 500, 600] }
  rebate_numbers_stock_code_timecode_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas; the 35mm film strip contact sheet and zoom-in reveal occupy 85%+ of viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe margin and >= 12px mobile safe margin so zero sprockets, rebate codes, or headlines clip on 1440x900 or 390x844."
radius: "3px rounded-rectangle 35mm film sprocket perforations, 2px crisp negative frame corners, 9999px compact floating bottom-right control pill, 14px collapsible Studio drawer, 8px swatches and inputs."
---

# Film Strip Contact Sheet Reel FX — Design System

## Overview
A pure studio-stage 60fps tactile analog 35mm film-strip contact sheet opener motion studio featuring sprocket-perforated celluloid strips in horizontal or vertical orientation, subtle mechanical gate weave, amber edge frame numbers, six procedural monochrome vector frames, an expressive red grease-pencil hero selection circle, smooth camera zoom-in title reveal, synthesized Web Audio projector clack foley, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Documentary editors, editorial photographers, architecture monographs, fashion lookbook teams, and independent film directors crafting high-taste reel openers.
- Tone: Refined darkroom monochrome editorial craft: velvety silver-halide contrast, warm amber celluloid edge stamps, raw wax grease-pencil spontaneity, and serene museum-grade serif typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Darkroom Obsidian** `#0A0A0C` — Default deep studio light-table surround and dark celluloid negative backdrop
- **Celluloid Base Black** `#141418` — 35mm film strip base surface framing each exposure and sprocket rail
- **Silver Paper White** `#F5F3EE` — High-contrast serif display [REEL_TITLE], sunlit architectural highlights, and crisp UI text
- **Platinum Midtone** `#A8A49C` — Monochrome tonal grading inside procedural frames, [SUBTITLE], and subtle control metadata
- **Amber Rebate Stamp** `#E5A93B` — Authentic translucent amber edge frame numbers (01A–06A), rebate arrows, and [FILM_STOCK] imprint
- **Grease-Pencil Crimson** `#E11D48` — Hand-drawn waxy chinagraph selection circle and corner approval tick around hero frame 04A
- **Light-Table Warm Glow** `#EAE6DF` — Backlit illumination glowing softly through punched sprocket holes and alternate Light-Table backdrop preset
- **Darkroom Graphite Hairline** `#27272C` — Compact floating bottom-right control pill border and collapsible Studio drawer dividers

## Typography
- **Editorial Hero Display Serif** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Studio Controls & Clean Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Rebate Numbers, Stock Code & Timecode Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas; the 35mm film strip contact sheet and zoom-in reveal occupy 85%+ of viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 20px desktop safe margin and >= 12px mobile safe margin so zero sprockets, rebate codes, or headlines clip on 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D analog monochrome art: six distinct minimalist editorial compositions inside 35mm frames (brutalist arch shadow, spiral staircase chiaroscuro, ceramic monolith silhouette, dramatic colonnade skylight hero frame, cantilevered bridge geometry, and modernist facade reflections), punched backlit sprocket holes, amber edge rebates, textured wax grease-pencil strokes, and deterministic silver-halide film grain. Zero external images.

## Shapes
- Border radius: 3px rounded-rectangle 35mm film sprocket perforations, 2px crisp negative frame corners, 9999px compact floating bottom-right control pill, 14px collapsible Studio drawer, 8px swatches and inputs. (token: `full`)

## Components
- Full-Viewport 35mm Contact Sheet Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-5`). Canvas scales cleanly for 16:9 (default), 1:1, and 9:16 within safe margins so both 1440x900 desktop and 390x844 mobile stay tack-sharp with zero cropped sprockets or horizontal overflow.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with sharp `1px` darkroom border (`#27272C`) and zero clipping.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not print, mention, or imitate any real film stock trademarks, camera manufacturers, photographic paper brands, or commercial editing software names.
- Don't: Do not display any calendar dates, years, or dated darkroom timestamps anywhere on the film strip or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); generate film grain, gate weave, and wax brush jitter deterministically from t so scrubbing and WebM capture stay frame-identical.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cropped film edges, or unscrollable clipped drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user click gesture; keep sound muted by default with an obvious unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 8.0 seconds; initial load starts at t = 3.25s mid grease-pencil circle selection advancing live into the optical push-in reveal (or crisp static hero zoom hold at t = 5.4s when prefers-reduced-motion is active).
- Film-strip transport & gate weave (0.0s to 2.6s): sprocket-perforated 35mm contact sheet strips glide across horizontally (or vertically in Vertical Reel mode) with stepped transport cadence and sub-pixel deterministic gate weave, settling smoothly with Hero Frame 04A centered.
- Grease-pencil hero selection (2.6s to 3.9s): organic double-pass waxy brush stroke in [MARKER_COLOR] rapidly circles Hero Frame 04A with realistic textured bristle width modulation and adds an editor check tick at the top-right corner.
- Optical loupe zoom-in & title reveal (3.9s to 6.9s): smooth cubic ease-in-out camera push-in enlarges Hero Frame 04A to dominate the stage while keeping amber 04A edge numbers and backlit sprockets gently visible along the margins; [BRAND], serif [REEL_TITLE], and [SUBTITLE] fade up cleanly under deterministic 24fps-stepped subtle silver grain.
- Pull-back advance reset (6.9s to 8.0s): optical pull-back and swift film-advance glide return seamlessly to the loop start with zero jump cut.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D analog monochrome art: six distinct minimalist editorial compositions inside 35mm frames (brutalist arch shadow, spiral staircase chiaroscuro, ceramic monolith silhouette, dramatic colonnade skylight hero frame, cantilevered bridge geometry, and modernist facade reflections), punched backlit sprocket holes, amber edge rebates, textured wax grease-pencil strokes, and deterministic silver-halide film grain. Zero external images.

## Tone
Refined darkroom monochrome editorial craft: velvety silver-halide contrast, warm amber celluloid edge stamps, raw wax grease-pencil spontaneity, and serene museum-grade serif typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/film-strip-contact-sheet-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
