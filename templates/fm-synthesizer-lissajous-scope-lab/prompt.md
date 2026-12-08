# FM Synthesizer Lissajous Scope Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile polyphonic Web Audio 2-operator FM synthesizer & dual phosphor CRT oscilloscope bench ([BRAND], default '[DEFAULT_PATCH]', '[SCOPE_BADGE]', '[PLAY_HINT]'). Lets musicians twist Carrier:Modulator ratios, Modulation Index, and dual ADSR envelopes while playing live keys or Arpeggiator Hold and watching real-time waveform + X-Y Lissajous harmonic geometry glow at 60fps.

- Audience: Synthesists, electronic musicians, sound-design learners, audio DSP programmers, and interactive Web Audio fans.
- Goal: Make FM synthesis intuitively visible and immediately musical — tweak a single ratio slider from 1:1 to 1:3.5 and both hear electric piano turn into a metallic bell and watch the Lissajous CRT knot twist in real time.
- Tone: Mid-century Japanese test-equipment synthesizer — dark brushed steel panel, warm CRT phosphor glow, crisp tactile controls, and zero toy clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine polyphonic 2-Op FM voice allocation (`src/lib/fmSynthEngine.ts`) routing Modulator Osc (`sine`/`triangle`) -> ModIndex * CarrierFreq Gain with Modulator ADSR -> Carrier Osc.frequency -> Carrier ADSR -> Stereo Chorus/Delay -> Master DynamicsCompressor -> AnalyserNode (plus a dedicated secondary AnalyserNode or synchronized phase-coupled modulator tap for authentic glowing X-Y Lissajous CRT plotting!).
  - Support clickable 2-octave keyboard (`C3–C5`), physical QWERTY keyboard (`A,W,S,E,D,F,T,G,Y,H,U,J,K`), and an automatic **1-Click Arp Demo / Chord Hold** button so visitors can listen & tweak knobs hands-free immediately!

## Variables
- [BRAND] — FM synthesizer workbench brand (default: "LissaFM"). Invented Japanese lab FM synth name
- [BRAND_SLUG] — Lowercase domain handle (default: "lissafm"). Used in exported patch JSON filename
- [DEFAULT_PATCH] — Initial loaded FM patch label (default: "01 · Glass Electric Tine (C:M 1:7)"). Default patch readout
- [SCOPE_BADGE] — Oscilloscope telemetry badge (default: "2-Op Poly FM · Live Waveform & Lissajous CRT"). Top panel spec pill
- [PLAY_HINT] — Keyboard play instruction text (default: "Click Keys, Press A–K, or Enable Arp Hold"). Subtle keyboard strip prompt
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fm-synthesizer-lissajous-scope-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fm-synthesizer-lissajous-scope-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fm-synthesizer-lissajous-scope-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
