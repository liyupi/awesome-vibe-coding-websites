# Circadian Fasting Window Tracker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene zero-bezel daylight limestone & sage mobile PWA circadian fasting tracker ([BRAND], default '[DEFAULT_PROTOCOL]', '[HYDRATION_GOAL]', '[STREAK_BADGE]'). Tracks live elapsed fasting hours against 4 clear metabolic phase milestones, logs water & electrolyte glasses in one tap, and charts 14-day window consistency cleanly in localStorage with zero fake phone chrome.

- Audience: Intermittent-fasting practitioners, circadian health enthusiasts, founders maintaining daytime mental clarity, and mobile consumer PWA builders.
- Goal: Offer a calm, trustworthy fasting companion free of noisy upsells or fake bezels — open the app, glance at your metabolic stage, tap a water glass, and go.
- Tone: Warm Mediterranean daylight wellness — smooth limestone linen, deep olive calm, unhurried circular geometry, and tactile 48px+ mobile buttons.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build as a strict ZERO-BEZEL responsive mobile PWA: edge-to-edge native-feeling interface at 390x844 with sticky 3-tab bottom bar (`Timer`, `Stages`, `History`), expanding cleanly to a centered 2-column daylight sanctuary at 1440x900 desktop with ZERO fake phone frame.
  - Preload an active in-progress fast (e.g., 13h 24m into a 16h window) ticking cleanly every second using real timestamp deltas so the metabolic ring and elapsed clock are immediately alive on load, with full Start/End/Edit Start Time persistence in localStorage.

## Variables
- [BRAND] — Circadian fasting PWA name (default: "SolFast"). Invented warm daylight wellness app
- [BRAND_SLUG] — Lowercase domain handle (default: "solfast"). Used in localStorage key prefix
- [DEFAULT_PROTOCOL] — Default fasting ratio label (default: "16:8 Circadian · 20:00 → 12:00"). Initial active protocol
- [HYDRATION_GOAL] — Daily hydration & minerals target (default: "8 Glasses · Zero-Calorie Electrolytes"). Hydration widget subtitle
- [STREAK_BADGE] — Current habit streak pill (default: "9-Day Circadian Streak"). Header consistency badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/circadian-fasting-window-tracker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/circadian-fasting-window-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
