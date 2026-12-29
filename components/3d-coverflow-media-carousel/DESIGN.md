---
name: "3D CoverFlow Media Carousel"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#090A0D"
  elevated_glass_surface: "#12151C"
  specular_hairline_border: "#262B36"
  primary_ink: "#F4F6FA"
  secondary_slate_ink: "#8E96A8"
  chromatic_sky_accent: "#38BDF8"
  emerald_center_sleeve_accent: "#10B981"
  vermilion_highlight_accent: "#F97316"
typography:
  display_edition_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_artist_metadata: { family: "Inter", weights: [400, 500, 600] }
  catalog_codes_runtime_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport zero-chrome flex centering (min-h-screen w-full overflow-x-hidden) with generous breathing room around the 3D stage. On 1440x900 desktop, each square cover sleeve measures 280px by 280px inside a 100% width max-w-[1120px] perspective container with 390px vertical stage height (accommodating the glossy reflection plane). On 390x844 mobile, sleeves scale down cleanly to 204px by 204px with tighter horizontal fan offsets so flanking sleeves peek symmetrically with zero horizontal page scroll."
radius: "14px subtle precision corner radius on every 3D cover sleeve and its floor reflection, 9999px full pill on the scrubber dock and bottom-right Controls/Code floating bar, and 16px on the collapsible Controls popover and Code drawer."
---

# 3D CoverFlow Media Carousel — Design System

## Overview
A museum-grade, zero-chrome standalone 3D perspective CoverFlow media carousel UI component for [BRAND] ([COLLECTION_TITLE]), centered on a pure obsidian studio stage (#090A0D) with spring-damped drag, wheel, click, and keyboard navigation, glossy floor reflections, subtle Web Audio tactile ticks, and a minimal bottom-right floating Controls & Code pill.

- Audience: Frontend engineers, design engineers, and creative studios dropping a tactile 3D showcase carousel into music apps, media catalogs, editorial lookbooks, or product galleries.
- Tone: Precision dark studio craft — restrained, tactile, atmospheric, and razor-sharp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Backdrop** `#090A0D` — Pure uniform full-viewport stage background
- **Elevated Glass Surface** `#12151C` — Compact scrubber dock, Controls popover, and Code sheet panels
- **Specular Hairline Border** `#262B36` — Crisp 1px borders around glass pills, drawers, and sleeve rims
- **Primary Ink** `#F4F6FA` — Active edition title, primary button icons, and code headings
- **Secondary Slate Ink** `#8E96A8` — Artist names, catalog codes, runtime labels, and control captions
- **Chromatic Sky Accent** `#38BDF8` — Default [ACCENT_COLOR] for active scrubber tick, focus ring, and slider fill
- **Emerald Center Sleeve Accent** `#10B981` — Default active sleeve (CAT-04) ambient studio bloom and geometric focal glow
- **Vermilion Highlight Accent** `#F97316` — Warm geometric sleeve energy balancing cool cyan and emerald palettes

## Typography
- **Display / Edition Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls / Artist Metadata** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Catalog Codes / Runtime / TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-chrome flex centering (min-h-screen w-full overflow-x-hidden) with generous breathing room around the 3D stage. On 1440x900 desktop, each square cover sleeve measures 280px by 280px inside a 100% width max-w-[1120px] perspective container with 390px vertical stage height (accommodating the glossy reflection plane). On 390x844 mobile, sleeves scale down cleanly to 204px by 204px with tighter horizontal fan offsets so flanking sleeves peek symmetrically with zero horizontal page scroll.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external images or stock photos. Render 7 distinct, museum-grade 280x280 inline SVG edition covers (each with unique Swiss grid geometry, layered SVG gradients, fine registration marks, concentric arcs or stepped monoliths, subtle procedural grain pattern via SVG feTurbulence or dot matrices, and crisp built-in typography) plus synchronized CSS-masked inverted floor reflections.

## Shapes
- Border radius: 14px subtle precision corner radius on every 3D cover sleeve and its floor reflection, 9999px full pill on the scrubber dock and bottom-right Controls/Code floating bar, and 16px on the collapsible Controls popover and Code drawer. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage & 3D CoverFlow Stage (Full-viewport centered flex column (min-h-screen w-full bg-[#090A0D] overflow-x-hidden flex flex-col items-center justify-center px-4 py-8). Behind the active sleeve sits an atmospheric soft radial aura (max 560px diameter, opacity 0.16, pointer-events-none) colored by the active edition's accent. The 3D carousel track uses perspective: 1200px, preserve-3d, overflow-visible vertically while bounded cleanly inside an overflow-x-clip wrapper so 390px mobile viewports never produce horizontal scrollbar overflow. Users can pointer-drag anywhere on the stage (cursor-grab / active:cursor-grabbing), scroll with mouse wheel or trackpad, click any visible flanking card to focus it, or press ArrowLeft, ArrowRight, Home, and End keys.)
- Active Edition Metadata & Tactile Glass Scrubber Dock (Centered vertical stack (max-w-[440px] w-full mt-2 flex flex-col items-center gap-3 text-center). The metadata container keeps a fixed height so switching cards never shifts vertical layout. The glass scrubber pill uses bg-[#12151C]/80 backdrop-blur-md border border-white/10 rounded-full px-3 py-2 flex items-center gap-3 shadow-[0_12px_40px_rgba(0,0,0,0.55)]. All interactive targets meet at least 36px-44px hit area with crisp visible focus rings.)
- Corner Floating Controls & Code Pill (Stage Chrome) (Wrapper uses fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome attribute. On narrow 390px screens, the Controls popover constrains width to calc(100vw - 32px) max-w-[300px] and the Code modal scrolls cleanly inside a max-h-[75vh] dark glass sheet with Escape key and backdrop click dismissal.)

## Do's and Don'ts
- Don't: Do NOT add outer marketing headers, top navbars, hero titles, descriptive paragraphs, feature grids, or page footers — present ONLY the standalone 3D CoverFlow component centered on the pure #090A0D studio stage.
- Don't: Do NOT display any dates, release years (e.g. 2024, 2025, 2026), or timestamps anywhere on the covers, metadata, or UI.
- Don't: Do NOT use real brand names, real music platforms, real artists, real album art, or recognizable commercial hardware silhouettes anywhere in copy, titles, or code.
- Don't: Do NOT load any external images, remote scripts, Google Fonts CDN links, or audio files; all artwork is inline SVG and all audio is synthesized locally via the Web Audio API.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code/Credit wrapper; keep all studio chrome strictly inside that wrapper.
- Don't: Do NOT produce source maps (set build.sourcemap = false), backend calls, or horizontal viewport overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere in the component UI except the compact optional [CREDIT] link tucked inside the bottom-right data-vf-stage-chrome pill.

## Motion
- Critically damped spring loop (default stiffness 220, damping 26) interpolating continuous fractional carousel position so pointer drags, wheel flicks, and clicks glide seamlessly at 60fps.
- Continuous 3D perspective curve per card offset d = index - pos: rotateY(-sign(d) * min(|d|, 1) * tiltAngle), non-linear translateX fan spacing, translateZ depth recession (-min(|d|, 3) * depthStep), and subtle scale + opacity attenuation.
- Directional specular edge sheen and shadow dimming computed from card angle so sleeves catch virtual overhead studio light as they rotate through center.
- Smooth 420ms ambient backdrop radial glow crossfade synchronized to the active sleeve's dominant pigment.
- prefers-reduced-motion: replace spring velocity overshoot with crisp 180ms ease-out transitions and disable continuous shimmer.

## Imagery
Zero external images or stock photos. Render 7 distinct, museum-grade 280x280 inline SVG edition covers (each with unique Swiss grid geometry, layered SVG gradients, fine registration marks, concentric arcs or stepped monoliths, subtle procedural grain pattern via SVG feTurbulence or dot matrices, and crisp built-in typography) plus synchronized CSS-masked inverted floor reflections.

## Tone
Precision dark studio craft — restrained, tactile, atmospheric, and razor-sharp.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-coverflow-media-carousel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
