---
name: "Mobile Sleep Snore Cycle Alarm App"
rounded: "full"
colors:
  midnight_indigo_void: "#070913"
  frosted_nocturne_glass: "#111629"
  deep_sleep_well: "#192038"
  twilight_periwinkle: "#818CF8"
  dawn_sunrise_amber: "#FBBF24"
  restorative_deep_teal: "#2DD4BF"
  coral_snore_pulse: "#FB7185"
  moonlit_ivory_ink: "#F1F5FD"
  dusk_mist_ink: "#94A3C4"
  glass_rim_hairline: "#283354"
typography:
  display_titles_sleep_insights: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_copy_mixer_controls: { family: "Inter", weights: [400, 500, 600] }
  clock_numerals_cycles_decibel_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Calm nocturnal mobile spacing on <=640px with 16px horizontal padding, 14px vertical glass-card spacing, >=44px touch targets, and a 68px frosted bottom tab bar. On desktop (>640px), centered two-column nocturnal glass studio showcase (max-w-1160px, 48px gap) pairing the 396px x 812px framed mobile viewport and 420px scenario deck cleanly within 1440x900."
radius: "Soft luminous glass geometry: 24px for circular dial stage and glass hero cards, 16px for mixer channels and hypnogram panels, 9999px for cycle pills and slider thumbs, and 36px for the unbranded desktop showcase viewport."
---

# Mobile Sleep Snore Cycle Alarm App — Design System

## Overview
A mobile-first smart sleep cycle alarm, sunrise wake window, multi-channel Web Audio ambient soundscape mixer, and snore-stage hypnogram app for [BRAND]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a calm native mobile app with zero outer bezel and zero horizontal overflow; on desktop (>640px) it presents a translucent dark-glass architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: Light sleepers, wellness enthusiasts, and consumer health product teams seeking a serene circadian alarm dial, zero-dependency Web Audio sleep sound mixer, and clear nightly sleep-stage and snore telemetry.
- Tone: Serene, nocturnal, translucent, reassuring, and instrument-precise—like a quiet bedside glass timepiece glowing softly in a dim bedroom.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Indigo Void** `#070913` — Primary mobile app canvas and nocturnal studio backdrop
- **Frosted Nocturne Glass** `#111629` — Translucent glass cards, dial housing, bottom sheets, and desktop showcase panel
- **Deep Sleep Well** `#192038` — Slider tracks, inactive pills, and recessed hypnogram chart bands
- **Twilight Periwinkle** `#818CF8` — Sleep duration arc gradient, REM highlights, and active tab focus
- **Dawn Sunrise Amber** `#FBBF24` — Sunrise wake-window arc segment, wake handle glow, and dawn preview sweep
- **Restorative Deep Teal** `#2DD4BF` — Deep sleep stage bars, sleep efficiency ring, and breathing pacer aura
- **Coral Snore Pulse** `#FB7185` — Acoustic snore-event pins on the hypnogram and decibel peak badges
- **Moonlit Ivory Ink** `#F1F5FD` — High-contrast circadian clock numerals, headings, and primary labels
- **Dusk Mist Ink** `#94A3C4` — Secondary descriptions, cycle subtitles, and dB telemetry captions
- **Glass Rim Hairline** `#283354` — Crisp 1px luminous frosted-glass card borders and architectural viewport rim

## Typography
- **Display Titles & Sleep Insights** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Mixer Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Clock Numerals, Cycles & Decibel Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Calm nocturnal mobile spacing on <=640px with 16px horizontal padding, 14px vertical glass-card spacing, >=44px touch targets, and a 68px frosted bottom tab bar. On desktop (>640px), centered two-column nocturnal glass studio showcase (max-w-1160px, 48px gap) pairing the 396px x 812px framed mobile viewport and 420px scenario deck cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn visuals with zero external requests: interactive 24-hour SVG circular bedtime/wake-window arc slider with 90-minute cycle tick marks, live HTML5 Canvas acoustic soundscape aurora visualizer, 4-stage SVG sleep hypnogram chart with acoustic snore-event pins and waveform bars, animated 4-7-8 breathing pacer SVG ring, and Lucide icons.

## Shapes
- Border radius: Soft luminous glass geometry: 24px for circular dial stage and glass hero cards, 16px for mixer channels and hypnogram panels, 9999px for cycle pills and slider thumbs, and 36px for the unbranded desktop showcase viewport. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Desktop Scenario Showcase (CSS breakpoint switch at 640px (`sm:`). Mobile renders full-bleed flex-col shell (`h-[100dvh] w-full overflow-hidden`). Desktop centers the two-column showcase (`min-h-screen flex items-center justify-center px-8 py-5 gap-12`) cleanly inside 1440x900.)
- Nocturnal Glass Top Bar & Audio Status Strip (54px sticky translucent frosted header (`bg-[#111629]/80 backdrop-blur-md`) with 1px #283354 bottom border.)
- Alarm Tab — Interactive Circular Bedtime & Wake-Window Arc Dial (Centered radial SVG dial inside a translucent glass card (`rounded-[24px]`), compact 3-column cycle preset strip, glass settings rows, and split primary/secondary 48px action buttons.)
- Sounds Tab — Multi-Channel Web Audio Ambient Mixer & Canvas Wave (Full-width rounded-2xl Canvas wave header, horizontal preset pills, and 4 stacked glass channel fader cards with >=44px tap targets.)
- Sleep Tab — Sleep-Stage Hypnogram & Acoustic Snore Event Inspector (Segmented relative-night switcher, 2x2 glass telemetry grid, interactive SVG hypnogram card with touch/click event pins, and dynamic snore/stage detail card below.)
- Wind Down Tab — 4-7-8 Breathing Pacer, Ritual Checklist & Persistent Tab Bar (Centered breathing ring glass card, compact warmth dimmer strip, checklist rows with tactile emerald check pills, and fixed 68px frosted bottom tab bar.)

## Do's and Don'ts
- Don't: No backend, external APIs, external audio files (.mp3/.wav), external images, stock photos, or CDN font links; all visuals and soundscapes must be 100% code-drawn and Web Audio synthesized locally.
- Don't: No calendar dates, month names, or years anywhere in sleep history tabs, snore logs, alarm headers, or footers; use only relative labels like 'Last Night' or '2 Nights Ago'.
- Don't: No real sleep-tracking brands, real wearable brand names, or recognizable commercial smartphone hardware bezels/notches on the desktop showcase frame.
- Don't: Never render the desktop showcase frame or scenario panel on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production output (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on load; pre-populate the circular arc dial, default ambient sound mix levels, three relative nights of hypnogram & snore data, and bedtime checklist immediately.
- Don't: Never start Web Audio automatically on page load before a user gesture, and always expose a visible Mute/Unmute toggle.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; respect prefers-reduced-motion cleanly.
- Don't: No mention of VibeFather inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- Real-time 60fps pointer/touch drag response on the 24-hour SVG sleep-schedule arc handles with subtle 15-minute magnetic snapping
- Continuous HTML5 Canvas multi-band ambient aurora wave reacting directly to active Web Audio mixer channel gains (paused gracefully under prefers-reduced-motion)
- Warm 1.8s sunrise horizon radial luminance expansion inside the mobile viewport during Gentle Alarm Preview
- Smooth 4-7-8 breathing aura expansion and contraction ring inside the Wind Down tab

## Imagery
100% original code-drawn visuals with zero external requests: interactive 24-hour SVG circular bedtime/wake-window arc slider with 90-minute cycle tick marks, live HTML5 Canvas acoustic soundscape aurora visualizer, 4-stage SVG sleep hypnogram chart with acoustic snore-event pins and waveform bars, animated 4-7-8 breathing pacer SVG ring, and Lucide icons.

## Tone
Serene, nocturnal, translucent, reassuring, and instrument-precise—like a quiet bedside glass timepiece glowing softly in a dim bedroom.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-sleep-snore-cycle-alarm-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
