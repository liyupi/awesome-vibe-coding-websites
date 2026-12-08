# Tactile Pomodoro Focus Timer Desk

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, precision-crafted browser desktop instrument named [BRAND] ([SERIAL_CODE]) combining a draggable rotary countdown dial ([DEFAULT_FOCUS_MIN]-minute default focus interval), pure Web Audio API mechanical feedback and procedural ambient noise mixer, and an integrated deep-work task queue & [DAILY_GOAL_MIN]-minute daily focus ring persisted locally.

- Audience: Developers, writers, designers, and students who appreciate physical industrial design ergonomics and calm, zero-account focus tools.
- Goal: Make starting a deep-work sprint feel physically rewarding — turning a matte aluminum dial, hearing crisp mechanical ticks, blending soft brown noise, and checking off sprints.
- Tone: Calm, deliberate, tactile, Braun-inspired clarity — every switch has clear physical affordance and zero digital clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx
  - Isolate pure Web Audio API synthesis (mechanical detent ticks, latch button thunk, harmonic marimba finish chime, and procedural filtered noise generators for Brown Noise, Soft Rain, and Warm Room Hum) inside src/audioEngine.ts — initialized ONLY after first user gesture with zero external .mp3/.wav assets
  - Keep starter tasks, timer presets, and labels in src/content.ts keyed off [BRAND], [SERIAL_CODE], [DEFAULT_FOCUS_MIN], [DAILY_GOAL_MIN], and [STARTER_TASK], with localStorage persistence in src/storage.ts

## Variables
- [BRAND] — Instrument name (default: "ChronoMatte"). Invented hardware-style focus brand
- [SERIAL_CODE] — Chassis engraving label (default: "MODEL CM-25 · PRECISION DESK"). Micro-engraved faceplate text
- [DEFAULT_FOCUS_MIN] — Default focus sprint minutes (default: "25"). Numeric default interval (5-60)
- [DAILY_GOAL_MIN] — Daily focus target minutes (default: "120"). Target for daily progress ring
- [STARTER_TASK] — First pre-populated active task (default: "Refactor telemetry parser & unit tests"). Active task on first load
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-pomodoro-focus-timer-desk in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tactile-pomodoro-focus-timer-desk?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-pomodoro-focus-timer-desk · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
