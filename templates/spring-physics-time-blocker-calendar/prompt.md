# Spring Physics Time Blocker Calendar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, precision-instrument time-blocking calendar app for [BRAND] ([WORKSPACE_NAME]). Opens immediately above the fold at 1440x900 into a live, pre-populated tactile workspace (never empty on load): (1) Precision 56px Top Instrument Bar with geometric grid mark + [BRAND], Day / 5-Day Week view segmented switch, Energy Mode filter pills (All / Deep Work / Collab / Admin / Recovery), live Daily Focus Meter pill (e.g. '4.5h / 6h Deep Work · 75%' with animated progress bar), Web Audio Detent Sound toggle (synthesizes subtle mechanical ratchet ticks on 15-minute snap & soft chime on task completion via Web Audio API after first user gesture, zero external audio files), and '+ Quick Block' & 'Reset Demo' actions; (2) Left Task Inbox & Energy Balance Rail (310px desktop, drawer/tab on 390px mobile) with quick-add input and 7 realistic fictional unscheduled tasks showing estimated duration (30m-90m) and energy tag — each draggable directly onto any time slot OR schedulable with one click; plus a compact Energy Allocation SVG ring breakdown; (3) Main Interactive Spring Time-Blocking Grid (07:00-20:00 in crisp 15-minute snapped increments): pre-populated with realistic daily/weekly time blocks (never referencing real calendar years — uses crisp weekday labels Mon-Fri and relative labels like 'Today'), supporting pointer drag-to-create on empty slots, pointer drag-to-reposition blocks, bottom-edge drag-to-resize duration with live snapping time badge, click-to-inspect/edit inline popover (title, energy color, checkbox complete, delete/return to inbox), and smooth spring reflow transitions when overlapping blocks adjust; (4) All blocks, inbox items, view preference, and sound preference persist cleanly in localStorage.

- Audience: Knowledge workers, indie founders, designers, engineers, and deep-work practitioners looking for a tactile, joyful daily time-blocking calendar.
- Goal: Deliver a genuinely usable, tactilely satisfying time-blocking calendar where every drag, 15-minute snap, resize, and task drop feels crisp, responsive, and immediately persisted.
- Tone: Tactile, calm, precision-engineered — Swiss watchmaking detents meet focused deep-work calm.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/instrument-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Implement src/lib/detentAudio.ts using native Web Audio API for crisp 15-minute snap ticks, drop thuds, and check-off chimes — zero audio files, activated only on user gesture with clear top-bar mute switch.
  - Centralize pre-seeded weekday schedule blocks, inbox tasks, and 4 color-coded energy categories in src/content.ts; persist all mutations cleanly in localStorage.

## Variables
- [BRAND] — Time-blocking app name (default: "Cadence"). Fictional tactile calendar brand name
- [WORKSPACE_NAME] — Default user workspace label (default: "Product Design Sprint"). Short workspace context label
- [USER_NAME] — Default profile name (default: "Hannah Lin"). Fictional maker name
- [FOCUS_TARGET_HOURS] — Daily deep-work goal (default: "6.0"). Numeric target hours for the Focus Meter
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-physics-time-blocker-calendar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/spring-physics-time-blocker-calendar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spring-physics-time-blocker-calendar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
