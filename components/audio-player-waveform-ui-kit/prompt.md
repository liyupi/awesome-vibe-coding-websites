# Audio Player & Waveform UI Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a deeply satisfying **8-Widget Interactive Audio Player & Waveform UI Library** for '[STUDIO_NAME]' featuring live playable Web Audio tracks for '[EPISODE_TITLE]' by '[HOST_NAME]'. Top studio bar provides Theme Switcher (`Braun Warm Light` / `Studio Dark OLED`), Accent LED Color (`Amber / Emerald / Cyan / Vermilion`), Master Volume slider, and Global Play/Stop button. Every single one of the **8 audio UI components** is wired to a shared procedural Web Audio ambient/groove/podcast synthesizer (100% self-contained, zero MP3 downloads, smooth fade-in/out on play/pause!) and renders crisp 60fps HTML5 Canvas visualizations: (1) **Scrubbable Multi-Bar Waveform Player** (click/drag anywhere on 96 animated amplitude bars with timestamp tooltip); (2) **Floating Dock Mini Transport Pill** (album art disc, play/pause morph, compact progress ring); (3) **Podcast Chapter & Speed Player** (`0.75x / 1x / 1.25x / 1.5x / 2x` pill + clickable chapter markers on timeline); (4) **5-Channel Ambient Focus Mixer** (Rain, Warm Tape, Vinyl Crackle, Soft Pad, Sub Pulse individual vertical faders wired to real procedural noise/oscillators); (5) **Live 64-Band FFT Frequency Spectrogram** (real `AnalyserNode` animated bars + peak-hold caps); (6) **Voice Note Waveform Capture Widget** (simulated live mic wave generator + playback scrub); (7) **Tactile Tape Speed & Pitch Scrub Wheel** (rotary dial modulating tempo/pitch live); (8) **Synced Lyric/Transcript Audio Card** (clicking any sentence jumps the playhead and highlights active words). Each widget includes `Inspect & Copy TSX` with clean React/Tailwind source and AI prompt.

- Audience: Podcasters, music-tech startups, AI audio apps, and creative frontend developers.
- Goal: Deliver 8 studio-grade interactive audio player components with live synthesized Web Audio and clean copyable React/Canvas code.
- Tone: Precision studio audio hardware meets crisp modern web UI: Dieter Rams restraint, crisp LED indicators, buttery waveform scrubbing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/audio/ (synthEngine.ts procedural Web Audio chord/arpeggio + 5-channel ambient noise/pad mixer + AnalyserNode frequency buffer), src/components/players/ (8 dedicated interactive audio widgets with responsive Canvas DPI scaling), src/data/ (playerSnippets.ts TSX & prompt exports), and src/components/ (AudioStudioHeader.tsx, CodeModal.tsx).
  - Render rich deterministic static waveform previews immediately on load so screenshots look sculpted and vivid before play is pressed, then animate fluidly on play.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Audio kit brand (default: "WaveKit"). Invented audio UI library name
- [EPISODE_TITLE] — Demo audio title (default: "Craft of Tactile Soundscapes"). Displayed inside podcast and waveform players
- [HOST_NAME] — Demo creator name (default: "Clara Chen"). Artist or podcast host name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/audio-player-waveform-ui-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/audio-player-waveform-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/audio-player-waveform-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
