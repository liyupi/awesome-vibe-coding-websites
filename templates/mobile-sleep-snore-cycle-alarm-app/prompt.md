# Mobile Sleep Snore Cycle Alarm App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first smart sleep cycle alarm, sunrise wake window, multi-channel Web Audio ambient soundscape mixer, and snore-stage hypnogram app for [BRAND]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a calm native mobile app with zero outer bezel and zero horizontal overflow; on desktop (>640px) it presents a translucent dark-glass architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: Light sleepers, wellness enthusiasts, and consumer health product teams seeking a serene circadian alarm dial, zero-dependency Web Audio sleep sound mixer, and clear nightly sleep-stage and snore telemetry.
- Goal: Let users drag a 24-hour circular sleep-schedule arc to target full 90-minute cycles, mix synthesized rain/brown-noise/fireplace/chime soundscapes via Web Audio, inspect an interactive sleep-stage hypnogram with snore acoustic pins, and preview a glowing sunrise alarm with full localStorage persistence.
- Tone: Serene, nocturnal, translucent, reassuring, and instrument-precise—like a quiet bedside glass timepiece glowing softly in a dim bedroom.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so every static asset resolves via relative paths without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all brand strings, cycle presets, ambient mixer channel metadata, three relative-night sleep hypnogram datasets with snore decibel markers, and bedtime ritual checklist items inside src/content.ts keyed by section.
  - Build a pure Web Audio API synthesizer engine (src/audioEngine.ts) generating real-time Soft Rain (filtered noise + slow LFO), Deep Brown Noise (low-pass Brownian buffer), Hearth Fireplace (warm rumble + subtle crackle impulses), Alpine Wind Chimes (gentle pentatonic sines), and an ascending Sunrise Marimba preview chime—zero external audio files, initialized strictly after user gesture with a master mute/unmute toggle.
  - Persist bedtime/wake minutes, wake-window width, selected alarm tone, snore-guard toggle, ambient channel volumes, fade-out timer, selected night view, and bedtime ritual checks in localStorage under a namespace derived from [BRAND], with a Reset Demo button on desktop.
  - Respect prefers-reduced-motion across breathing rings, canvas harmonic waves, and sunrise horizon animations.

## Variables
- [BRAND] — Sleep app brand name (default: "DuskRest"). Fictional smart sleep cycle and ambient alarm brand name.
- [DEFAULT_BEDTIME] — Default target bedtime (default: "23:15"). 24-hour default bedtime shown on the circular arc slider.
- [DEFAULT_WAKE] — Default target wake time (default: "06:45"). 24-hour default wake time shown on the circular arc slider.
- [WAKE_WINDOW] — Smart sunrise wake window (default: "30-Min Sunrise Window"). Default gentle wake window label shown beneath the dial.
- [SIGNATURE_MIX] — Featured soundscape preset (default: "Midnight Rain & Cedar"). Default ambient soundscape blend highlighted in the Sounds mixer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-sleep-snore-cycle-alarm-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-sleep-snore-cycle-alarm-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-sleep-snore-cycle-alarm-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
