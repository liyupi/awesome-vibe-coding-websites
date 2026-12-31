---
name: "Smart Sleep Soundscape Alarm App"
rounded: "full"
colors:
  deep_midnight_sky: "#060A14"
  smoked_observatory_glass: "#111A2E"
  elevated_nocturne_surface: "#192642"
  dawn_amber_glow: "#F5A547"
  moonlit_cyan_mist: "#5EEAD4"
  twilight_periwinkle: "#818CF8"
  horizon_coral: "#FB7185"
  starlight_mist: "#F1F5F9"
  lunar_slate: "#94A3B8"
typography:
  editorial_display_dream_titles: { family: "Instrument Serif", weights: [400] }
  primary_ui_headings: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  time_readouts_decibels_sleep_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px base rhythm. Mobile content padding 16px horizontal with 96px bottom clearance for the fixed glass tab bar; desktop workspace padding 28px–36px inside a max-w-[1440px] fluid container with 20px–24px card gaps and generous 20px–24px internal glass card padding."
radius: "24px (rounded-3xl) for primary glass workspace cards and mobile bottom sheets, 16px (rounded-2xl) for individual acoustic channel tiles and dream cards, and 9999px (rounded-full) for preset pills, master play orb, and circular arc handles."
---

# Smart Sleep Soundscape Alarm App — Design System

## Overview
Build [BRAND], a tactile dark-glass responsive mobile web application for procedural sleep soundscape mixing, circular 24-hour sleep-cycle alarm scheduling, gradual dawn sunrise light simulation, dream journaling, and 7-night sleep-stage insights. The viewport itself is the live application across mobile, tablet, and desktop breakpoints—never wrapped in a fake smartphone bezel. All soundscapes and alarm chimes are synthesized 100% locally via the Web Audio API with zero external audio files, and all presets, alarm settings, dream entries, and check-ins persist in localStorage.

- Audience: Light sleepers, remote workers, frequent travelers, and wellness-minded individuals seeking a calm, distraction-free nocturnal audio and dawn-wake companion that works offline in any modern mobile or desktop browser.
- Tone: Serene, tactile, nocturnal, unhurried, and softly luminous—like a finely machined bedside acoustic instrument glowing gently in a dark room.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Midnight Sky** `#060A14` — Primary full-viewport background canvas with radial zenith navy-indigo depth (#0D172E at top center)
- **Smoked Observatory Glass** `#111A2E` — Translucent glass cards (rgba(17, 26, 46, 0.62) with 22px backdrop blur) and frosted hairline borders (rgba(165, 200, 255, 0.14))
- **Elevated Nocturne Surface** `#192642` — Active fader tracks, floating modal sheets, selected nav pills, and interactive hover surfaces
- **Dawn Amber Glow** `#F5A547` — Primary warm hero luminance accent for wake handle, active sleep arc sunrise segment, dawn screen glow, and primary play/wake aura
- **Moonlit Cyan Mist** `#5EEAD4` — Primary cool hero acoustic accent for real-time audio spectrum waves, active channel level indicators, deep sleep curves, and lucid tags
- **Twilight Periwinkle** `#818CF8` — Bedtime moon handle, REM sleep stage ribbons, and soft radial atmospheric glow in the hero stage
- **Horizon Coral** `#FB7185` — Hearth Crackle channel indicator, sunrise transition midpoint gradient, and gentle warmth highlights
- **Starlight Mist** `#F1F5F9` — Primary high-contrast text (WCAG AAA on dark glass surfaces)
- **Lunar Slate** `#94A3B8` — Secondary labels, quiet helper copy, and inactive icon strokes (WCAG AA compliant)

## Typography
- **Editorial Display & Dream Titles** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Primary UI & Headings** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Time Readouts, Decibels & Sleep Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 4px base rhythm. Mobile content padding 16px horizontal with 96px bottom clearance for the fixed glass tab bar; desktop workspace padding 28px–36px inside a max-w-[1440px] fluid container with 20px–24px card gaps and generous 20px–24px internal glass card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn atmospheric visuals: luminous layered Canvas acoustic wave aurora, precision vector SVG circular 24-hour sleep dial with radial glow filters, interactive SVG hypnogram and 7-night sparkline charts, custom geometric crescent-wave brand emblem, and crisp Lucide iconography. Zero external raster photos or CDN media.

## Shapes
- Border radius: 24px (rounded-3xl) for primary glass workspace cards and mobile bottom sheets, 16px (rounded-2xl) for individual acoustic channel tiles and dream cards, and 9999px (rounded-full) for preset pills, master play orb, and circular arc handles. (token: `full`)

## Components
- Adaptive Responsive App Shell (Mobile Top Bar + Bottom Tab Bar / Desktop Left Rail) (Full viewport flex layout (min-h-dvh w-full bg-[#060A14] with layered midnight indigo/amber/cyan ambient radial lighting). Mobile uses vertical scrolling main canvas with pb-24 above the fixed bottom nav; desktop uses fixed-width left glass rail + scrollable fluid multi-column main workspace with zero horizontal overflow at 390px and 1440px.)
- Hero Acoustic Soundscape Stage & Live Visualizer (On desktop (>=1200px), sits at the top of the primary 7-column left stage of a balanced 12-column split studio grid (right 5 columns hold the compact Tonight's Sleep Arc widget and Saved Mix Presets stack so the hero fold feels rich and complete). On mobile (<768px), renders full-width with compact vertical rhythm so both the live visualizer stage and the first row of soundscape faders appear within the first screen.)
- 6-Channel Procedural Web Audio Mixer Deck (Responsive grid: 1 column on narrow mobile (<480px) with compact horizontal fader rows, 2 columns on tablet and desktop left stage (grid-cols-1 sm:grid-cols-2 gap-3.5). Every fader thumb and toggle meets >=44px touch ergonomics.)
- Curated & Custom Saved Mix Presets + Save Mix Sheet (Right column companion panel on desktop alongside a compact interactive 'Tonight's Sleep Window' summary card (showing 23:15 → 06:45, 7h 30m, 5 REM cycles, alarm armed toggle, and 'Adjust Arc' link to #/alarm plus 'Test Dawn Screen' button). Compact scrollable strip above or below the mixer on mobile.)
- Full-Viewport Gradual Dawn Sunrise Light Screen (Global Overlay Mode) (Fixed full-viewport overlay (fixed inset-0 z-50) with centered sun horizon artwork, floating glass control dock pinned cleanly near the bottom with safe-area clearance.)
- Interactive 24-Hour Circular Sleep-Cycle Arc Dial (Split two-column studio on desktop (left 6 columns house the circular arc dial card with top Bedtime/Wake readout capsules and quick cycle pills; right 6 columns hold the Smart Dawn & Chime Configuration deck). Stacked single-column flow on mobile with touch-none on the SVG drag ring so touch dragging never fights vertical page scroll.)

## Do's and Don'ts
- Don't: Never wrap the app in a fake smartphone bezel, device mockup frame, notch, or phone shell container; the browser viewport itself must be the native responsive app at every breakpoint.
- Don't: Never include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar dates anywhere in the UI, sample dream logs, sleep history charts, or footer; use only relative labels (Last Night, 2 Nights Ago) and weekday labels (Mon–Sun).
- Don't: Never load audio files, fonts, icons, or scripts from any external CDN; all 6 soundscape channels and 4 wake chimes must be synthesized locally using the Web Audio API.
- Don't: Never start Web Audio automatically before a user gesture; initialize and resume AudioContext cleanly on the first click/tap/fader interaction while keeping the idle visual stage gracefully animated on initial page load.
- Don't: Never use real sleep, meditation, or wellness app brand names, trademarks, logos, or stock photographs.
- Don't: Never build with backend APIs, authentication walls, external fetches, or source maps in dist/.
- Don't: Never cause horizontal scrolling at 390x844 mobile or 1440x900 desktop, and never hide sections behind opacity-0 / clip-path IntersectionObserver traps.
- Don't: Never omit prefers-reduced-motion fallbacks or touch-none handling on the draggable circular sleep arc dial.
- Don't: Never mention VibeFather inside the app UI except the optional [CREDIT] footer attribution.

## Motion
- Physical spring-like transitions (cubic-bezier(0.22, 1, 0.36, 1), 280ms–420ms) for tab active indicator glides, bottom sheet entrances, and glass card press detents (active:scale-[0.985]).
- Continuous 60fps HTML Canvas ambient acoustic ribbon visualizer inside the Soundscapes hero that breathes gently in standby and responds immediately to real Web Audio AnalyserNode frequency energy when playing.
- Smooth circular pointer-capture rotation on the 24-hour sleep arc handles with live luminous glow bloom shifting between Twilight Periwinkle and Dawn Amber as the window expands.
- Multi-stop dawn luminance interpolation across the full viewport during the Dawn Sunrise Light simulation, with crisp instant-state fallbacks under prefers-reduced-motion: reduce.

## Imagery
100% code-drawn atmospheric visuals: luminous layered Canvas acoustic wave aurora, precision vector SVG circular 24-hour sleep dial with radial glow filters, interactive SVG hypnogram and 7-night sparkline charts, custom geometric crescent-wave brand emblem, and crisp Lucide iconography. Zero external raster photos or CDN media.

## Tone
Serene, tactile, nocturnal, unhurried, and softly luminous—like a finely machined bedside acoustic instrument glowing gently in a dark room.

---
— Prompt by VibeFather · https://vibefather.ai/t/smart-sleep-soundscape-alarm-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
