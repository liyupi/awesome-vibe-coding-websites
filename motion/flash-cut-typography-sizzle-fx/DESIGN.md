---
name: "Flash Cut Typography Sizzle FX"
rounded: "none"
colors:
  porcelain_daylight: "#F4F7FB"
  frosted_mist_glass: "#E6EEF8"
  obsidian_inversion: "#0A0D14"
  electric_cobalt: "#2563EB"
  signal_vermilion: "#FF4D2E"
  pure_daylight_white: "#FFFFFF"
  slate_registration: "#64748B"
typography:
  massive_kinetic_word_slams: { family: "Syne", weights: [700, 800] }
  keynote_subheads_split_lockups: { family: "Space Grotesk", weights: [500, 600, 700] }
  beat_counters_registration_marks: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100vh stage with crisp architectural 32px registration crosshair inset; kinetic typography scales fluidly to span 76%-86% of active frame width with generous vertical clarity; floating bottom-right control pill pinned at 16px inset (bottom-4 right-4)."
radius: "0px razor-sharp full-frame flash inversions paired with 16px frosted architectural accent cards and 9999px kinetic pill stamps and corner control bar."
---

# Flash Cut Typography Sizzle FX — Design System

## Overview
Build a full-viewport 100vw x 100vh beat-synced keynote flash-cut typography sizzle opener for [BRAND] in a crisp frosted-daylight aesthetic with rapid kinetic word slams, hard polarity inversion frames, electric cobalt and vermilion flash cuts, spring punch-in zooms, deterministic micro camera shake, optional Web Audio percussion hits, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: Product marketers, founders, creative directors, and short-form video creators producing launch trailers, keynote openers, and high-retention Reels and YouTube intros.
- Tone: Razor-sharp Swiss keynote cinematography: stark daylight porcelain against obsidian black inversions, punchy cobalt and vermilion signal flashes, crisp geometric registration marks, relentless rhythmic discipline.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight** `#F4F7FB` — Primary frosted-daylight stage canvas and architectural cards
- **Frosted Mist Glass** `#E6EEF8` — Translucent glass card fill, geometric registration grids, and soft light halos
- **Obsidian Inversion** `#0A0D14` — High-contrast primary display ink and full-bleed polarity inversion flash backdrop
- **Electric Cobalt** `#2563EB` — Full-bleed metric flash cut surface, kinetic underline sweeps, and accent stamps
- **Signal Vermilion** `#FF4D2E` — High-voltage micro-cut flash accent, corner crosshairs, and beat indicator dot
- **Pure Daylight White** `#FFFFFF` — Inverted kinetic headline ink on obsidian, cobalt, and vermilion flash frames
- **Slate Registration** `#64748B` — Subtle Swiss grid coordinates, frame ticks, and technical micro-labels

## Typography
- **Massive Kinetic Word Slams** — Syne (OFL), weights 700/800. Self-host the font files.
- **Keynote Subheads & Split Lockups** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Beat Counters & Registration Marks** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh stage with crisp architectural 32px registration crosshair inset; kinetic typography scales fluidly to span 76%-86% of active frame width with generous vertical clarity; floating bottom-right control pill pinned at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D kinetic typography, Swiss registration crosshairs, frosted translucent glass cards, radial burst lines, polarity inversion flash frames, and directional motion-blur echo trails. Zero external image assets.

## Shapes
- Border radius: 0px razor-sharp full-frame flash inversions paired with 16px frosted architectural accent cards and 9999px kinetic pill stamps and corner control bar. (token: `none`)

## Components
- Full-Bleed Frosted-Daylight Kinetic Stage (Fixed full-viewport container (w-screen h-screen overflow-hidden relative bg-[#F4F7FB]) with Retina-scaled <canvas> (devicePixelRatio capped at 2). Aspect-ratio modes (Full / 16:9 / 9:16 / 1:1) center the active frame cleanly on a dark neutral matte surround with fine crop ticks.)
- Beat-Synced Typography Choreography & Polarity Engine (Auto-measures every glyph string via canvas text metrics and dynamically adjusts font size and line wrapping so custom user headlines never clip horizontally on 1440x900 desktop, 390x844 mobile, or 9:16 vertical export.)
- Beat-Locked Web Audio Percussion Synthesizer (Headless synthesizer toggled by a compact audio icon button inside the bottom-right floating control pill.)
- Floating Bottom-Right Stage Chrome Pill, Script Customizer & Export/Code Drawer (Fixed bottom-4 right-4 z-50 wrapper with attribute data-vf-stage-chrome="" and max-w-[calc(100vw-32px)], keeping all popovers nested inside the same chrome wrapper so thumbnails and hover capture remain 100% pure.)

## Do's and Don'ts
- Don't: No backend, API calls, external media URLs, CDN scripts, CDN fonts, or analytics.
- Don't: Never surround the motion canvas with permanent headers, navbars, sidebars, marketing copy, or footers.
- Don't: Never render a blank white or blank black frame at t=0; t=0 must immediately show Beat 1's bold frosted-daylight kinetic headline lockup.
- Don't: Never omit data-vf-stage-chrome on the outer floating bottom-right control pill wrapper and its popovers.
- Don't: Never include real keynote event names, hardware brand trademarks, competitor names, or calendar years/dates anywhere in the copy or generated code.
- Don't: Never use Math.random() inside renderScene(t); camera shake and flash textures must be 100% deterministic functions of t.
- Don't: Never emit source maps (build.sourcemap: false) and always keep Vite base: './'.
- Don't: Never play Web Audio automatically prior to user interaction.

## Motion
- Deterministic 4.8s seamless 10-beat loop (125 BPM default, 0.48s per beat) via window.__vfRenderAt(t) at 60fps.
- Beat 1 (0.00s-0.48s, iconic t=0 hero frame): Frosted-daylight #F4F7FB canvas with subtle radial ice-cobalt ambient glow, architectural corner crosshairs, and massive Syne 800 [HEADLINE_ONE] already locked at punch scale (1.06 -> 1.00) with vermilion accent tick and cobalt '[BRAND] // 01' pill so t=0 is instantly bold and complete.
- Beat 2 (0.48s-0.96s): Hard polarity inversion to #0A0D14 obsidian ground slamming white [HEADLINE_TWO] with rapid tracking expansion, 120ms decaying +/-5px deterministic camera impact shake, and vermilion slash wipe.
- Beat 3 (0.96s-1.44s): Full-bleed electric cobalt #2563EB flash frame punching huge [KEY_METRIC] with concentric expanding geometric square rings and monospace 'REALTIME CORE' caption.
- Beat 4 (1.44s-1.92s): Rapid 3-beat flash volley (0.16s each) firing single punch words 'CREATE.' (daylight) -> 'SYNC.' (obsidian inverted) -> 'SHIP.' (vermilion #FF4D2E flash!) with hard directional wipe curtains.
- Beat 5 (1.92s-2.40s): Frosted-daylight split architectural card slam: obsidian badge '10X' paired beside stacked 'FASTER PIPELINES' with sweeping diagonal glass highlight.
- Beat 6 (2.40s-2.88s): Inverted obsidian frame displaying wide kinetic 'DESIGNED FOR VELOCITY' flanked by horizontal motion-blur echo ghosts and kinetic speed bars.
- Beat 7 (2.88s-3.36s): Frosted-daylight radial zoom frame featuring concentric translucent rings around crisp metric '0.4MS' and 'PRECISION ENGINE' micro-tag.
- Beats 8-10 (3.36s-4.80s): Climax reveal — quick 2-frame white/cobalt strobe snapping into frosted-daylight hero lockup featuring luminous cobalt-to-sky frosted aura behind massive [BRAND] wordmark, animated kinetic underline bar, and glowing pill badge [FINALE_CTA], ending with a crisp zoom punch seamlessly back to Beat 1.
- Respect prefers-reduced-motion by pausing auto-playback on Beat 1 (t=0.0s) while keeping Play/Pause, scrubbing, customization, and exports fully functional.

## Imagery
100% procedural Canvas 2D kinetic typography, Swiss registration crosshairs, frosted translucent glass cards, radial burst lines, polarity inversion flash frames, and directional motion-blur echo trails. Zero external image assets.

## Tone
Razor-sharp Swiss keynote cinematography: stark daylight porcelain against obsidian black inversions, punchy cobalt and vermilion signal flashes, crisp geometric registration marks, relentless rhythmic discipline.

---
— Prompt by VibeFather · https://vibefather.ai/t/flash-cut-typography-sizzle-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
