# Box Breathing & Calm Pacer PWA

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene zero-bezel daylight eucalyptus mobile PWA breathwork pacer ([BRAND], default '[DEFAULT_PROTOCOL]', '[SESSION_GOAL]', '[CHIME_LABEL]'). Guides 4 proven breathing patterns plus custom timings via a silky 60fps expanding organic breath ring, optional synthesized Web Audio Tibetan singing-bowl chimes, post-session calm check-ins, and a 14-day localStorage practice heatmap.

- Audience: Busy founders, developers taking nervous-system reset breaks, athletes, students managing exam stress, and mobile wellness PWA builders.
- Goal: Open directly into a serene, zero-friction breathing circle so anyone can complete a 3-minute physiological reset in a single tap with zero clutter or fake phone bezels.
- Tone: Tranquil Nordic spa minimalism — misty morning linen, eucalyptus sage calm, unhurried organic breathing physics, and complete visual stillness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build as a strict ZERO-BEZEL responsive mobile PWA: edge-to-edge tranquil mobile shell at 390x844 with generous 48px+ touch targets and fixed 3-tab bottom bar (`Breathe`, `Protocols`, `Journal`), expanding cleanly to a centered serene daylight sanctuary at 1440x900 desktop with ZERO fake phone mockup bezel.
  - Synthesize gentle Tibetan singing-bowl harmonic chimes natively via Web Audio API (layered fundamental + subtle detuned 2.76x overtone sine partials with soft 2.2s exponential decay) triggered subtly on Inhale/Hold/Exhale transitions when Sound is enabled — zero external audio URLs.

## Variables
- [BRAND] — Breathwork PWA name (default: "StillLung"). Invented calm daylight mobile wellness app
- [BRAND_SLUG] — Lowercase domain handle (default: "stilllung"). Used in localStorage key prefix
- [DEFAULT_PROTOCOL] — Default active breathing cadence (default: "Box 4-4-4-4 · Focused Equilibrium"). Initial active protocol label
- [SESSION_GOAL] — Daily session goal pill (default: "3–5 Min Daily Reset"). Shown in calm header
- [CHIME_LABEL] — Audio cue toggle description (default: "Synthesized Singing-Bowl Cues"). Audio toggle tooltip
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/box-breathing-calm-pacer-pwa in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/box-breathing-calm-pacer-pwa · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
