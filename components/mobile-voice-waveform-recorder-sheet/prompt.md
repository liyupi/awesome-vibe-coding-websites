# Mobile Voice Waveform Recorder Sheet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome pure obsidian minimalist stage (#07090E) showcasing ONE atomic Mobile Voice Note Waveform Recorder & Slide-to-Cancel Bar component for [BRAND] ('[CHANNEL_LABEL]', waveform accent [ACCENT_HEX], max clip [MAX_DURATION]s). Centers a sleek frosted dark-glass recording capsule that opens directly in live recording mode with a 60fps 48-bar reactive frequency waveform powered by a realistic offline synthetic human voice envelope (zero mic permission prompts), live tabular elapsed timer and dB meter, interactive slide-left-to-cancel red trash morph, lock-up hands-free toggle, and pause/play pointer-scrubbable waveform preview — paired with ONE compact collapsed bottom-right Controls & Code corner pill tagged with data-vf-stage-chrome containing copyable React/Tailwind/shadcn TSX.

- Audience: Design engineers, audio UI specialists, and mobile React developers building tactile voice recording sheets with fluid gesture physics and reactive audio visualizers.
- Goal: Deliver one unmistakable, museum-grade dark-glass mobile voice waveform recorder sheet on a pure studio canvas with commanding desktop scale, clean 390px mobile balance, realistic offline synthetic speech waveform motion, tactile slide-to-cancel trash morph, lock-up pause/play scrubbing, and copyable TSX source.
- Tone: Architectural dark-glass minimalism meets acoustic precision: smoked obsidian translucency, hairline specular rim light, electric glacial-cyan and indigo spectral bars, signal crimson discard affordance, and effortless gesture responsiveness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so all assets resolve cleanly from any static subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map fontFamily.sans and fontFamily.mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [CHANNEL_LABEL], [ACCENT_HEX], [MAX_DURATION]), acoustic color palettes (Glacial Cyan: #38BDF8 -> #818CF8; Signal Coral: #FB7185 -> #F59E0B; Mint Glass: #34D399 -> #38BDF8), voice cadence profiles (Calm, Conversational, Expressive), and self-contained copyable React/Tailwind/shadcn VoiceWaveformRecorder.tsx code in src/content.ts.
  - Implement a realistic offline synthetic human voice envelope generator in src/lib/voiceEnvelope.ts combining overlapping syllabic attack-decay pulses, natural breath pauses, low-mid formant emphasis across 48 frequency bins, and per-bar spring-damped smoothing so the 60fps waveform looks authentically vocal on frame 0 (pre-seeded with 12.4 seconds of realistic captured waveform history on load) with zero browser getUserMedia calls.
  - Build src/components/WaveformVisualizer.tsx rendering 48 crisp pill-rounded symmetric bars on a high-DPI responsive SVG/Canvas inside a recessed dark-glass acoustic chamber (112px tall) with subtle zero-crossing center hairline and smooth horizontal progress split + pointer-drag scrubbing playhead when in paused/playback preview mode.
  - Implement interactive pointer & touch gesture mechanics in src/components/VoiceRecorderSheet.tsx supporting: (1) continuous horizontal drag on the slide-to-cancel handle (shifting toward a glowing crimson trash morph at >= 72% leftward travel with magnetic detent and spring-back on early release), (2) lock-up hands-free toggle (click or upward drag) transitioning smoothly into locked recording with Pause/Play scrub preview, 1x/1.5x/2x playback rate toggle, Discard Trash, and Send confirmation.
  - Implement zero-dependency Web Audio API tactile cue synthesis in src/lib/recorderAudio.ts (strictly muted/inactive on initial load and instantiated only inside user gestures after explicit opt-in in Controls) generating soft mic-lock clicks, trash discard whoosh, and a clean send confirmation pop.
  - Honor prefers-reduced-motion: reduce by rendering a crisp static calibrated 48-bar voice envelope snapshot with smooth instantaneous scrubbing and state changes.

## Variables
- [BRAND] — Fictional voice messaging app brand (default: "Sona"). Short invented product name displayed subtly in the dark-glass recorder header.
- [CHANNEL_LABEL] — Active voice note thread or recipient label (default: "Design Sync"). Concise 2-word channel or recipient context beside the live recording indicator.
- [ACCENT_HEX] — Primary waveform bar luminance hex (default: "#38BDF8"). Primary saturated accent color for active waveform bars and Send orb.
- [MAX_DURATION] — Maximum voice clip length in seconds (default: "60"). Upper bound in seconds for the recording bar and scrub timeline (e.g. 60).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-voice-waveform-recorder-sheet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-voice-waveform-recorder-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
