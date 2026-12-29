---
name: "Spring OTP Verification Input"
rounded: "none"
colors:
  porcelain_studio: "#F3F5F9"
  pure_instrument_white: "#FFFFFF"
  cobalt_sky: "#0284C7"
  signal_emerald: "#10B981"
  crimson_coral: "#F43F5E"
  obsidian_vault: "#0A0D12"
  graphite_ink: "#0F172A"
  steel_muted: "#64748B"
typography:
  display: { family: "Outfit", weights: [500, 600, 700] }
  body: { family: "Inter", weights: [400, 500, 600, 700] }
  mono: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Centered instrument studio proportions: 56px top bar, spacious focal canvas (min-h-[440px] sm:min-h-[490px]) keeping the verification card and tactile controls above the fold on desktop, 10px–14px inter-slot gaps (scaling neatly to 6px–8px on 390px mobile or 8-slot mode), and max-w-[1120px] studio container."
radius: "24px for the studio canvas and verification card; 14px–16px for Vault Tiles, 9999px pill capsules for Floating Pills, 0px bottom-rail hairline underline for Bottom Rail, and 18px frosted panes for Biometric Glass."
---

# Spring OTP Verification Input — Design System

## Overview
An atomic single-component interactive studio showcasing a generously scaled, centered Spring OTP Verification Input for [BRAND] on a luminous precision canvas, complete with spring-pop digit entry, gliding focus halo, smart paste-all wave, simulated error shake versus verified emerald glow, optional Web Audio clicks, live prop controls, and copyable React + Tailwind TSX.

- Audience: Frontend engineers, design engineers, and security UX teams evaluating and integrating a high-craft tactile verification code input in React applications.
- Tone: Precision Swiss-modernist security craft: luminous, crisp, tactile, and focused entirely on the verification component and its live studio controls.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Studio** `#F3F5F9` — Default luminous studio canvas with fine technical dot grid
- **Pure Instrument White** `#FFFFFF` — Elevated verification card and crisp milled digit tile surface in Light mode
- **Cobalt Sky** `#0284C7` — Primary focus accent ([ACCENT_COLOR]) for the gliding focus halo, active caret, and interactive highlights
- **Signal Emerald** `#10B981` — Verified success state borders, celebratory burst ring, and status glow
- **Crimson Coral** `#F43F5E` — Invalid code error shake border flash, soft crimson aura, and retry cue
- **Obsidian Vault** `#0A0D12` — Dark backdrop mode canvas surface paired with #131823 elevated digit wells
- **Graphite Ink** `#0F172A` — High-contrast primary digit numerals, headline, and active controls on Light canvas
- **Steel Muted** `#64748B` — Recipient subtitle, keyboard cheat-sheet hints, and monospace telemetry badges

## Typography
- **display** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **body** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **mono** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered instrument studio proportions: 56px top bar, spacious focal canvas (min-h-[440px] sm:min-h-[490px]) keeping the verification card and tactile controls above the fold on desktop, 10px–14px inter-slot gaps (scaling neatly to 6px–8px on 390px mobile or 8-slot mode), and max-w-[1120px] studio container.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% vector & CSS optical craft: custom geometric [BRAND] inline SVG seal icon, crisp Lucide icons, dual-tone atmospheric radial stage lighting (cobalt sky + mint emerald in Light mode; deep oceanic aurora in Glass mode), subtle 24px studio dot grid, and an animated SVG radial ring burst on successful verification. Zero bitmap photos.

## Shapes
- Border radius: 24px for the studio canvas and verification card; 14px–16px for Vault Tiles, 9999px pill capsules for Floating Pills, 0px bottom-rail hairline underline for Bottom Rail, and 18px frosted panes for Biometric Glass. (token: `none`)

## Components
- Minimal Studio Header Bar (Full-width single-row studio header (h-14, px-4 sm:px-6, max-w-[1160px] mx-auto) with subtle bottom hairline divider. Cleanly adapts on 390px mobile without wrapping or overflow.)
- Interactive Studio Canvas & Centered Spring OTP Card (Centered rounded-3xl interactive canvas (max-w-[1120px] mx-auto, min-h-[440px] sm:min-h-[485px], p-4 sm:p-8) supporting Light (#F3F5F9 porcelain + dual radial sky-cobalt #BAE6FD and mint #A7F3D0 aura + 24px dot matrix), Dark (#0A0D12 obsidian vault + deep cyan/emerald ambient glow), and Glass (vivid oceanic aurora mesh #0C4A6E -> #0F766E -> #1E1B4B behind frosted backdrop-blur panes). Verification card is centered (w-full max-w-[540px], rounded-3xl, p-6 sm:p-8). Digit slots measure 56px×68px on desktop (scaling cleanly down to 44px×56px on 390px mobile or 8-slot mode so all slots fit comfortably on a single row without horizontal scroll).)
- Tactile Preset & Live Prop Control Dock (Centered floating control dock (max-w-[1120px] mx-auto, mt-4, rounded-2xl, p-4) arranged as a balanced 4-column control row on desktop and a clean 2-column responsive grid on 390px mobile with generous touch targets and zero overflow.)
- Collapsible Copyable Code & TSX Studio Drawer (Max-w-[1120px] mx-auto, mt-4, rounded-2xl dark code workbench (#0B0F19) with monospace line-number gutter, pure-TS syntax token coloring, and contained horizontal scroll inside the `<pre>` viewport.)
- Minimal Studio Micro-Footer (Max-w-[1120px] mx-auto, py-6 px-2 flex flex-wrap items-center justify-between gap-3 text-xs muted monospace.)

## Do's and Don'ts
- Don't: Do NOT build a full login page, marketing landing page, feature grid, or multi-step auth flow—keep the entire application strictly an atomic single-component studio focused on the centered Spring OTP Verification Input.
- Don't: Do NOT write any external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in the repository, HTML, CSS, JS, comments, or even inside the copyable TSX code strings.
- Don't: Do NOT use href="./" on interactive links; use semantic buttons or href="#" with event.preventDefault() so clicking never reloads or leaves the studio.
- Don't: Do NOT mention VibeFather, any competitor, or any real fintech/auth vendor brand names inside the UI, masked email, demo code labels, or generated TSX code (except the optional [CREDIT] footer link).
- Don't: Do NOT display any calendar years, dates, or copyright years anywhere in the studio.
- Don't: Do NOT load external MP3/WAV sound files; synthesize all optional mechanical ticks, error buzzes, and verification chimes strictly via the browser Web Audio API after the first user gesture, with an accessible mute/unmute toggle in the top bar.
- Don't: Do NOT copy restricted UI library source code (Aceternity UI, Tailwind Plus, etc.) or use commercial fonts.
- Don't: Do NOT hide primary elements behind clip-path or opacity:0 scroll observers; the OTP input studio must be immediately rendered and interactive on initial paint.
- Don't: Do NOT generate production source maps (build.sourcemap: false) and guarantee zero console errors and zero horizontal overflow at both 1440×900 desktop and 390×844 mobile.

## Motion
- Spring-pop digit entry animates each newly typed or pasted numeral from scale 0.45 and y +12px into place using selectable physics profiles (Snappy: 520/30, Bouncy: 380/18, Silky: 260/26)
- Single shared layoutId="otp-focus-halo" luminous focus ring glides smoothly across slots during typing, backspace retreat, click focus, and Left/Right/Home/End keyboard traversal
- Smart paste-all populates remaining slots in a rapid 45ms staggered wave so pasted codes visibly ripple across the input matrix
- Invalid code triggers a damped horizontal spring shake (x: [0, -12, 11, -8, 6, -3, 0]) paired with a brief crimson slot aura; valid [DEMO_VALID_CODE] runs a 360ms shimmer check then blossoms into a staggered emerald wave and expanding SVG verification ring
- Procedural Web Audio API synthesizer generates distinct, low-volume tactile sounds: crisp mechanical tick on digit entry, soft low thud on backspace, brief dissonant double-tap on error, and gentle ascending triad chime on verified success
- Full prefers-reduced-motion compliance substitutes instant crisp visual state changes without shake or travel motion

## Imagery
100% vector & CSS optical craft: custom geometric [BRAND] inline SVG seal icon, crisp Lucide icons, dual-tone atmospheric radial stage lighting (cobalt sky + mint emerald in Light mode; deep oceanic aurora in Glass mode), subtle 24px studio dot grid, and an animated SVG radial ring burst on successful verification. Zero bitmap photos.

## Tone
Precision Swiss-modernist security craft: luminous, crisp, tactile, and focused entirely on the verification component and its live studio controls.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-otp-verification-input · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
