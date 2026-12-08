# Caffeine Half-Life & Sleep Tracker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel warm-paper mobile PWA caffeine pharmacokinetics & sleep-cutoff tracker ([BRAND], default '[BEDTIME_DEFAULT]', '[HALF_LIFE_DEFAULT]', '[DAILY_CAP]'). Logs espresso/pour-over/matcha doses in one tap, renders a live exponential blood-caffeine decay curve SVG from 06:00 to 02:00 with an interactive time scrubber, warns when bedtime residual exceeds your sleep-safe threshold, and persists logs in localStorage.

- Audience: Specialty coffee lovers, developers, bio-hackers, founders optimizing deep sleep, and consumer mobile PWA builders.
- Goal: Answer 'Can I have one more espresso right now without wrecking tonight's sleep?' instantaneously with honest pharmacokinetics math and warm tactile craft.
- Tone: Warm specialty-roastery calm — oat linen paper, rich espresso ink, crisp pharmacokinetic precision, and zero fake phone bezels.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build as a strict ZERO-BEZEL responsive mobile PWA: edge-to-edge native-feeling interface at 390x844 with 48px+ touch targets and sticky 3-tab bottom bar (`Today`, `Drinks`, `Profile`), expanding cleanly to a centered 2-column daylight layout at 1440x900 desktop with ZERO fake phone frame.
  - Implement genuine exponential absorption + half-life decay math (`src/lib/caffeineMath.ts`, modeling 30-minute smooth rise to peak then exponential `0.5^(dt/halfLife)` decay) and persist all drinks, personal half-life, bedtime, and 7-day summaries in localStorage.

## Variables
- [BRAND] — Caffeine tracker PWA name (default: "HalfCup"). Invented warm mobile wellness app
- [BRAND_SLUG] — Lowercase domain handle (default: "halfcup"). Used in localStorage key prefix
- [BEDTIME_DEFAULT] — Target sleep & mg threshold badge (default: "22:30 Bedtime · <50 mg Target"). Shown on decay curve marker
- [HALF_LIFE_DEFAULT] — Default metabolism rate label (default: "5.2h Average Half-Life"). Shown in top telemetry strip
- [DAILY_CAP] — Daily recommended intake cap (default: "320 mg Daily Limit"). Progress bar ceiling
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/caffeine-half-life-sleep-tracker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/caffeine-half-life-sleep-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
