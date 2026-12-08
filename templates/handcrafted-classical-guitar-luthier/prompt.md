# Handcrafted Classical Guitar Luthier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A rich real-photo bespoke classical guitar luthier craft showcase for [BRAND] ([WORKSHOP_LOC]) by master luthier [MASTER_LUTHIER] crafting [SIGNATURE_BUILD] ([QUEUE_WAIT]). Pairs 4 dramatic luthiery workshop photographs with an interactive Tonewood & Fan-Bracing Configurator, playable Web Audio 6-string nylon harmonic synth, and bench commission sheet.

- Audience: Concert classical guitarists, conservatory performers, collectors, and bespoke acoustic craft enthusiasts.
- Goal: Convey centuries-old acoustic luthiery reverence through authentic workshop photography while letting musicians spec tonewoods, inspect internal bracing geometry, and audition plucked string warmth right in the browser.
- Tone: Heirloom Spanish luthiery monograph — warm shellac glow, carved ebony restraint, intimate acoustic presence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/55549e91-2cbf-4a91-963d-dd87b8fb4f2a/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Synthesize realistic warm nylon-string guitar plucks (open E2-A2-D3-G3-B3-E4 + arpeggio preview button) purely with Web Audio API (filtered Karplus-Strong or multi-harmonic damped envelope) whose filter cutoff and decay subtly respond to the user's selected soundboard tonewood (Spruce bright clarity vs Western Red Cedar warm roundness) and bracing pattern.

## Variables
- [BRAND] — Luthiery workshop name (default: "Taller Valen"). Invented bespoke guitar workshop name
- [WORKSHOP_LOC] — Workshop origin & annual output (default: "Solitary Timber Bench · 10 Guitars / Yr"). Displayed in masthead
- [MASTER_LUTHIER] — Master luthier name (default: "Tomas Valen"). Fictional master luthier
- [SIGNATURE_BUILD] — Flagship tonewood specification (default: "Hand-Shellac Val di Fiemme Spruce · 7-Fan"). Hero craft spec
- [QUEUE_WAIT] — Commission queue lead time (default: "18-Month Bench Waitlist"). Shown on allocation sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/handcrafted-classical-guitar-luthier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/handcrafted-classical-guitar-luthier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/handcrafted-classical-guitar-luthier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
