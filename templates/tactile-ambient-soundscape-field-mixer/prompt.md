# Tactile Ambient Soundscape Field Mixer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile machined field-recorder Web Audio ambient soundscape mixer for [BRAND] ([CHASSIS_SPEC], default scene '[DEFAULT_SCENE]', '[AUDIO_BADGE]'). Synthesizes 6 distinct calming atmospheric sound channels live via Web Audio API with zero external audio files, driving physical vertical faders, a rotary Master Warmth filter knob, live dual-needle VU meters, and a fade-out sleep timer.

- Audience: Software engineers, writers, designers, students, and tactile audio-hardware lovers.
- Goal: Provide a genuinely soothing, zero-latency focus soundscape console in the browser that feels and sounds like a coveted Japanese pocket field recorder.
- Tone: Precision portable broadcast recorder — brushed silver aluminum, warm illuminated amber VU dials, soothing analog tactility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Synthesize all 6 ambient soundscapes 100% client-side with Web Audio API (pink/brown/white noise loops + bandpass/lowpass resonant filters + slow organic LFO modulation + subtle vinyl impulse crackle generator + stereo 40Hz binaural sine oscillators) routed into a Master Low-Pass Warmth filter and Stereo AnalyserNode driving the animated dual-needle analog VU meters.

## Variables
- [BRAND] — Field mixer hardware name (default: "FieldDeck F6"). Invented portable sound mixer name
- [BRAND_SLUG] — LocalStorage preset key (default: "fielddeck"). Prefix for saved user mixes
- [CHASSIS_SPEC] — Engraved top chassis spec (default: "FD-06 STEREO FIELD SOUNDSCAPE UNIT"). Hardware bezel nameplate
- [DEFAULT_SCENE] — Initial active scene preset (default: "Deep Code Rain"). Active mix on load
- [AUDIO_BADGE] — Engine badge label (default: "Procedural Web Audio · Offline"). Status pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-ambient-soundscape-field-mixer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-ambient-soundscape-field-mixer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-ambient-soundscape-field-mixer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
