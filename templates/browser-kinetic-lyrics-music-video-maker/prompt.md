# Kinetic Lyrics Music Video Maker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-backend, browser-native 60fps kinetic typography lyric music-video and audio-reactive visualizer studio ([BRAND]) featuring 3 built-in lush procedural Web Audio API musical tracks, local MP3/WAV upload through real-time FFT analysis, 5 filmic kinetic lyric choreography engines, an interactive timestamped LRC cue editor with Tap-to-Stamp sync, 16:9 / 9:16 / 1:1 stage switching, and local 60fps MediaRecorder WebM video plus 2x PNG cover export.

- Audience: Independent musicians, electronic beatmakers, motion designers, audio storytellers, and visual directors producing lyric videos and animated audio teasers directly in the browser.
- Goal: Open directly into an unmistakable, visually alive cinema lyric canvas where visitors can audition synthesized or uploaded audio, switch among 5 dramatic kinetic typography styles, fine-tune lyric timing on a live waveform timeline, and export 60fps WebM video or 2x PNG artwork locally.
- Tone: Cinematic dark editorial mastering console: anamorphic studio discipline, sculptural kinetic typography, vermilion and cyan filmic lighting, tactile hardware transport precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all self-hosted fonts and compiled bundles load via relative paths with no source maps.
  - Import @fontsource/syne/600.css, 700.css, 800.css, @fontsource/cormorant-garamond/500.css, 600.css, 700.css, 600-italic.css, @fontsource/space-grotesk/400.css, 500.css, 600.css, 700.css, and @fontsource/jetbrains-mono/400.css, 500.css, 600.css directly in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display -> 'Syne', serif -> 'Cormorant Garamond', sans -> 'Space Grotesk', mono -> 'JetBrains Mono'.
  - Centralize all UI copy, default artist/track variables, the 3 procedural Web Audio track definitions (tempo, key, chord progressions, basslines, arpeggios, and 10 original fictional timestamped lyric cues each), 5 kinetic style metadata configs, and 5 cinema color-grade LUT presets in one clean src/content.ts file.
  - Implement a procedural Web Audio multi-stem synthesizer and local MP3/WAV decoder in src/audio/audioEngine.ts routing both built-in tracks and user-uploaded audio files through a master DynamicsCompressorNode, a real-time AnalyserNode (fftSize 512 extracting normalized bass, mid, treble, rms, and 64-bin spectrum), and a MediaStreamAudioDestinationNode for synchronized WebM recording.
  - Implement an autonomous silent preview beat-envelope fallback in the 60fps requestAnimationFrame render loop whenever audio is paused or awaiting first user gesture so the hero stage opens visually alive with active kinetic lyrics, glowing bass particles, and gentle harmonic motion on frame one while remaining 100% deterministic when scrubbed.
  - Implement all 5 filmic kinetic typography renderers in src/canvas/renderLyricFrame.ts with responsive composition math for 16:9, 9:16, and 1:1 canvases, awaiting document.fonts.ready before painting and supporting crisp 2x PNG cover export.
  - Implement local 60fps WebM video capture in src/utils/recorder.ts combining canvas.captureStream(60) and audioEngine.getMediaStream() into MediaRecorder with graceful mime-type negotiation (video/webm;codecs=vp9,opus -> vp8,opus -> video/webm), live elapsed timer, and automatic Blob download.
  - Persist edited lyrics, track selection, active kinetic style, and visual sliders to localStorage with a clean Reset Studio action.

## Variables
- [BRAND] — Studio application name (default: "LyricStage 60"). Fictional name of the browser kinetic lyric music-video studio shown in the header and footer.
- [DEFAULT_ARTIST] — Default fictional artist alias (default: "Sora Valen"). Fictional musician or producer alias displayed on the initial track and video credit bug.
- [DEFAULT_TRACK] — Default featured track title (default: "Midnight Overpass"). Original fictional song title for the default built-in synthwave track.
- [DEFAULT_LABEL] — Default fictional imprint or studio tag (default: "SIGNAL ARC STUDIO"). Short uppercase fictional imprint label displayed on cinema title bugs.
- [TAGLINE_BADGE] — Compact header badge text (default: "60FPS LYRIC STUDIO"). Concise monospace capability badge next to the brand mark.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-lyrics-music-video-maker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-kinetic-lyrics-music-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-kinetic-lyrics-music-video-maker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
