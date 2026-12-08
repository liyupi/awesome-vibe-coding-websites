# Hand-Wired Vacuum Tube Amplifier Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bespoke real-photo hand-wired vacuum tube guitar amplifier atelier website for [BRAND] in [CITY] ('[CIRCUIT_NOTE]', '[QUEUE_BADGE]'). Pairs 4 warm glowing studio photographs with an interactive Tube Topology / Cabinet Configurator SVG, a live Web Audio Clean-to-Crunch Harmonic Saturation Bench, and a localStorage Custom Chassis Queue Drawer.

- Audience: Session guitarists, recording studio producers, boutique gear collectors, and independent valve-amp craft builders.
- Goal: Let musicians feel the tactile warmth of hand-soldered tweed & glowing glass valves, dial in their exact wattage/tube/cabinet build, and actually hear asymmetrical tube harmonic bloom right in the browser.
- Tone: Boutique recording-studio craft — warm amber vacuum-tube glow, lacquered vintage linen tactility, honest electronics craftsmanship.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/39d3decd-8fff-4d8f-a760-add3be78204a/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Synthesize plucked guitar chord riffs natively via Karplus-Strong / additive harmonic Web Audio API routed through a real asymmetrical WaveShaper tube saturation curve, 3-band BiquadFilter tone stack, impulse-like spring reverb delay network, and live Canvas harmonic/waveform analyzer (zero external WAV/MP3 files).

## Variables
- [BRAND] — Boutique tube amplifier builder name (default: "Alden & Valve"). Invented hand-wired guitar amp workshop
- [BRAND_SLUG] — Lowercase domain handle (default: "aldenandvalve"). Used in workshop email contact
- [CITY] — Amplifier workshop city (default: "Austin & Portland"). Electronics craft studio location
- [CIRCUIT_NOTE] — Core wiring & transformer spec (default: "Point-to-Point Turret Board · Paper-Wound Iron"). Hero craft subtitle
- [QUEUE_BADGE] — Current chassis bench slot (default: "Chassis #064 · 10-Week Hand-Solder Queue"). Scarcity build status without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-wired-vacuum-tube-amplifier-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-wired-vacuum-tube-amplifier-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-wired-vacuum-tube-amplifier-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
