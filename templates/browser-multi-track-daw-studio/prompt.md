# Browser Multi-Track DAW Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a genuinely playable, tactile, hardware-inspired Browser Multi-Track DAW & Piano Roll Studio for [BRAND] preloaded with '[SESSION_NAME]' ([DEFAULT_BPM], [KEY_SIGNATURE]). Styled in warm matte studio console charcoal (`#121418`), brushed anodized aluminum strips, amber transport LEDs, emerald/coral/cyan track color coding, and Braun-inspired rotary knobs, it runs a rock-solid procedural Web Audio engine with zero external samples. Features 6 independent live tracks (1. 8-Voice Synthesized Drum Kit: Kick, Snare, Clap, Closed Hat, Open Hat, Rim, Tom, Ride; 2. Analog Saw/Sub Bass with resonant lowpass envelope; 3. Warm Detuned Poly Pad; 4. 2-Operator FM Bell Lead; 5. Pluck Arpeggiator; 6. Filtered Chord/Noise Atmos) driven by a drift-free Web Audio lookahead scheduler (`70–180 BPM`, Swing `0–65%`, 4-bar / 64-step loop). Unites three seamlessly switchable/docked studio surfaces: (1) Multi-Track Arrangement & Pattern Launcher Matrix (6 tracks × 4-bar clips with waveform/MIDI mini-previews, track mute/solo/arm/volume, pattern A/B/C/D switching), (2) Precision Piano-Roll MIDI & Drum Step Editor (clickable keyboard rail that auditions notes live, draw/drag/resize/delete notes, snap `1/4–1/16`, Scale Lock highlight for Minor/Major/Dorian/Pentatonic, docked interactive Velocity Lane bar editor), and (3) Studio Mixer & Synth Rack Console (per-track vertical faders with live peak meters, pan knobs, 3-band EQ, Reverb & Stereo Ping-Pong Delay send knobs, plus editable Synth Patch controls — Cutoff, Resonance, Attack, Decay, Detune — for the selected instrument) paired with a live Master FFT Spectrum & Stereo VU meter in the top transport bar. Preloaded with 5 rich, genuinely musical 4-bar sessions (Berlin Minimal, Tokyo Lo-Fi Jazz, Retrowave Arpeggio, Deep Dub Chords, UK Breakbeat) and a real offline **Stereo `.wav` Master Bounce exporter** using `OfflineAudioContext` + RIFF WAV encoder + JSON session save/load!

- Audience: Electronic musicians, beatmakers, indie game audio designers, Web Audio developers, and creative technologists.
- Goal: Create an unforgettable, genuinely musical browser DAW that looks like a flagship desktop studio on frame 1 and produces real mastered WAV tracks offline.
- Tone: Tactile studio hardware meets Scandinavian audio precision: disciplined dark contrast, warm phosphor accents, crisp rhythmic clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (audioEngine.ts managing AudioContext/OfflineAudioContext + master bus + algorithmic impulse-response Convolution Reverb + Stereo Delay + AnalyserNode, synths.ts with procedural Analog Bass, Detuned Poly Pad, 2-Op FM Lead, Pluck Arp, Atmos & 8-Voice Drum Kit, scheduler.ts drift-free lookahead step clock with swing, wavExporter.ts real OfflineAudioContext 4-bar stereo 16-bit PCM WAV bounce), src/presets/ (sessions.ts with 5 genuinely musical 6-track 64-step compositions in C Minor / F Dorian / A Minor / D Minor / G Minor), src/store/ (dawStore.ts with 50-step undo/redo & localStorage), src/components/ (TransportBar.tsx, ArrangementView.tsx, PianoRollEditor.tsx, DrumGridEditor.tsx, MixerSynthRack.tsx, MasterMeter.tsx), and src/exporters/ (exportSession.ts).
  - Handle browser AudioContext autoplay rules gracefully: never throw console errors before user gesture; initialize/resume AudioContext cleanly on Play, keyboard key click, or note draw, and show a subtle visual idle waveform/FFT curve until playback starts.
  - In PianoRollEditor.tsx, support click-to-add notes, click-to-delete or right-click delete, drag right edge to resize duration, drag vertically/horizontally to transpose/move, scale-row tinting, live playhead sweep bar, and a synchronized bottom Velocity Lane where dragging bars scales each note's gain.
  - In MixerSynthRack.tsx, build custom tactile rotary knobs (drag vertically or scroll wheel) for Filter Cutoff, Resonance, Attack, Decay, Pan, Reverb Send, and Delay Send alongside smooth vertical channel faders with live peak LED meters.
  - Implement real offline exports: mastered stereo `.wav` download (rendered in <1s via OfflineAudioContext!), JSON session save/load, and MIDI-event CSV/text notation dump.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 genre sessions, switching tracks (Piano Roll vs Drum Grid), toggling Mixer Rack, drawing notes, and WAV/JSON export with zero console errors.

## Variables
- [BRAND] — DAW studio name (default: "Taktik Studio"). Invented audio workstation brand
- [SESSION_NAME] — Default project session (default: "Berlin Minimal Session"). Initial loaded multi-track musical session
- [DEFAULT_BPM] — Initial tempo display (default: "124 BPM"). Starting tempo label
- [KEY_SIGNATURE] — Session musical key (default: "C Minor"). Default scale highlight key
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-multi-track-daw-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-multi-track-daw-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-multi-track-daw-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
