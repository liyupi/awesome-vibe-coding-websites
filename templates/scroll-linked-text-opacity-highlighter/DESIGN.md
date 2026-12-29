---
name: "Scroll-Linked Text Opacity Highlighter"
rounded: "none"
colors:
  obsidian_studio_backdrop: "#090A0D"
  stark_grid_surface: "#0D0F14"
  precision_grid_hairline: "#1E222B"
  luminous_white_ink: "#F8FAFC"
  muted_slate_ink: "#7D8596"
  electric_sky_accent: "#38BDF8"
  ultraviolet_accent: "#A78BFA"
  emerald_alt_accent: "#10B981"
typography:
  kinetic_manifesto_display_text: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_popover_labels: { family: "Inter", weights: [400, 500, 600] }
  progress_metrics_indices_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport zero-chrome flex centering (min-h-screen w-full bg-[#090A0D] overflow-x-hidden flex items-center justify-center p-4 sm:p-8). The standalone stark-grid component container spans max-w-[880px] w-full with a 44px top metadata cell, spacious display typography interior (px-6 py-9 sm:px-12 sm:py-14), and a 64px bottom tactile scrubber cell separated by 1px #1E222B rules. On 390x844 mobile, display text scales gracefully via clamp(1.45rem, 4.2vw, 2.65rem) with zero horizontal overflow."
radius: "4px razor-sharp architectural frame corners with subtle SVG corner crosshair ticks (+), 9999px full pills on passage switches, scrubber play button, and bottom-right Controls/Code bar, and 12px on the Controls popover and Code drawer."
---

# Scroll-Linked Text Opacity Highlighter — Design System

## Overview
A museum-grade, zero-chrome standalone Scroll-Linked Text Opacity Highlighter UI component for [BRAND] ([PASSAGE_LABEL]), centered on an obsidian stark-grid studio backdrop (#090A0D) where large display manifesto words illuminate continuously from 18% muted ink to 100% white with gradient accent emphasis, controlled via mouse wheel, click-to-seek words, an integrated tactile scrubber rail, and an auto-glide toggle.

- Audience: Frontend developers, design engineers, and dark SaaS product teams building scroll-driven narrative typography reveals with tactile polish.
- Tone: Precision dark editorial engineering — stark, calm, luminous, and rhythmically paced.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Backdrop** `#090A0D` — Pure uniform full-viewport dark studio background
- **Stark Grid Surface** `#0D0F14` — Subtly elevated architectural component container framed by crisp 1px rules
- **Precision Grid Hairline** `#1E222B` — Outer architectural borders, horizontal cell dividers, and corner registration ticks
- **Luminous White Ink** `#F8FAFC` — 100% illuminated manifesto typography and active readout figures
- **Muted Slate Ink** `#7D8596` — Top hairline eyebrow text, inactive passage tabs, and rail hints
- **Electric Sky Accent** `#38BDF8` — Default [ACCENT_START] gradient lead stop, pulse dot, and progress bar start
- **Ultraviolet Accent** `#A78BFA` — Default [ACCENT_END] gradient end stop illuminating key phrases and scrubber glow
- **Emerald Alt Accent** `#10B981` — Selectable alternate gradient preset swatch in the Controls popover

## Typography
- **Kinetic Manifesto Display Text** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Popover Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Progress Metrics, Indices & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-chrome flex centering (min-h-screen w-full bg-[#090A0D] overflow-x-hidden flex items-center justify-center p-4 sm:p-8). The standalone stark-grid component container spans max-w-[880px] w-full with a 44px top metadata cell, spacious display typography interior (px-6 py-9 sm:px-12 sm:py-14), and a 64px bottom tactile scrubber cell separated by 1px #1E222B rules. On 390x844 mobile, display text scales gracefully via clamp(1.45rem, 4.2vw, 2.65rem) with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external photos or raster assets. Visual precision comes entirely from typographic craft, dual-stop gradient text clips, crisp 1px stark-grid architectural framing with 4 subtle SVG corner registration crosshairs (+), and a precision tick-marked tactile scrubber track indicating emphasis phrase positions.

## Shapes
- Border radius: 4px razor-sharp architectural frame corners with subtle SVG corner crosshair ticks (+), 9999px full pills on passage switches, scrubber play button, and bottom-right Controls/Code bar, and 12px on the Controls popover and Code drawer. (token: `none`)

## Components
- Zero-Chrome Obsidian Stark-Grid Kinetic Typography Stage (Full-viewport centered container (min-h-screen w-full bg-[#090A0D] overflow-x-hidden flex items-center justify-center px-4 py-8 sm:px-8). Component frame spans max-w-[880px] w-full relative bg-[#0D0F14] border border-[#1E222B] rounded-[4px] shadow-[0_24px_80px_rgba(0,0,0,0.65)]. Display text uses font-semibold tracking-[-0.03em] leading-[1.32] at clamp(1.45rem, 3.5vw, 2.65rem) with each clickable token wrapped cleanly in an inline-block span so word wrapping remains natural on both 1440px desktop and 390px mobile.)
- Integrated Tactile Scroll Scrubber & Playback Rail (Flex row (px-4 sm:px-6 h-16 flex items-center gap-3 sm:gap-4 border-t border-[#1E222B] bg-[#0B0D12]). Scrubber track has flex-1 h-9 flex items-center cursor-ew-resize touch-none select-none so pointer dragging works effortlessly on both mouse and 390px mobile touchscreens without triggering horizontal scroll.)
- Corner Floating Controls & Code Pill (Stage Chrome) (Wrapper uses fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome attribute. On 390px mobile screens, the Controls popover constrains width to calc(100vw - 32px) max-w-[300px] and the Code modal scrolls cleanly within max-h-[75vh] with Escape and backdrop dismissal.)

## Do's and Don'ts
- Don't: Do NOT add outer marketing headers, top navbars, hero banners, feature sections, or page footers — present ONLY the standalone Scroll-Linked Text Opacity Highlighter component centered on the pure #090A0D obsidian backdrop.
- Don't: Do NOT display any dates, years, changelogs with dates, or timestamps anywhere in the manifesto passages or scrubber interface.
- Don't: Do NOT use real brand names, real SaaS slogans, or trademarked product copy anywhere in titles, passages, or code.
- Don't: Do NOT load external images, remote scripts, Google Fonts CDN links, or external audio files; all icons are bundled via lucide-react and optional tick audio is synthesized locally with Web Audio API.
- Don't: Do NOT open at 0% completely unreadable text — initialize directly at 56% mid-reveal progress so illuminated white words, gradient emphasis phrases, and 18% dimmed ink are immediately visible on first paint.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code/Credit wrapper; keep all stage chrome strictly inside that wrapper.
- Don't: Do NOT emit source maps (build.sourcemap = false), backend calls, or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere in the component UI except the tiny optional [CREDIT] link tucked inside the bottom-right data-vf-stage-chrome pill.

## Motion
- Smooth spring-damped progress target interpolation (60fps requestAnimationFrame) so mouse wheel notches, rail drags, and word clicks glide continuously across the manifesto without harsh step jumps.
- Continuous per-token illumination math: for token index i of N and reveal softness window S, local activation a = clamp((progress * (N + S) - i) / S, 0, 1), mapping opacity linearly from dimOpacity (default 0.18) to 1.0 and subtly brightening emphasized gradient tokens with an optional soft luminance drop-shadow.
- Active wavefront indicator: the token currently crossing the mid-activation frontier gets a subtle 1px accent underline pulse so the moving scroll focal point stays legible.
- Auto-glide playback mode glides smoothly at configurable speed (0.5x to 2.0x) from 0% to 100%, pauses 900ms at full illumination, then resets smoothly to repeat; any wheel, click, or rail drag cleanly hands control back to the user.
- prefers-reduced-motion: disables auto-glide loop and velocity smoothing, jumping directly to scrubbed or clicked reveal progress cleanly.

## Imagery
Zero external photos or raster assets. Visual precision comes entirely from typographic craft, dual-stop gradient text clips, crisp 1px stark-grid architectural framing with 4 subtle SVG corner registration crosshairs (+), and a precision tick-marked tactile scrubber track indicating emphasis phrase positions.

## Tone
Precision dark editorial engineering — stark, calm, luminous, and rhythmically paced.

---
— Prompt by VibeFather · https://vibefather.ai/t/scroll-linked-text-opacity-highlighter · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
