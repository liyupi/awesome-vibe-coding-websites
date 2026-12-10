# Tactile Analog Hi-Fi Radio Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A hyper-tactile, mid-century German industrial-design desktop radio and Web Audio ambient music console for [BRAND] ([MODEL_CODE] · [EDITION_LINE]). Crafted in warm ceramic off-white, brushed matte aluminum, signal orange, forest green, and slate dial ink, the physical tabletop receiver fills the centerpiece of a calm studio desk with a precision circular perforated speaker grille, glowing warm-amber illuminated FM glass frequency scale (88.0–108.0 MHz), twin bouncing analog VU meters, a live phosphor-amber Canvas oscilloscope, a weighted draggable rotary FM tuning wheel, draggable Bass/Mid/Treble/Volume machined knobs, and spring-detent mechanical push buttons (Power, Vinyl Crackle, Tape Warmth, Stereo Wide, Sleep Timer). Turning Power ON energizes the warm amber backlight and synthesizes 5 rich ambient stations purely in code via Web Audio API with realistic inter-station FM static as you sweep the dial.

- Audience: Designers, creative developers, audio lovers, focus-app builders, and product teams celebrating tactile industrial UI craft.
- Goal: Create an unforgettable, museum-worthy tactile hardware object in the browser that looks like an industrial design icon on frame 1 and feels genuinely alive to turn, click, and listen to.
- Tone: Functional industrial beauty — honest geometry, tactile precision, warm analog nostalgia, zero neon gamer tropes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly anywhere.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Build a clean, crackle-free pure Web Audio API synthesis engine in src/radioEngine.ts (initialized strictly upon clicking the tactile Power button or a station preset) with 5 distinct procedural soundscapes positioned along 88.0–108.0 MHz: 89.4 MHz 'Lo-Fi Warm Chords' (filtered detuned Rhodes/electric-piano progression), 93.2 MHz 'Alpine Rain & Cedar' (shaped stereo pink/brown noise rainfall + gentle wind), 97.8 MHz 'Midnight Tape Drone' (lush harmonic fifths + slow LFO tape flutter), 101.6 MHz 'Studio Metronome Jazz' (soft brushed pulse + warm bass notes), and 105.8 MHz 'Shortwave Observatory' (gentle tonal beacon + atmospheric shimmer), blended smoothly with band-pass FM tuning static between stations, real BiquadFilter 3-band EQ (Bass/Mid/Treble), optional Vinyl Crackle & Tape Saturation toggle, mechanical switch click sounds, and an AnalyserNode feeding the live twin VU needles and oscilloscope.
  - Centralize brand variables, station frequencies, station program notes, and keyboard shortcuts (Space Power, ←/→ fine tune, 1–5 station presets, M mute) in src/content.ts.
  - Ensure the physical tabletop receiver renders in rich tactile beauty even before Power is pressed (subtle standby warm glow + clear inviting 'PRESS POWER TO TUNE' orange cue) and fits cleanly inside 1440x900 desktop and 390x844 mobile with zero horizontal overflow or console errors.

## Variables
- [BRAND] — Industrial audio atelier name (default: "Klangwerk"). Invented mid-century industrial audio brand
- [MODEL_CODE] — Hardware receiver model code (default: "T-64"). Engraved chassis model stamp
- [EDITION_LINE] — Chassis silkscreen subtitle (default: "HIGH FIDELITY RECEIVER"). Small engraved face-plate caption
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-analog-hi-fi-radio-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-analog-hi-fi-radio-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-analog-hi-fi-radio-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
