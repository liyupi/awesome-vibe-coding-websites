# Parametric Audio EQ & FFT Spectrum

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile Web Audio 5-band parametric EQ & real-time 60fps FFT frequency spectrum analyzer ([BRAND], default stem '[DEFAULT_STEM]', preset '[CURVE_PRESET]', '[AUDIO_BADGE]'). Lets visitors click Play to hear real synthesized music stems, drag 5 glowing filter nodes across a logarithmic 20Hz–20kHz Canvas analyzer, toggle A/B Bypass or Solo Band, and save custom mastering presets in localStorage.

- Audience: Audio engineers, podcast producers, indie musicians, sound designers, and Web Audio developers.
- Goal: Deliver the immediate tactile satisfaction of dragging a studio mastering EQ node and watching + hearing both the composite transfer curve and live FFT spectrum reshape in real time.
- Tone: Precision studio hardware console — brushed dark anodized graphite, phosphor-crisp frequency readouts, subtle glowing transfer curves, and zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Wire a genuine Web Audio graph (`src/lib/audioEqEngine.ts`): native synthesized audition stems (Warm Analog Saw/Tri Chord Pad, Punchy Synthesized Drum+Bass Loop, Acoustic Pluck Arpeggio, Calibrated Pink Noise) -> Pre-EQ AnalyserNode -> 5 cascaded BiquadFilterNodes (lowshelf, peaking, peaking, peaking, highshelf) + true wet/dry A/B Bypass GainNodes -> Master Output Trim -> Post-EQ AnalyserNode -> destination. Compute exact composite dB response using `BiquadFilterNode.getFrequencyResponse()` (or exact RBJ biquad math before AudioContext unlocks!).
  - Render the logarithmic 20Hz–20kHz Canvas at full devicePixelRatio with Pre-EQ faint ghost spectrum, Post-EQ phosphor teal fill, individual selected-band bell shading, composite gold transfer curve, and smooth pointer-drag node handles (plus mouse-wheel Q adjustment!).

## Variables
- [BRAND] — Audio EQ studio name (default: "SpectraEQ"). Invented mastering console brand
- [BRAND_SLUG] — Lowercase domain handle (default: "spectraeq"). Used in exported preset JSON filename
- [DEFAULT_STEM] — Initial synthesized stem label (default: "Deep Groove Beat + Sub · 48 kHz"). Default audition audio source
- [CURVE_PRESET] — Initial mastering curve name (default: "Warm Vocal Presence"). Loaded EQ preset
- [AUDIO_BADGE] — DSP spec badge in top rail (default: "5-Band Biquad DSP · 2048-Pt Live FFT"). Console telemetry tag
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/parametric-audio-eq-fft-spectrum in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/parametric-audio-eq-fft-spectrum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/parametric-audio-eq-fft-spectrum · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
