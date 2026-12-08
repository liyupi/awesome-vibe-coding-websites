# Barbell Strength Overload Lift Tracker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel offline-first strength training & barbell plate-loading PWA for [BRAND] ('[SESSION_TAG]', default unit '[UNIT_DEFAULT]', active split '[ATHLETE_SPLIT]'). Delivers edge-to-edge mobile ergonomics (no fake phone frames), live visual barbell plate loading, Web Audio rest timers, and persistent localStorage PR tracking.

- Audience: Powerlifters, barbell strength athletes, hypertrophy lifters, and gym-goers who want a clean, ad-free, instant offline session logger and plate calculator.
- Goal: Eliminate gym-floor friction — see last session's exact weight/reps, check which competition plates go on each collar in 1 second, tap sets complete with one thumb, and hear a clean rest chime without leaving the app.
- Tone: Calibrated athletic hardware — crisp knurled dark carbon, legible high-contrast tabular numbers, electric lime completion bursts, and zero bloated social noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render a true edge-to-edge responsive PWA app shell (max-w-md centered column or clean responsive two-column tablet/desktop view WITHOUT any fake iPhone notch, speaker slit, or phone-frame mockup).
  - Persist all workout sets, custom exercises, unit preference (kg/lb), and personal records in localStorage with one-click JSON export/reset, and synthesize the rest-timer completion chime natively with Web Audio API.

## Variables
- [BRAND] — Strength tracker PWA name (default: "IronRack"). Invented barbell strength app name
- [UNIT_DEFAULT] — Default weight unit (kg or lb) (default: "kg"). Toggleable between kg and lb inside app
- [SESSION_TAG] — Current mesocycle training block badge (default: "MESOCYCLE 02 · WEEK 6"). Block/week badge without calendar years
- [ATHLETE_SPLIT] — Default active training split (default: "Lower Power — Back Squat & RDL"). Starter preloaded workout template
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/barbell-strength-overload-lift-tracker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/barbell-strength-overload-lift-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
