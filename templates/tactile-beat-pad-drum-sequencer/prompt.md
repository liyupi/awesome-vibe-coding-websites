# Tactile Beat Pad Drum Sequencer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, industrial-design Web Audio 16-step drum machine and synth groovebox featuring physical press-detent rubber pads, a 6-channel pure Web Audio synth engine, rotary BPM/swing controls, 4 musical genre presets, real-time Canvas oscilloscope, keyboard pad triggers, and one-click URL hash pattern sharing.

- Audience: Creative technologists, indie makers, beatmakers, and design engineers looking for a joyful, responsive hardware-style interactive toy and audio showcase.
- Goal: Deliver unmistakable physical tactility and immediate groove-making satisfaction on the first click while demonstrating clean Web Audio scheduling and industrial UI craft.
- Tone: Precision industrial audio hardware—concise silkscreened technical labels, crisp monospace readouts, and zero filler marketing paragraphs.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Hardware unit brand (default: "Klangwerk MK-4"). Invented desktop groovebox product name
- [MODEL_CODE] — Chassis silkscreen code (default: "KW-04 DIGITAL GROOVEBOX"). Short industrial badge stamped on chassis
- [DEFAULT_PRESET] — Startup groove preset (default: "Lo-Fi Dust"). Pre-loaded musical 16-step pattern
- [ACCENT_COLOR_NAME] — LED accent hue (default: "Signal Orange"). Primary LED and active pad accent
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-beat-pad-drum-sequencer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- chassis-warm `#E8E5DF` — Machined matte warm-gray aluminum enclosure
- deck-recess `#D8D4CC` — Recessed sequencer well & control panel
- obsidian-display `#141619` — OLED oscilloscope & BPM telemetry screen
- keycap-graphite `#2A2D32` — Inactive tactile rubber step pads
- signal-orange `#F05A28` — Active beat pads, Play trigger, and playhead LED
- amber-glow `#F59E0B` — Accent beats, chord steps, and peak meters
- phosphor-mint `#34D399` — Real-time OLED waveform oscilloscope trace

### Typography
- Chassis wordmark & section labels: Space Grotesk (OFL), weights 500/600/700
- Silkscreen badges, BPM, step numbers & OLED HUD: JetBrains Mono (OFL), weights 400/500/700

### Layout & motion
- Spacing: Compact desktop hardware chassis filling the 1440x900 viewport cleanly with zero wasted scroll, precision machined bevel shadows, 4-beat grouping gaps across the 16 steps, and clean responsive scroll/stack layout on 390px mobile.
- Radius: 16px outer milled enclosure, 8px inset OLED screen, 6px tactile beveled rubber pads, circular rotary dials.
- Motion: Physical downward key press travel (translateY 2px + inset shadow compression) on every pad and transport key
- Motion: 60fps smooth Web Audio AnalyserNode oscilloscope waveform & RMS level meter on OLED Canvas
- Motion: Crisp lookahead-scheduled step playhead LED sweep synchronized precisely to Web Audio AudioContext.currentTime
- Imagery: Pure industrial hardware rendered with CSS machined gradients, recessed bevel shadows, SVG rotary dial indicators, perforated speaker grille pattern, and live HTML5 Canvas OLED oscilloscope. Zero external photos or audio files.

## Pages & Sections
### Klangwerk MK-4 — Tactile Beat Pad & 16-Step Groovebox (`index.html`)
1. **Top Hardware Bezel & OLED Telemetry Deck** — [BRAND] silkscreen badge and [MODEL_CODE] serial mark, recessed dark OLED screen housing a live 60fps Canvas oscilloscope waveform + step/bar counter + active preset readout, paired with Transport keys (PLAY/STOP, CLEAR, RANDOMIZE), Master Volume & Master Mute toggle, and Share Pattern URL Hash button (copies encoded `#p=...` link with confirmation toast).
   Layout: Full-width top chassis bay split into Branding/Transport left, crisp OLED Canvas center, and Preset Bank + Utility right.
2. **Rotary Tempo, Swing & Genre Preset Strip** — Interactive rotary-style BPM control (70-160 BPM with click-drag, +/- steppers, and numeric readout), Swing % dial (0-65%), Master Filter Cutoff / Warmth slider affecting real BiquadFilterNode tone, and 4 tactile preset switches: Lo-Fi Dust ([DEFAULT_PRESET]), Detroit House, Boom-Bap, and Electro—each loading an immediately groovy, musically distinct 6-track pattern.
   Layout: Horizontal recessed aluminum control strip with silkscreen tick marks and illuminated amber status dots.
3. **6-Channel 16-Step Tactile Sequencer Grid** — Six pure Web Audio synthesized tracks: 01 KICK (pitch-enveloped sine + sub punch), 02 SNARE (bandpass noise burst + crisp triangle body), 03 CL-HAT (high-pass metallic oscillators + filtered noise), 04 CLAP (multi-tap filtered noise burst), 05 SUB BASS (warm sawtooth/sine low-pass bassline varying pitch musically across steps), and 06 CHORD (polyphonic warm minor-7th electric synth stab). Each row has a Trigger/Preview pad (mapped to keyboard keys 1-6 or Q/W/E/R/T/Y), Mute (M) and Solo (S) LED buttons, per-track level bar, and 16 beveled rubber step pads grouped in 4x4 bars with step accent cycling and playhead chase light.
   Layout: Precision horizontal hardware matrix with clear 4-step bar dividers (steps 1-4, 5-8, 9-12, 13-16) and smooth touch-friendly layout on 390px mobile.
4. **Live Performance Pad Bank & Keyboard Legend** — Bottom strip of 6 large chunky square performance trigger pads (matching the 6 synth channels) for live finger drumming with animated press flashes, keyboard shortcut hints (`Space` Play/Stop, `Q W E R T Y` Live Pads), and minimal silkscreened hardware legend (no calendar years).
   Layout: 6-column tactile rubber pad deck across bottom chassis edge.

## Assets
- font: Self-host @fontsource/space-grotesk and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Play, Square, Volume2, VolumeX, Shuffle, Share2, Trash2, and Check

## Don'ts
- Do not mention or imitate trademarked drum machines or synth brands (no Roland TR-808, Akai MPC, Teenage Engineering, Ableton, Elektron).
- Do not load any external .mp3/.wav audio files or CDN URLs; synthesize all 6 sounds cleanly in TypeScript using native Web Audio API oscillators, noise buffers, gain envelopes, and filters.
- Do not autoplay audio on page load—always resume or initialize AudioContext strictly inside a user click or keypress handler, and include an always-visible Master Mute button.
- Do not put specific calendar years anywhere on the chassis or footer.
- Do not allow broken URL hash parsing; gracefully ignore malformed hashes and fall back to the default preset.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-beat-pad-drum-sequencer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
