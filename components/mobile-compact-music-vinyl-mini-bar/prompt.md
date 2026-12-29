# Mobile Compact Music Vinyl Mini Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone Mobile Floating Mini-Player Bar that expands and collapses smoothly via spring choreography into a Full Cover Art Vinyl Audio Sheet on a zero-chrome obsidian studio stage (#090A0E). Crafted for [BRAND], the dark-glass component showcases a spinning procedural SVG vinyl record with geometric label art, live stereo visualizer bars driven by a pure Web Audio API synthesized ambient beat loop, a pointer-scrubbable progress rail, and fluid morph transitions between compact mini-bar and full cover sheet.

- Audience: Design engineers, creative frontend developers, and mobile app teams building high-craft audio players, persistent bottom mini-bars, and Web Audio soundscape widgets.
- Goal: Provide a self-contained, zero-external-media React and TypeScript morphing vinyl audio player with real synthesized Web Audio playback, live frequency visualization, scrubbable seek rail, and a corner Controls and Code inspector.
- Tone: Atmospheric, tactile, hardware-inspired dark glass audio precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all assets resolve relatively in static hosting with zero source maps.
  - Import '@fontsource-variable/plus-jakarta-sans' and '@fontsource-variable/jetbrains-mono' in src/main.tsx and map them in tailwind.config.ts as sans and mono font families.
  - Build a zero-dependency Web Audio API ambient loop synthesizer in src/lib/ambientSynth.ts that lazily boots AudioContext on user gesture, schedules a warm low-pass filtered ambient chord pad plus soft rhythmic pulse unique to each of the 3 tracks, supports live volume/mute and optional gentle vinyl warmth texture, and exposes an AnalyserNode for real-time stereo visualizer bar heights.
  - Render the procedural vinyl platter in src/components/ProceduralVinyl.tsx using pure SVG concentric micro-grooves, stationary specular sheen overlays, track-specific geometric center label art, and a subtle articulated tonearm indicator.
  - Centralize the 3 fictional tracks (titles, artists, durations, accent hexes, and synth chord voicings) plus default copy in src/content.ts with zero dates or years.

## Variables
- [BRAND] — Fictional audio label or player name (default: "Velvet Signal"). Short invented music label or player name; never use real streaming services.
- [TRACK_TITLE] — Default featured track title (default: "Nocturne Pulse"). Concise invented ambient or electronic track title.
- [ARTIST] — Default fictional artist name (default: "Sora Lind"). Invented musician or producer name.
- [AUDIO_SPEC] — Audio quality technical badge (default: "24-BIT · 96 kHz"). Short audio fidelity indicator with zero dates or years.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-compact-music-vinyl-mini-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-compact-music-vinyl-mini-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-compact-music-vinyl-mini-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
