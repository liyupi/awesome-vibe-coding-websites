# 3D Desk Flip Calendar Goal Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship tactile Three.js 3D sunlit desk tear-off flip calendar and daily New Year focus studio for [BRAND] ([STUDIO_TITLE] — [EDITION_LABEL]). Features a live machined brushed-brass easel holding a thick cotton paper calendar stack with real-time curled-paper tear and flip physics, procedural Web Audio cotton paper-rip foley and soft brass Pomodoro bell chime (with mute toggle), evergreen 'Day 01 / 365' daily letterpress prompts, 3 daily Must-Win goals persisted to localStorage, an integrated Pomodoro focus timer, 3 studio lighting moods, real Markdown and JSON exports, and a 1-click Fullscreen Ambient Desk Clock mode.

- Audience: Designers, writers, indie hackers, researchers, and disciplined makers who want a calm, tactile daily focus ritual and ambient desktop clock without noisy SaaS clutter.
- Goal: Deliver a $49+ tactile productivity web app where tearing a physical 3D cotton paper calendar sheet feels unmistakably real in motion and sound, immediately connecting each daily prompt to 3 Must-Win priorities and uninterrupted Pomodoro work sessions.
- Tone: Warm industrial craft, sunlit editorial calm, tactile physical precision — like fine stationery and machined brass on a quiet wooden studio desk, with zero hardcoded calendar years or dates.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static bundles load cleanly from any subpath with zero source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure Tailwind font families in tailwind.config.ts.
  - Centralize brand variables, 30+ unique daily Stoic/creative focus prompts (mapped deterministically across Day 01 through Day 365 with evergreen Quarter and Cycle Week labels), preloaded sample Must-Win goals for Days 01-03, and default Pomodoro presets in a single src/content.ts module.
  - Build the 3D scene in a dedicated src/components/DeskCalendarScene.tsx component using Three.js (PCFSoftShadowMap, ACESFilmicToneMapping, ResizeObserver, capped DPR <= 2, full disposal on unmount) with procedural brushed-brass easel geometry, cotton paper block stack, high-DPI CanvasTexture letterpress sheets, vertex-deformed curled-paper tear/flip physics, sunlit window gobo shadows, and graceful 2.5D CSS fallback only if WebGL is unavailable.
  - Implement a procedural Web Audio foley engine in src/lib/audio.ts synthesizing cotton paper-rip noise bursts, page flip-back whooshes, brass detent clicks, goal-complete ticks, and a multi-harmonic warm singing-bell Pomodoro chime, unlocked lazily on first user gesture with persistent mute state.
  - Persist current day index, torn days history, per-day 3 Must-Win goals, daily focus reflection notes, Pomodoro completion counts, studio lighting preset, and mute state in localStorage under a key derived from [BRAND_SLUG], alongside real Markdown (.md) and JSON (.json) Blob exports in src/lib/export.ts.

## Variables
- [BRAND] — Desk studio app name (default: "DayLeaf Desk"). Fictional name embossed on the calendar header and studio top bar.
- [BRAND_SLUG] — URL and file slug (default: "dayleaf-desk"). Lowercase hyphenated identifier used for localStorage keys and exported .md / .json filenames.
- [STUDIO_TITLE] — Personal workspace label (default: "Sunlit Maker Workstation"). Subtitle shown in the top studio bar and ambient mode badge.
- [EDITION_LABEL] — Evergreen edition stamp (default: "New Year Edition"). Evergreen edition line printed along the calendar perforation strip with zero calendar years.
- [PROMPT_THEME] — Daily prompt collection (default: "Stoic & Creative Craft"). Editorial theme name for the 365-day tear-off motto collection.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-desk-flip-calendar-goal-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-desk-flip-calendar-goal-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-desk-flip-calendar-goal-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
