# Kinetic Launch Countdown Timer FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps broadcast and keynote kinetic countdown timer motion studio for [BRAND]. Features massive condensed tabular digits, dual counter-rotating radial energy sweep rings, tactical crosshair grid telemetry, live millisecond progress bar, rhythmic Web Audio tension pulse and zero-second sub-drop, explosive shockwave reveal into [LAUNCH_HEADLINE], solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Live-stream producers, product launch keynote designers, esports broadcast motion artists, and frontend engineers needing deterministic 60fps countdown openers and overlay-ready exports.
- Goal: Open directly into an electrifying, deterministic 60fps obsidian-arena countdown sequence filling 85%+ of the viewport, culminating in an unmistakable shockwave headline reveal with one-click WebM, 2x PNG, and code exports.
- Tone: Tactical esports broadcast, razor-sharp, kinetic, high-voltage, and precision-engineered.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment with no source maps.
  - Import @fontsource/barlow-condensed (600, 700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before painting Canvas 2D digits and headlines.
  - Keep all editable copy defaults, variable bindings ([BRAND], [EVENT_LABEL], [LAUNCH_HEADLINE], [LAUNCH_SUBTITLE], [COUNTDOWN_START]), tactical color presets, and code export templates inside src/content.ts.
  - Implement the deterministic 60fps renderer in src/engine/countdownRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state) with a seeded Mulberry32 PRNG for shockwave shard trajectories (zero Math.random() per frame).
  - Implement client-side 60fps WebM recording (deterministic offscreen/stage canvas capture via captureStream(60) + MediaRecorder with vp9/vp8 fallback) and 2x PNG snapshot download (preserving alpha when transparent backdrop mode is active) in src/engine/exporter.ts.
  - Implement a procedural Web Audio rhythmic tension synthesizer in src/engine/countdownAudio.ts triggering crisp mechanical ticks on integer second crossings, escalating tension on the final two seconds, and a clean cinematic sub-drop + filtered shockwave burst at zero — strictly initialized after explicit user toggle.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic scrubbing and automated frame checks.

## Variables
- [BRAND] — Broadcast house or studio callsign (default: "Vektor Arena"). Fictional studio or broadcast organizer shown in the subtle corner reticle callsign and code header
- [EVENT_LABEL] — Top telemetry mission or stage label (default: "KEYNOTE TRANSMISSION · STAGE 01"). Short uppercase tactical header above the countdown dial (no calendar dates or years)
- [LAUNCH_HEADLINE] — Post-countdown shockwave reveal headline (default: "ORBITAL ZERO"). 1–3 bold uppercase words unveiled by the zero-second shockwave detonation
- [LAUNCH_SUBTITLE] — Reveal subtitle under main launch headline (default: "NEXT-GEN TELEMETRY ENGINE ONLINE"). Concise single-line launch readout appearing directly under the headline
- [COUNTDOWN_START] — Default countdown length in seconds (default: "5"). Integer countdown seconds before shockwave reveal (3, 5, or 10)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-launch-countdown-timer-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-launch-countdown-timer-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-launch-countdown-timer-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
