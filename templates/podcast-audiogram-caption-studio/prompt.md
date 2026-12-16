# Podcast Audiogram Caption Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a studio-grade, deeply usable Podcast Audiogram Caption Studio for [STUDIO_NAME], preloaded with '[EPISODE_LABEL]' featuring '[SPEAKER_NAME]' ('[WAVE_MODES]'). Styled like a tactile modern broadcast desk (`#111216` matte console charcoal, `#1B1D24` modular decks, warm amber-terracotta `#F97316` acoustic meter accents, crisp ivory typography): (1) **Dual Audio Source Engine (Zero External Dependencies!)** — preloaded with 4 rich, expressive 16-second procedural Web Audio studio clips (warm resonant vocal-cadence formant pulses layered over subtle studio jazz/lo-fi Rhodes beds so the live `AnalyserNode` FFT spectrum pulses organically like a real human podcast voice!) PLUS a genuine drag-and-drop **Import Local Audio (`.mp3 / .wav / .ogg`)** button decoded via `AudioContext.decodeAudioData` with visual clip trim start/end handles; (2) **6 Real-Time FFT Reactive Canvas2D Waveform Visualizers** (`Studio Mirrored Bars`, `Orbital Radial Halo`, `Liquid Ribbon Wave`, `Analog VU Spectrum`, `Minimalist Dot Matrix`, `Dual Oscilloscope`) driven by live frequency bins during playback (and realistic harmonic envelope preview while scrubbed/paused so the stage is NEVER flat!); (3) **Word-by-Word Synchronized Karaoke Kinetic Captions** — renders punchy multi-word caption lines timed cleanly to the 16s clip with active-word highlighting across 4 styles (`Spring Scale Pop`, `Marker Highlighter Sweep`, `Luminous Glow Focus`, `Editorial Bold Underline`), customizable font, size, color, and vertical placement; (4) **Editable Timed Transcript & Show Metadata** — edit show title, episode number, speaker name, procedural geometric podcast cover artwork motif (`Vinyl Concentric`, `Swiss Soundwave`, `Bauhaus Arch`, `Gradient Prism`), and edit/add/retime every caption phrase live; (5) **5 Broadcast Aesthetics & 3 Social Aspect Ratios** — themes (`Obsidian Broadcast`, `Warm Archival Paper`, `Cobalt Midnight`, `Matcha Editorial`, `Crimson Studio`) reflowing seamlessly across `9:16 Reels/TikTok`, `1:1 Square Feed`, and `16:9 YouTube`; and (6) **Genuine Offline WebM Video (with Audio!) + 2x Cover PNG Export** — `canvas.captureStream(60)` mixed with Web Audio `MediaStreamDestination` into `MediaRecorder` `.webm` with live progress, plus 2x Episode Card `.png` and `.srt` subtitle export!

- Audience: Podcasters, solo founders, newsletter writers, social media managers, and audio producers.
- Goal: Provide an instant, broadcast-polished audiogram video maker where creators preview reactive waveforms & karaoke captions on load, paste their own script or drop an audio clip, and export a real WebM social clip in one click.
- Tone: Warm broadcast studio craft: tactile acoustic precision, editorial typography, crisp social-ready framing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/instrument-serif (400), @fontsource/plus-jakarta-sans (400, 500, 600, 700, 800), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/audio/ (demoVoiceAudio.ts offline AudioBuffer procedural vocal-formant + warm lo-fi bed synthesizer so both playback AND scrub waveform peaks work identically to uploaded MP3s!, audioEngine.ts Web Audio AudioBufferSourceNode + AnalyserNode FFT + MediaStreamDestination + local file decodeAudioData), src/canvas/ (waveVisualizers.ts all 6 FFT reactive visualizers, captionEngine.ts word-by-word karaoke timing & 4 kinetic animations, coverArt.ts procedural crisp podcast album-art emblems, audiogramRenderer.ts 60fps high-DPI multi-aspect canvas composer), src/presets/ (episodes.ts 4 complete 16s podcast clips with realistic timed word transcripts), src/exporters/ (webmExporter.ts + srtExporter.ts), and src/components/ (TopBar.tsx, AudiogramStage.tsx, TranscriptPanel.tsx, StyleDrawer.tsx, WaveTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed at t=5.6s right on a high-impact highlighted karaoke phrase with a rich, luminous mirrored FFT waveform blooming across the canvas and crisp episode cover artwork so the first screenshot looks immediately broadcast-ready!
  - Verify all 6 visualizers, all 4 caption animations, all 5 themes, 9:16/1:1/16:9 reflow, transcript editing, Play/Scrub transport, .srt export, and Export WebM modal across 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "WaveCast"). Invented audiogram tool name
- [EPISODE_LABEL] — Default episode title (default: "Signal & Craft · Ep. 42"). Show and episode number (no dates)
- [SPEAKER_NAME] — Default guest speaker (default: "Elena Rostova · Sound Designer"). Speaker attribution line
- [WAVE_MODES] — Visualizer capabilities (default: "6 FFT Visualizers · Word Sync"). Feature badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/podcast-audiogram-caption-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/podcast-audiogram-caption-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/podcast-audiogram-caption-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
