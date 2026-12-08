# Tactile Lo-Fi Tape Loop Audio Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, playable vintage 4-track cassette lo-fi tape machine called [BRAND] ([CHASSIS_SPEC], loaded with [DEFAULT_TAPE] on [TAPE_STOCK]). Synthesizes 4 warm procedural lo-fi musical stems purely via the browser Web Audio API (zero .mp3/.wav files), letting users spin real animated SVG cassette spools, adjust Tape Speed, Wow/Flutter, and Warmth saturation knobs, mix 4 slotted channel faders with Mute/Solo buttons, watch dual glowing analog VU needles react live, and save custom tape mixes to localStorage.

- Audience: Lo-fi music lovers, beatmakers, creative coders, writers, and industrial-design hardware enthusiasts.
- Goal: Deliver an instantly soothing, deeply tactile analog cassette desk right in the browser with authentic procedural lo-fi sound and zero downloads.
- Tone: Warm analog nostalgia — brushed champagne aluminum, dark walnut cheeks, amber backlit VU glass, crisp silk-screened markings.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Implement a crash-proof, pure Web Audio API 4-stem lo-fi generative loop sequencer in src/tapeAudio.ts (Track 1: Warm detuned Rhodes-style electric piano 7th/9th chord progression, Track 2: Sub triangle bassline, Track 3: Filtered pink-noise rain + soft vinyl crackle pops, Track 4: Gentle brushed kick/rim groove) feeding into real per-track GainNodes -> Master Biquad Low-Pass Tape Warmth Filter + subtle LFO pitch Wow/Flutter + AnalyserNode for the live analog VU needle meter — initialized strictly on first user gesture with zero external audio assets
  - Store 4 switchable Mood Tape Cartridges ('Midnight Rain', 'Kyoto Study', 'Sunlit Porch', 'Analog Drift'), chord voicings, and chassis engravings in src/content.ts keyed off [BRAND], [CHASSIS_SPEC], [DEFAULT_TAPE], [TAPE_STOCK], and [STUDIO_NOTE], saving fader mix & active cartridge to localStorage

## Variables
- [BRAND] — Tape machine brand name (default: "PortaLoop-4"). Invented vintage 4-track deck brand
- [CHASSIS_SPEC] — Silk-screened faceplate serial (default: "MODEL PL-44 · 4-TRACK TAPE SYNTH"). Micro-label on champagne bezel
- [DEFAULT_TAPE] — Default loaded tape cartridge (default: "Midnight Rain · 74 BPM"). Label printed on cassette shell
- [TAPE_STOCK] — Cassette formulation label (default: "TYPE II CHROME · C-90"). Printed on cassette corner
- [STUDIO_NOTE] — Subtitle under brand (default: "4-Stem Procedural Lo-Fi Cassette Instrument"). Concise instrument tagline
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-lo-fi-tape-loop-audio-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-lo-fi-tape-loop-audio-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-lo-fi-tape-loop-audio-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
