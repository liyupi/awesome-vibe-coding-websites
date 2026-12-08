# Mechanical Pinwheel Calculator Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile museum-grade vintage brass and matte-enamel pinwheel mechanical calculator ([BRAND], specification '[MODEL_CODE]', chassis finish '[DEFAULT_FINISH]'). Implements genuine 8-lever setting register, 13-digit accumulator register, 8-digit revolution counter, shifting decimal carriage, rotatable crank handle, Web Audio mechanical ratchets + overflow bell, guided multiplication lessons, and paper tape audit roll.

- Audience: Industrial design lovers, math/computing history enthusiasts, creative technologists, and curious visitors drawn to tactile mechanical simulations.
- Goal: Deliver the unmistakable tactile joy of cranking a real mechanical rotary calculator and watching how multi-digit multiplication works purely through gear turns and carriage shifts.
- Tone: Midcentury Scandinavian/German precision mechanics — matte crinkle-enamel cast iron, warm satin-milled brass levers, ivory engraved numeral wheels, and crisp walnut desk framing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement authentic pinwheel mechanical arithmetic (`src/lib/pinwheelEngine.ts`): 8-digit Setting Register, Carriage Position (`0–5`, multiplying Setting by `10^carriage`), 13-digit Accumulator Register (`0` to `9,999,999,999,999` with real underflow/overflow carry wrap triggering the brass bell!), 8-digit Revolution Counter (colored ivory for `+` turns and crimson for `-` turns, just like real rotary machines!), wing-nut register clearers, and keyboard shortcuts (`+`/`Enter` forward crank, `-` reverse crank, `[`/`]` carriage shift, `0–9` direct lever entry).
  - Synthesize realistic short Web Audio API metallic ratchet bursts per crank turn, crisp detent clicks on lever slides/carriage shifts, and a warm resonant brass bell harmonic ring on register overflow/underflow (unlocked cleanly on first click, with Mute toggle).

## Variables
- [BRAND] — Mechanical calculator nameplate (default: "Arithmo"). Invented vintage precision calculating machine brand
- [MODEL_CODE] — Engraved brass model spec (default: "MODEL IX · 8×8×13"). Register capacity engraving on chassis
- [DEFAULT_FINISH] — Default machine enamel finish (default: "Obsidian Enamel & Brass"). Initial chassis colorway
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-pinwheel-calculator-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-pinwheel-calculator-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-pinwheel-calculator-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
