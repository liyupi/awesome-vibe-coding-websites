# Mechanical Keyboard Switch Sound Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive 65% mechanical keyboard sound tester and typing instrument called [BRAND] ([BOARD_MODEL]). Synthesizes authentic per-switch downstroke and upstroke mechanical acoustics purely via the Web Audio API (starting on [DEFAULT_SWITCH]), pairs real physical `keydown`/`keyup` and click interactions with sculpted keycap travel animations, 4 visual keycap colorways (starting on [DEFAULT_COLORWAY]), an SVG actuation force-curve graph, a live WPM typing sprint strip, and a per-key frequency heatmap.

- Audience: Mechanical keyboard enthusiasts, software developers, industrial designers, and tactile web craft fans.
- Goal: Make testing switch acoustics and keycap palettes immediately visceral on the very first keystroke — zero audio downloads, zero latency, and genuine mechanical tactility.
- Tone: Desk-setup craft perfection — matte anodized metal, rich sculpted keycap geometry, crisp engineering telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Build a zero-asset pure Web Audio API mechanical switch synthesizer in src/switchAudio.ts shaping distinct downstroke bottom-out thock, tactile bump / click-jacket transient, plate resonance bandpass filter, upstroke top-out tick, and key-width pitch scaling (deeper bass resonance on Spacebar / Enter / Shift!) across 5 switches — initialized strictly on first user gesture and guarded cleanly for headless browsers
  - Keep the full 65% ANSI key matrix, 5 switch force-curve datasets, 4 keycap colorways, and typing prompts in src/content.ts keyed off [BRAND], [BOARD_MODEL], [DEFAULT_SWITCH], [DEFAULT_COLORWAY], and [STARTER_PROMPT], saving best WPM and preferences in localStorage

## Variables
- [BRAND] — Keyboard lab name (default: "ThockLab-65"). Invented keyboard studio brand
- [BOARD_MODEL] — Engraved chassis subtitle (default: "TL-65 CNC ALUMINUM · POM PLATE"). Micro-label on top bezel
- [DEFAULT_SWITCH] — Initial selected switch profile (default: "Thocky Tactile 55g"). One of the 5 switch presets
- [DEFAULT_COLORWAY] — Default keycap colorway (default: "Botanical Slate & Cream"). Initial visual keycap palette
- [STARTER_PROMPT] — Initial typing test sentence (default: "sculpted keycaps and damped gasket mounts deliver a deep resonant tone with every steady stroke across the machined aluminum deck"). Typing audition phrase
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-keyboard-switch-sound-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-keyboard-switch-sound-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-keyboard-switch-sound-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
