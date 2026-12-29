---
name: "Social Quote Highlight Card Motion"
rounded: "full"
colors:
  printroom_midnight: "#0B0E18"
  editorial_slate: "#141928"
  rule_hairline: "#252E45"
  archival_cream: "#FAF4E6"
  cobalt_ink: "#141D3D"
  acid_chartreuse: "#D9FF3F"
  signal_vermilion: "#FF4D2E"
  studio_chalk: "#F1F5FF"
  editorial_pewter: "#8B96B2"
typography:
  display_quote_serif_oversized_quotation_mark: { family: "Fraunces", weights: [500, 600, 700] }
  studio_ui_controls_author_attribution: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  episode_badges_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Balanced darkroom editorial workspace: 56px top instrument bar, generous centered canvas well with 16px stage surround padding (12px on mobile), 64px docked playhead console underneath, and a 376px right-hand copy and style parameter deck."
radius: "Tactile print-studio geometry: 16px floating quote card sheet inside the canvas (with optional crisp editorial corner crop ticks), 12px stage well and inspector cards, 8px swatches and segmented controls, and 999px waveform bars and playhead thumb."
---

# Social Quote Highlight Card Motion — Design System

## Overview
A standalone atomic 60fps editorial motion studio for [BRAND] focused on an animated marker-pen highlight text reveal and author quote card featuring [QUOTE_TEXT] attributed to [AUTHOR_NAME] ([AUTHOR_ROLE]) with badge [EPISODE_TAG]. Users edit highlighted phrases live via inline ==phrase== markup, swap editorial themes, marker stroke styles, and card layouts, switch between 16:9, 9:16, 1:1, and transparent Alpha frames, scrub a deterministic 60fps timeline, export real offline 60fps WebM video or 2x transparent PNG snapshots, and copy clean HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Podcast hosts, video essayists, newsletter editors, social reel creators, and design engineers who drop animated editorial pull-quotes into videos and social clips.
- Tone: Tactile printroom editorial precision, kinetic highlighter energy, high-contrast magazine typography, zero marketing clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Printroom Midnight** `#0B0E18` — Primary studio surround backdrop and deep stage well matting
- **Editorial Slate** `#141928` — Sticky top instrument bar, docked playhead transport bar, and inspector panel surface
- **Rule Hairline** `#252E45` — Crisp 1px structural borders, segmented dividers, and timeline track edges
- **Archival Cream** `#FAF4E6` — Primary floating paper quote card sheet inside the default Printroom Acid stage theme
- **Cobalt Ink** `#141D3D` — High-contrast Fraunces display quote typography and author lockup ink on archival paper
- **Acid Chartreuse** `#D9FF3F` — Signature chisel-tip fluorescent highlighter marker sweep behind ==highlighted== phrases and active primary export accent
- **Signal Vermilion** `#FF4D2E` — Oversized sculptural quotation glyph, corner registration pips, live voice-waveform bars, and editorial rule accent
- **Studio Chalk** `#F1F5FF` — Primary studio chrome labels, button text, and active telemetry readouts
- **Editorial Pewter** `#8B96B2` — Secondary field labels, monospace timestamps, and keyboard shortcut hints

## Typography
- **Display Quote Serif & Oversized Quotation Mark** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI Controls & Author Attribution** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Episode Badges, Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Balanced darkroom editorial workspace: 56px top instrument bar, generous centered canvas well with 16px stage surround padding (12px on mobile), 64px docked playhead console underneath, and a 376px right-hand copy and style parameter deck.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D printroom artwork: cached offscreen fine archival paper grain texture, editorial corner registration crop marks, sculpted vector quotation glyph, realistic chisel-tip fluorescent marker sweeps with multi-pass fiber strokes, geometric duotone monogram emblem, animated voice waveform bars, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Shapes
- Border radius: Tactile print-studio geometry: 16px floating quote card sheet inside the canvas (with optional crisp editorial corner crop ticks), 12px stage well and inspector cards, 8px swatches and segmented controls, and 999px waveform bars and playhead thumb. (token: `full`)

## Components
- Top Editorial Instrument Bar (Sticky 56px instrument bar on #141928 with 1px #252E45 bottom hairline. Clean single row on 1440px desktop; compacts gracefully into a crisp two-row header (brand + export actions on top, scrollable aspect pills beneath) on 390px mobile with zero horizontal overflow.)
- Centered 60fps Cinema Stage (Primary center-left canvas well (~68% width on 1440px desktop, full width on 390px mobile) on #0B0E18 with faint technical framing guides and zero canvas clipping at any aspect ratio. Clicking the stage toggles play/pause.)
- Playhead Transport & Phase Timeline (Docked directly below the Cinema Stage on #141928 with 1px #252E45 border and >= 44px touch targets on 390px mobile.)
- Quote Copy, Marker & Theme Parameter Deck (376px scrollable right inspector on desktop (>= 1024px) styled on #141928 with structured compact fieldsets; stacks cleanly beneath the transport bar on 390px mobile.)
- Multi-Engine Copyable Code Drawer (Deep #0B0E18 code well in JetBrains Mono with segmented engine switcher across the top, clean horizontal scroll, and sticky Copy action.)
- Offline WebM/PNG Exporter & Minimal Footer (Non-blocking floating bottom-left status toast positioned cleanly above the 36px #0B0E18 footer bordered by a 1px #252E45 hairline.)

## Do's and Don'ts
- Don't: No backend, remote APIs, telemetry scripts, or external asset requests.
- Don't: Never include external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript source, or copyable HTML+GSAP / Remotion / React Motion snippet strings.
- Don't: Never use href='./' or bare directory links anywhere; use href='#' for in-page actions and explicit filenames for file links.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never use real authors, real podcasts, real magazines, social network logos, social verified checkmarks, commercial OS window chrome, or real calendar years/dates anywhere in the canvas or UI.
- Don't: Never mention VibeFather inside the studio UI, rendered canvas quote cards, or copyable code snippets (except the optional [CREDIT] footer link), and never mention competitors or restricted marketing phrases.
- Don't: Never autoplay Web Audio on load; synthesize felt-tip marker swooshes and settle chimes strictly via the Web Audio API only after explicit user unmute, with zero external audio files.
- Don't: Never hide sections with clip-path: inset(...) plus IntersectionObserver; the cinema stage must render immediately visible on load.
- Don't: Zero horizontal overflow and zero console errors at both 1440×900 desktop and 390×844 mobile.

## Motion
- Deterministic normalized clock t in [0, 1] across user-configurable duration (default 4.5s at 60fps = 270 frames) with smooth seamless looping.
- Phase 1 — Card Entrance & Registration Lock (t 0.00 to 0.16): The archival quote card lifts gently into frame with damped spring easing (scale 0.94 to 1.00, 18px upward glide, layered drop shadow bloom) while four corner editorial crop marks and the [EPISODE_TAG] capsule snap crisply into place.
- Phase 2 — Oversized Quote Mark & Kinetic Line Reveal (t 0.14 to 0.34): The sculptural Signal Vermilion quotation glyph sweeps in from the upper left while each auto-wrapped Fraunces serif quote line rises smoothly out of clean line masks with staggered 40ms cadence.
- Phase 3 — Chisel-Tip Marker Highlight Sweeps (t 0.34 to 0.68): Each ==highlighted== phrase receives a sequential left-to-right fluorescent Acid Chartreuse marker sweep drawn with an 18-degree slanted chisel nib, subtle seeded pressure undulation along top and bottom ink edges, slight edge ink buildup, fine horizontal felt-fiber streaks, and a crisp leading nib highlight gleam. Multi-line highlighted phrases hand off smoothly from line end to next line start.
- Phase 4 — Author Attribution & Live Voice Waveform (t 0.66 to 0.86): The hairline divider draws left-to-right beneath the quote, revealing the procedural duotone monogram avatar, [AUTHOR_NAME], [AUTHOR_ROLE], and an 11-bar Signal Vermilion audio waveform pulsing organically with deterministic harmonic phases.
- Phase 5 — Editorial Hold & Loop Reset (t 0.86 to 1.00): A crisp poised reading hold followed by a gentle 0.06 opacity/lift boundary settle prepares a clean loop seam for 60fps WebM recordings.
- Prefers-reduced-motion: pauses automatically at hero showcase frame t = 0.84 on load so the full quote card, completed Acid Chartreuse chisel-tip highlights, oversized Signal Vermilion quote mark, and author lockup with waveform are immediately crisp without forced motion.

## Imagery
100% procedural Canvas 2D printroom artwork: cached offscreen fine archival paper grain texture, editorial corner registration crop marks, sculpted vector quotation glyph, realistic chisel-tip fluorescent marker sweeps with multi-pass fiber strokes, geometric duotone monogram emblem, animated voice waveform bars, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Tone
Tactile printroom editorial precision, kinetic highlighter energy, high-contrast magazine typography, zero marketing clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/social-quote-highlight-card-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
