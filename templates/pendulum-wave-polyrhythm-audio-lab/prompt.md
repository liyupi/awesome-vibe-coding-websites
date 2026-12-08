# Pendulum Wave Polyrhythm Audio Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A hypnotic 60fps HTML5 Canvas pendulum-wave physics & Web Audio generative percussion instrument ([BRAND], default '[DEFAULT_SCALE]', '[CYCLE_SPEC]', '[PHYSICS_BADGE]'). Lets visitors press Play, scrub directly to iconic `25%` / `33%` / `50%` double-helix phase alignments, switch 5 musical scales and 3 acoustic timbres (Wood Marimba, Thumb Kalimba, Glass Celesta), toggle individual pendulums, and save favorite compositions in localStorage.

- Audience: Musicians, creative coders, physics educators, generative-art enthusiasts, and visitors seeking an unforgettable meditative browser instrument.
- Goal: Deliver instant visual and sonic enchantment — the very first press of Play unleashes cascading harmonic waves and crystalline polyrhythms in sync with real pendulum math.
- Tone: Horological observatory stillness — deep obsidian chamber, warm burnished brass bobs, luminous phase trails, and zero cluttered chrome.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Compute exact harmonic pendulum angles `theta_i(t) = A * cos(2 * Math.PI * (baseOsc + i) * (t / cycleSec))` so zero-crossings fire deterministic stereo-panned Web Audio voices (Wood Marimba: fundamental + 4th harmonic fast-decay mallet click; Kalimba: warm sine + subtle metallic 2.9x tine ping; Glass Celesta: pure crystalline shimmer + algorithmic stereo delay reverb) with DynamicsCompressorNode master safety limiter.
  - Support both Side-Elevation Arc View and Top-Down Phase Spiral View on the 60fps HTML5 Canvas, plus interactive Cycle Phase Scrubber (`0%–100%`) with quick-jump pattern chips (`0% Unison`, `25% Quad Wave`, `33% Triple Braid`, `50% Double Helix`).

## Variables
- [BRAND] — Pendulum instrument name (default: "HarmonicArc"). Invented horological audio-physics toy
- [BRAND_SLUG] — Lowercase domain handle (default: "harmonicarc"). Used in localStorage preset prefix
- [DEFAULT_SCALE] — Initial musical scale preset (default: "Major Pentatonic · 15 Brass Bobs"). Loaded tuning description
- [CYCLE_SPEC] — Default harmonic cycle note (default: "60s Unison Cycle · Wood Marimba"). Initial cycle summary
- [PHYSICS_BADGE] — Physics engine spec pill (default: "Exact Linear-Harmonic Phase Math · Web Audio"). Top bar technical tag
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
