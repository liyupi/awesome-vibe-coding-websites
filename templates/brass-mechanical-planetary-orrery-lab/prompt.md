# Brass Mechanical Planetary Orrery Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade interactive brass mechanical planetary orrery on HiDPI HTML5 Canvas ([BRAND], default view '[DEFAULT_MODE]', featured resonance pair '[DEFAULT_PAIR]'). Renders interlocking machined brass gears, engraved celestial degree bezel, Keplerian planetary orbits (Mercury–Saturn + Moon), live geometric epicycle rose chord tracer, conjunction sightlines, and optional Web Audio escapement ticks.

- Audience: Astronomy lovers, horology enthusiasts, educators, creative coders, and design connoisseurs who adore tactile scientific instruments.
- Goal: Deliver an awe-inspiring, instantly interactive horological brass solar system where toggling Epicycle Rose draws hauntingly beautiful planetary geometry in seconds.
- Tone: 18th-century Royal Observatory precision brass meets modern darkroom instrument clarity — matte obsidian dial, brushed gilt-brass gear teeth, engraved degree rings, and crisp monospace celestial coordinates.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a crisp HiDPI (`devicePixelRatio`) 60fps HTML5 Canvas horological renderer (`src/lib/orreryCanvas.ts`) drawing an outer engraved 360° brass bezel ring, meshing rotating toothed central brass drive gears, subtle Keplerian elliptical guide tracks, cantilevered brass planet arms, shaded enameled planet spheres (with Saturn's brass ring and orbiting Earth Moon), glowing orbital trails, AND a live **Resonance Chord / Epicycle Rose Layer** connecting any chosen planet pair (default Earth–Venus 8:13 pentagram rose, plus Earth–Mars, Jupiter–Saturn!) with luminous gossamer golden chords.
  - Synthesize subtle, authentic mechanical clockwork escapement ticks via Web Audio API (unlocked cleanly on user toggle) and allow instant PNG dial plate export.

## Variables
- [BRAND] — Planetary orrery instrument name (default: "Astrolabe"). Invented horological observatory instrument brand
- [DEFAULT_MODE] — Default orbital visualization mode (default: "Heliocentric Orrery"). Initial mechanical display view
- [DEFAULT_PAIR] — Featured resonance rose pair (default: "Earth — Venus Pentagram Rose"). Default geometric chord pairing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/brass-mechanical-planetary-orrery-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/brass-mechanical-planetary-orrery-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/brass-mechanical-planetary-orrery-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
