# Euclidean Polymeter Groove Sequencer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile hardware-inspired 6-track Euclidean polymeter drum & bass groovebox for [BRAND] ('[MODEL_CODE]', '[STUDIO_TAG]', default '[DEFAULT_BPM]' BPM). Synthesizes 6 analog-modeled voices via Web Audio API driven by rotating Bjorklund Euclidean rhythm polygons and exports real binary .mid MIDI files.

- Audience: Electronic music producers, live coders, synth enthusiasts, sound designers, and creative technologists looking for an instant browser instrument.
- Goal: Feel like an heirloom machined Scandinavian studio drum machine under the fingertips — immediate audio gratification, mesmerizing live geometric feedback, and practical MIDI export into any DAW.
- Tone: Tactile Scandinavian industrial hardware — matte anodized surfaces, knurled rotary knobs, glowing LED ring meters, and precision studio acoustics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement Bjorklund's Euclidean rhythm distribution algorithm (E(k, n) with rotation offset r), a sample-accurate Web Audio API lookahead scheduler (25ms tick / 100ms scheduleAheadTime), 6 purely synthesized Web Audio voices (no external WAV/MP3 files), and a real binary Standard MIDI File (.mid) Type-0/Type-1 encoder in pure TypeScript.

## Variables
- [BRAND] — Hardware groovebox name (default: "Polygroove EP-6"). Invented Scandinavian synth brand name
- [MODEL_CODE] — Chassis faceplate model badge (default: "EUCLIDEAN POLYMETER ENGINE"). Engraved technical subtitle on aluminum bezel
- [DEFAULT_BPM] — Initial studio tempo BPM (default: "122"). Starting tempo between 70 and 175 BPM
- [STUDIO_TAG] — Chassis silk-screen spec line (default: "6-VOICE WEB AUDIO · OFFLINE MIDI"). Secondary engraved chassis label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/euclidean-polymeter-groove-sequencer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/euclidean-polymeter-groove-sequencer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/euclidean-polymeter-groove-sequencer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
