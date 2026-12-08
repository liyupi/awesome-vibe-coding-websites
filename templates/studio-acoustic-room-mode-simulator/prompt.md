# Studio Acoustic Room Mode Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile studio acoustic room-mode & bass-trap simulator for [BRAND] ('[SUBTITLE]', starting room [DEFAULT_L]m × [DEFAULT_W]m). Computes real Helmholtz modal frequencies, renders a 2D standing-wave pressure heatmap with interactive listener/bass-trap placement, and auditions exact resonant Hz tones via Web Audio API.

- Audience: Audio mixing/mastering engineers, podcast studio builders, hi-fi audiophiles, and architectural acousticians.
- Goal: Turn complex room acoustics math into an immediate visual & audible diagnostic — see exactly where 68 Hz bass builds up in your room corners, hear that exact frequency on your speakers, and quantify how corner bass traps flatten RT60.
- Tone: Nordic studio-measurement hardware — crisp anodized charcoal faceplates, warm birch acoustic slat cues, razor-sharp scientific frequency plots, and pure acoustic physics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement exact rectangular Helmholtz room-mode calculation (c = 343 m/s), axial/tangential/oblique classification, Schroeder frequency (fc = 2000 * sqrt(RT60/V)), Sabine RT60 absorption math, 2D cos(p*pi*x/L)*cos(q*pi*y/W) pressure field visualization, and a soft-ramped Web Audio API sine tone + low-end sweep generator (safe gain <= 0.25 with clean fade-in/out to prevent clicks).

## Variables
- [BRAND] — Acoustic analyzer hardware name (default: "ModeScope A-300"). Invented studio acoustics instrument name
- [SUBTITLE] — Chassis faceplate specification line (default: "30–300 HZ MODAL & STANDING-WAVE LAB"). Engraved technical subtitle
- [DEFAULT_L] — Default room length in meters (default: "4.8"). Room length between 2.4 and 10.0 meters
- [DEFAULT_W] — Default room width in meters (default: "3.6"). Room width between 2.0 and 8.0 meters
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/studio-acoustic-room-mode-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/studio-acoustic-room-mode-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/studio-acoustic-room-mode-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
