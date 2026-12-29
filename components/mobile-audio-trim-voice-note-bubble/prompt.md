# Mobile Audio Trim Voice Note Bubble

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Chat Voice-Note Waveform Player & Audio Trim Bubble component for [BRAND] centered on a bright frosted-daylight studio canvas (#F5F7FA). Inside a crisp translucent glass chat bubble with zero fake phone bezel and zero outer page chrome, it features interactive click-and-drag 44-bar waveform scrubbing, optional draggable In/Out clip trim handles, a morphing spring Play/Pause button, a 1x / 1.5x / 2x playback speed cycle pill, a gesture-unlocked Web Audio gentle voice-cadence tone preview modulated by bar amplitude, a synchronized phrase transcript peek, and a live elapsed/total duration timer.

- Audience: Mobile product designers, messaging and workspace frontend engineers, and design-system architects crafting tactile voice-note players, waveform scrubbers, and audio trim bubbles.
- Goal: Present one singular, museum-grade standalone frosted-daylight glass mobile voice-note waveform player bubble centered on a pure #F5F7FA stage, opening directly in its signature active state with illuminated waveform progress, live duration timer, smooth scrubbing, speed cycling, optional clip trim handles, Web Audio tone synthesis, and instant TSX/CSS code export.
- Tone: Frosted daylight glass, calm workspace clarity, tactile audio instrument precision, quiet and inviting.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults ([BRAND], [SENDER_NAME], [CHANNEL_LABEL], [NOTE_CAPTION], [ACCENT_HEX]), three authentic voice-note presets (each with 44 deterministic speech-cadence bar heights between 0.14 and 1.0, totalDurationSec, defaultStartProgress, and 4–5 time-synced transcript phrase segments), bubble visual styles (Frosted Incoming, Cobalt Sent, Calm Minimal), daylight accent swatches, playback speed options ([1, 1.5, 2]), and copyable TSX/CSS snippets inside src/content.ts.
  - Build a clean procedural Web Audio API synthesizer inside src/lib/sound.ts that unlocks strictly on user gesture: synthesizes a soft, warm voice-cadence harmonic tone envelope (gentle low-pass filtered triangle/sine formant pulses modulated dynamically by the active waveform bar amplitude and playback rate) whenever playing and unmuted, plus subtle micro-ticks when scrubbing across bars, dragging trim handles, or cycling speed.
  - Organize modular components cleanly: src/components/VoiceNoteBubble.tsx (frosted glass bubble shell, geometric monogram avatar, sender/channel header, Trim toggle pill, morphing Play/Pause button, 1x/1.5x/2x speed cycle pill, live elapsed/total tabular duration timer, audio tone mute pill, and collapsible synchronized transcript preview), src/components/WaveformScrubber.tsx (interactive 44-bar pointer-capture click/drag scrubber with floating scrub timestamp tooltip, active bar spring pulse, and draggable In/Out audio trim brackets clamping active playback cleanly), and src/components/StageControls.tsx (floating fixed bottom-4 right-4 Controls & Code pill with mandatory data-vf-stage-chrome).

## Variables
- [BRAND] — Fictional workspace chat brand name (default: "Alder Note"). Invented calm-workspace messaging app name subtly reflected in the bubble metadata.
- [SENDER_NAME] — Fictional voice-note speaker name (default: "Nora Chen"). Invented teammate name displayed beside the geometric monogram avatar.
- [CHANNEL_LABEL] — Workspace channel or note label (default: "Product Design · Voice Memo"). Concise workspace context subtitle (strictly no calendar dates or wall-clock times).
- [NOTE_CAPTION] — Short voice note topic summary (default: "Updated card spacing & frosted border tokens"). Concise 5–8 word subject line shown in the bubble caption area.
- [ACCENT_HEX] — Primary played waveform accent hex (default: "#2563EB"). Daylight cobalt fill for the circular Play/Pause button, played waveform bars, and trim handles.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-audio-trim-voice-note-bubble in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-audio-trim-voice-note-bubble?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-audio-trim-voice-note-bubble · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
