# Guitar Chord Voicing & CAGED Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile interactive guitar chord voicing & CAGED fretboard laboratory ([BRAND], default '[DEFAULT_KEY]', '[TONE_MODE]', '[TAGLINE_NOTE]'). Pairs a daylight luthier-bench aesthetic with a playable 15-fret interactive SVG rosewood neck, native Web Audio Karplus-Strong guitar string synthesis (downstroke/upstroke/arpeggio), CAGED color-coded zone explorer, reverse fret-click chord identifier, and a playable localStorage Chord Progression Strip.

- Audience: Guitarists, songwriters, music educators, jazz/neo-soul learners, and browser music-tool enthusiasts.
- Goal: Make guitar harmony immediately audible and visual in a single clutter-free studio screen — click any chord or fret and hear lush plucked strings vibrate in real time.
- Tone: Warm daylight acoustic luthier studio — spruce parchment surface, dark rosewood fingerboard realism, brass fret precision, and color-coded interval clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Synthesize realistic guitar string plucks natively via Web Audio API (Karplus-Strong filtered noise burst or rich harmonic damped oscillator + body formant BiquadFilter + stereo warmth delay) with selectable Acoustic Steel, Warm Nylon, and Clean Jazz Electric voices — zero external audio files.
  - Ensure all interactive fretboard clicks, chord switches, and progression playback cleanly resume AudioContext on first gesture and visually vibrate the plucked SVG string.

## Variables
- [BRAND] — Guitar voicing studio name (default: "FretAtlas"). Invented tactile music lab brand
- [BRAND_SLUG] — Lowercase domain handle (default: "fretatlas"). Used in exported chord sheet footer
- [DEFAULT_KEY] — Initial progression preset name (default: "G Major · Acoustic Folk & Jazz Voicings"). Loaded on startup
- [TONE_MODE] — Default Web Audio guitar voice (default: "Steel-String Acoustic"). Initial string timbre selector
- [TAGLINE_NOTE] — Studio engine subtitle (default: "CAGED Geometry · Real-Time Plucked String Audio"). Header descriptor
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/guitar-chord-voicing-caged-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/guitar-chord-voicing-caged-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/guitar-chord-voicing-caged-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
