---
name: "Split-Curtain Kinetic Title Motion"
rounded: "sm"
colors:
  studio_obsidian: "#0B0C0F"
  slate_deck: "#14161C"
  graphite_hairline: "#262A34"
  bone_paper: "#F4EFE6"
  ink_primary: "#F7F5F0"
  ink_muted: "#98A0B3"
  vermilion_blade: "#FF4D2E"
  signal_lime: "#D4FF3F"
typography:
  stage_display: { family: "Syne", weights: [700, 800] }
  studio_ui: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  timecode_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight architectural instrument grid: 56px top studio bar, 16px outer workspace gutters on desktop (12px on mobile), 12px internal control stack rhythm, generous centered matte framing around the cinema stage so the artwork commands primary visual weight."
radius: "Crisp Swiss micro-corners: 10px for stage bezel and floating panels, 6px for segmented buttons and inputs, 2px for technical badges and registration chips."
---

# Split-Curtain Kinetic Title Motion — Design System

## Overview
A standalone atomic 60fps motion studio for [BRAND] focused on a single precision editorial split-curtain kinetic headline opener. Users customize upper and lower typography, accent colors, curtain physics, aspect ratio, and transparent alpha output on a centered live canvas, scrub the deterministic timeline, export 60fps WebM videos or 2x transparent PNG frames offline, and copy ready-to-paste HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Motion designers, video editors, creative directors, indie creators, and frontend engineers producing crisp title cards and launch openers.
- Tone: Swiss editorial precision, crisp studio instrumentation, high-contrast tactile craft, restrained technical copy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#0B0C0F` — Main application viewport and cinema surround background
- **Slate Deck** `#14161C` — Top header bar, inspector panel, transport dock, and code drawer surface
- **Graphite Hairline** `#262A34` — 1px structural borders, registration ticks, and slider tracks
- **Bone Paper** `#F4EFE6` — High-contrast stage typography on dark canvas and light editorial backdrop preset
- **Ink Primary** `#F7F5F0` — Primary UI labels, headings, and active buttons on dark panels
- **Ink Muted** `#98A0B3` — Secondary inspector labels, frame counters, and keyboard shortcut badges
- **Vermilion Blade** `#FF4D2E` — Default [ACCENT_HEX] precision horizontal cutter hairline, playhead needle, and primary CTA
- **Signal Lime** `#D4FF3F` — 60fps telemetry dot, live corner registration marks, and active export confirmation accent

## Typography
- **Stage Display** — Syne (OFL), weights 700/800. Self-host the font files.
- **Studio UI** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Timecode & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight architectural instrument grid: 56px top studio bar, 16px outer workspace gutters on desktop (12px on mobile), 12px internal control stack rhythm, generous centered matte framing around the cinema stage so the artwork commands primary visual weight.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D typography, precision vector registration crosshairs, subtle micro-grain film texture drawn on an offscreen canvas pattern, and crisp transparent checkerboard matte — zero external photographs or raster downloads.

## Shapes
- Border radius: Crisp Swiss micro-corners: 10px for stage bezel and floating panels, 6px for segmented buttons and inputs, 2px for technical badges and registration chips. (token: `sm`)

## Components
- Top Studio Header (Sticky 56px horizontal bar on #14161C with 1px #262A34 bottom hairline. On desktop (1440px) displays all three groups on one row; on mobile (390px) collapses cleanly into a compact top row (brand + SFX + Export) with a scrollable aspect-ratio pill strip directly underneath and zero horizontal overflow.)
- Centered Cinema Stage (Takes primary center-left column (~68% width on 1440px desktop, full width on 390px mobile) inside a deep #0B0C0F studio well with subtle dot-grid mat framing. Maintains exact aspect ratio (16:9, 9:16, or 1:1) scaled cleanly within available viewport height without clipping or scrollbars. Clicking the stage toggles play/pause.)
- Transport & Scrubbable Timeline Bar (Docked directly beneath the Cinema Stage inside a clean #14161C pill/panel with 1px #262A34 border. Touch-friendly 44px minimum target heights for scrubber thumb and transport buttons on 390px mobile.)
- Parameter Inspector & Presets Dock (360px fixed-width scrollable right dock on desktop (>= 1024px) bordered by 1px #262A34 on #14161C; stacks cleanly below the Transport Bar on tablet/mobile (390px) with crisp segmented 'Controls' / 'Code' tabs.)
- Multi-Engine Copyable Code Panel (Monospace JetBrains Mono code block inside #0B0C0F inset surface with subtle line numbers, horizontal scroll protection, clean color-coded token highlights rendered in TypeScript (zero heavy external highlighter bundles), and top segmented engine selector.)
- Offline Export Pipeline & Studio Footer (Subtle floating toast notifications anchored bottom-left above the compact 36px footer strip (#0B0C0F with #262A34 top border), never obscuring the cinema stage.)

## Do's and Don'ts
- Don't: Do not include any backend, API endpoints, analytics, tracking scripts, or remote media requests.
- Don't: Do not include any external CDN URL strings (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, source code, or inside the copyable HTML+GSAP / Remotion / React Motion code snippet strings.
- Don't: Do not use href='./' or bare directory links anywhere; use href='#' for placeholder or reset anchors and explicit file names for any page link.
- Don't: Do not emit source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ cleanly under 20 MB.
- Don't: Do not display calendar years, dates, real brand names, third-party product logos, or recognizable commercial hardware silhouettes anywhere in copy or graphics.
- Don't: Do not mention VibeFather anywhere inside the studio UI, canvas, or exported snippets (only the optional [CREDIT] footer link is allowed), and never use the phrase 'Vibe Motion' or reference any competing library.
- Don't: Do not start Web Audio automatically on page load; audio synthesis must stay muted until a user clicks the sound toggle, with zero external MP3/WAV files.
- Don't: Do not hide primary UI elements or canvas sections using clip-path: inset(...) waiting for an IntersectionObserver; the cinema stage must render immediately visible on load.
- Don't: Do not break layout at 390×844 mobile or 1440×900 desktop; verify zero console errors and zero horizontal overflow.

## Motion
- Normalized deterministic timeline t in [0, 1] over configurable duration (default 3.0s at 60fps = 180 frames) with seamless looping.
- Phase 1 (t 0.00 to 0.18): Precision horizontal hairline blade draws outward from center crosshair with glowing vermilion tip sparks while corner registration marks lock into the stage perimeter.
- Phase 2 (t 0.18 to 0.46): Opposing split-curtain reveal — upper clip plane lifts [TOP_HEADLINE] upward from behind the blade while lower clip plane drops [BOTTOM_HEADLINE] downward with spring-damped deceleration and letter-tracking settle, while [KICKER_LABEL] glides into the upper margin.
- Phase 3 (t 0.46 to 0.76): Editorial showcase hold with subtle counter-drift micro-parallax, crisp blade sheen sweep, and rotating corner crosshairs.
- Phase 4 (t 0.76 to 0.94): Swift opposing curtain retraction back into the central slit followed by hairline collapse to a pinpoint spark at t = 0.98 for an invisible loop seam.
- Prefers-reduced-motion: automatically pauses at peak showcase frame t = 0.54 on load so both headlines and the vermilion blade are immediately sharp and readable while still allowing manual scrubbing or explicit playback.

## Imagery
100% procedural Canvas 2D typography, precision vector registration crosshairs, subtle micro-grain film texture drawn on an offscreen canvas pattern, and crisp transparent checkerboard matte — zero external photographs or raster downloads.

## Tone
Swiss editorial precision, crisp studio instrumentation, high-contrast tactile craft, restrained technical copy.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-curtain-kinetic-title-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
