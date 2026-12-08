# Tactile Polyrhythm Metronome Trainer Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An authentic industrial-horology Web Audio API polyrhythm metronome and practice trainer for [BRAND] ([CHASSIS_CODE], default '[DEFAULT_RATIO]', '[TIMBRE_NOTE]'). Pairs a zero-drift Web Audio lookahead synthesizer with concentric rotating geometric polygon rings, a tactile rotary BPM dial, step accents, and progressive tempo ramp.

- Audience: Drummers, multi-instrumentalists, music producers, rhythm students, and hardware-inspired interaction designers.
- Goal: Deliver a genuinely playable, razor-tight musical instrument in the browser where sound, geometric phase motion, and physical anodized controls feel indistinguishable from a bespoke studio desktop unit.
- Tone: Mid-century German industrial horology — brushed aluminum, recessed tactile detents, crisp mechanical clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Implement a genuine zero-drift Web Audio API lookahead clock (AudioContext.currentTime scheduling 100ms ahead via 25ms interval + requestAnimationFrame visual phase interpolation) synthesizing 5 distinct percussion timbres (Woodblock, Rimshot, Brass Bell, Marimba, Soft Click) completely in code with zero external audio files.

## Variables
- [BRAND] — Metronome instrument name (default: "ChronoPulse M4"). Invented horological rhythm unit name
- [BRAND_SLUG] — Lowercase preset key (default: "chronopulse"). Used for localStorage preset storage
- [CHASSIS_CODE] — Engraved chassis serial line (default: "CP-400 PRECISION POLYRHYTHM LAB"). Upper faceplate engraving
- [DEFAULT_RATIO] — Default ratio display label (default: "3 : 2 Hemiola · 112 BPM"). Initial active groove display
- [TIMBRE_NOTE] — Audio engine status badge (default: "Web Audio Lookahead · Zero-Drift"). Subtle precision engine tag
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
