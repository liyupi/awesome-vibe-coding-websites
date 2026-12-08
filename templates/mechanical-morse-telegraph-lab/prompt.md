# Mechanical Morse Telegraph Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile brass and Bakelite mechanical Morse telegraph instrument ([BRAND], beacon preset '[CALLSIGN]', sidetone '[DEFAULT_FREQ]', speed '[DEFAULT_WPM]'). Combines a physical spring-loaded brass straight-key and iambic paddle with real-time Web Audio CW synthesis, moving ink paper-tape strip, live Morse decoder, and interactive text transmitter.

- Audience: Interaction designers, audio engineers, amateur radio learners, educators, and hardware enthusiasts.
- Goal: Deliver an unforgettable tactile web instrument that feels like keying solid machined brass on a warm walnut and slate bench.
- Tone: Horological hardware studio — matte Bakelite charcoal housing, satin brushed brass specular highlights, oxidized copper binding posts, and warm archival cream paper tape.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/playfair-display (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Implement all CW sidetone audio and soft brass relay click transients purely via Web Audio API (zero .mp3/.wav files): initialize AudioContext only on first user gesture, shape oscillator gain with 5ms attack/release ramps, and expose a persistent Mute/Unmute toggle and volume dial in the top bench bar.
  - Build a smooth 60fps HTML5 Canvas moving cream paper-tape strip recording real-time ink dots/dashes and an interactive SVG brass straight-key + dual-lever iambic paddle with physical pivot tilt and contact spark indicator.

## Variables
- [BRAND] — Telegraph workbench name (default: "BrassKey"). Engraved onto the brass serial nameplate
- [CALLSIGN] — Default beacon practice message (default: "CQ DE BK4V AR K"). Loaded in the text transmitter input
- [DEFAULT_FREQ] — Default sidetone pitch label (default: "650 Hz"). Initial CW oscillator frequency display
- [DEFAULT_WPM] — Default keying speed label (default: "16 WPM"). Initial words-per-minute setting
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-morse-telegraph-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-morse-telegraph-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
