# Tactile Sound Micro Interaction Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Industrial-instrument tactile micro-interaction and Web Audio UI sound-design workbench for [BRAND], a fictional interaction craft lab in [LAB_CITY]. Styled like a machined aluminum studio instrument in matte anodized ivory (#EFECE6), recessed tray stone (#E4E0D7), machined obsidian (#1A1C1F), signal industrial orange (#E65127), and indicator emerald (#1E8E5A) with Space Grotesk + DM Sans + JetBrains Mono precision. Opens immediately above the fold at 1440x900 into a live interactive hardware bench: (1) Sticky 64px Instrument Header featuring [BRAND] geometric switch emblem, category filter pills (All 16 / Switches & Detents / Knobs & Faders / Motion & Cards / Feedback & Rings), Acoustic Material Profile switcher (Mechanical Brass / Soft Ceramic / Studio Glass), real-time mini Web Audio Canvas Oscilloscope waveform strip, Master Volume control, prominent Sound On/Off toggle (strictly unlocked on first user gesture, zero external audio files), and Saved Favorites counter (persisted in localStorage); (2) 16 Genuine Interactive Physical UI Specimens arranged in a crisp engraved 4-column desktop grid (2-col tablet, 1-col mobile) — each specimen card displays its serial code (01–16), component name, live interactive physical widget (01 Heavy Mechanical Toggle, 02 Weighted Rotary Frequency Dial with drag/wheel detents, 03 Spring-Physics Segmented Pill, 04 Deep-Travel Keycap Push Button, 05 Snap-Detent Range Fader, 06 Press-and-Hold Confirm Ring, 07 Magnetic Repel/Attract Target, 08 Tactile Stepper Counter, 09 Morphing Status Island, 10 Inertia Draggable Card Stack, 11 Dual-State Lock Latch, 12 Acoustic Copy-to-Clipboard Badge, 13 Tactile Star Rating Chime, 14 Segmented LED VU Meter Trigger, 15 Pull-Cord Lamp Switch, 16 Multi-Tick Radial Mode Selector), Bookmark star, and 'Inspect Code' trigger; (3) Slide-Over Acoustic & Spring Code Inspector Drawer letting engineers live-tune spring Stiffness/Damping and Web Audio synthesis frequency (Hz) & decay (ms), fire a test pulse, and copy clean self-contained React + Web Audio TypeScript snippet with one-click confirmation; (4) Compact Acoustic Engineering Notes & Desk Footer ([LAB_EMAIL], zero dates/years).

- Audience: Design engineers, frontend developers, UI/UX designers, and creative coders building tactile, responsive interfaces.
- Goal: Offer an irresistibly playful yet immediately practical UI craft lab where engineers can feel spring physics, audition pure-code Web Audio foley, and copy production snippets straight into their own apps.
- Tone: Tactile, precise, physical, quietly playful — industrial studio instrument meets modern frontend craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build src/audio/synth.ts strictly with Web Audio API (OscillatorNode, BiquadFilterNode, GainNode, AnalyserNode feeding the live oscilloscope Canvas) initialized lazily on the first user click/keydown, zero .mp3/.wav assets.
  - Centralize all 16 specimen definitions, default acoustic parameters, and copyable React/Web Audio snippets in src/content.ts; persist favorites and audio settings in localStorage.

## Variables
- [BRAND] — Interaction lab name (default: "Detent Lab"). Fictional tactile UI and micro-interaction lab name
- [LAB_CITY] — Studio location (default: "Copenhagen · Hardware UI"). Fictional lab location descriptor
- [HERO_TAGLINE] — Compact bench subtitle (default: "16 spring-physics & Web Audio UI instruments built purely in code."). Concise 8-12 word subtitle below header
- [DEFAULT_PROFILE] — Default acoustic profile (default: "Mechanical Brass"). Initial Web Audio foley material profile
- [LAB_EMAIL] — Lab contact email (default: "craft@detentlab.example"). Fictional contact email in compact footer
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-sound-micro-interaction-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-sound-micro-interaction-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
Inspired by Tactile Sound Micro Interaction Lab — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/tactile-sound-micro-interaction-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
