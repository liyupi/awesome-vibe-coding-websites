# Mobile Circular Drag Timer Dial

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Circular Drag Timer Dial UI component centered cleanly on a matte graphite obsidian studio stage (#0B0D12) for [BRAND] ('[DIAL_TITLE]', mode '[MODE_LABEL]', defaulting to [DEFAULT_MINUTES] minutes). Users drag a luminous machined handle around a 60-minute precision SVG tick dial with pointer-captured 360-degree angle tracking and synthesized Web Audio ratchet click detents, tap instant preset pills (5m / 15m / 25m / 45m), start and pause a smooth live countdown arc, and experience a concentric luminous '[COMPLETE_LABEL]' alarm pulse at 00:00 — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Design engineers, creative frontend developers, and mobile product teams crafting tactile radial controls and Web Audio feedback primitives in React and TypeScript.
- Goal: Deliver a museum-grade, immediately draggable 60-minute circular radial timer dial with precision SVG tick geometry, smooth atan2 pointer capture, subtle Web Audio mechanical ratchet clicks, live countdown interpolation, alarm pulse choreography, and copyable self-contained TSX code.
- Tone: Industrial, machined, dark anodized precision with crisp luminous telemetry and satisfying tactile detents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static paths resolve cleanly on any subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map display/sans and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [DIAL_TITLE], [MODE_LABEL], [DEFAULT_MINUTES], [COMPLETE_LABEL]), preset minute options (5, 15, 25, 45), and 3 luminous accent themes (Signal Amber #FF7A1A, Instrument Cyan #38BDF8, Precision Mint #10B981) in src/content.ts.
  - Implement a pure Web Audio API tactile sound synthesizer in src/lib/dialAudio.ts that activates lazily after first user gesture, honors a visible mute switch, and synthesizes crisp 1-minute ratchet ticks, brighter 5-minute major detent clicks, tactile button switches, and a warm triple-chime alarm completion tone.
  - Compute circular pointer angle cleanly via Math.atan2 relative to the SVG dial center with setPointerCapture and boundary clamping between 1 minute and 60 minutes (never wrapping accidentally across 12 o'clock), plus full keyboard ArrowUp/ArrowRight (+1m) and ArrowDown/ArrowLeft (-1m) support.
  - Guard all alarm completion pulse ripples and handle halo animations cleanly under @media (prefers-reduced-motion: reduce).

## Variables
- [BRAND] — Fictional hardware studio label (default: "ChronoMill"). Short invented industrial tool brand displayed subtly in the card top header.
- [DIAL_TITLE] — Timer dial header title (default: "Radial Focus Timer"). Concise component label displayed beside the status LED at the top of the card.
- [MODE_LABEL] — Active session mode badge (default: "Deep Focus"). Short label centered above the tabular MM:SS countdown inside the dial.
- [DEFAULT_MINUTES] — Initial dial duration in minutes (default: "25"). Starting minute setting (between 1 and 60) displayed on load.
- [COMPLETE_LABEL] — Alarm completion status text (default: "Session Complete"). Short confirmation label shown inside the dial when countdown hits 00:00.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-circular-drag-timer-dial in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-circular-drag-timer-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-circular-drag-timer-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
