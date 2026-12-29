# Mobile Wheel Alarm Time Picker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile 3D Cylindrical Alarm Time Picker UI component for [BRAND] ('[ALARM_LABEL]', defaulting to [DEFAULT_TIME], tone '[DEFAULT_CHIME]', snooze [SNOOZE_INTERVAL]) centered cleanly on a matte obsidian studio canvas (#090B10). Features three 3D perspective cylindrical scroll drums (Hour, Minute, AM/PM) with smooth pointer drag inertia, wheel scrolling, magnetic snap detent ticks with synthesized Web Audio rotary clicks, interactive weekday repeat chips, and a live relative 'Rings in Xh Ym' readout — paired with ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile UI specialists, and frontend developers building tactile 3D scroll pickers and Web Audio detent micro-interactions in React and TypeScript.
- Goal: Present one singular, museum-grade dark industrial 3D cylindrical alarm time picker at authentic mobile UI proportions with zero outer page chrome, butter-smooth pointer/wheel physics, crisp mechanical sound synthesis, and copyable self-contained TSX/CSS code.
- Tone: Machined anodized obsidian, precision dark SaaS telemetry, subtle amber hairline luminescence, and crisp mechanical rotary detents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so assets resolve cleanly under any subpath with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600, 700) directly in src/main.tsx and map sans/display and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [ALARM_LABEL], [DEFAULT_TIME], [DEFAULT_CHIME], [SNOOZE_INTERVAL]), weekday definitions, 3 tone presets ('Copper Bell', 'Glass Pulse', 'Analog Chime'), 3 luminous industrial accent presets (Signal Amber #FF7A1A, Instrument Cyan #38BDF8, Precision Mint #10B981), quick alarm presets ('06:45 AM', '07:30 AM', '11:15 PM'), and clean copyable TSX & CSS snippets inside src/content.ts.
  - Implement a zero-dependency Web Audio API rotary mechanical detent synthesizer in src/lib/detentAudio.ts that activates lazily strictly after the first user gesture, honors mute state, and synthesizes crisp bandpass-filtered rotary drum clicks on every integer slot crossing, deeper lock detents on AM/PM switches, subtle tactile switch pops for weekday chips, and 3 gentle melodic chime previews.
  - Build a reusable 3D cylindrical wheel column component in src/components/WheelDrum.tsx using pointer capture drag with exponential velocity inertia + spring snap-back, mouse wheel stepping with accumulated delta smoothing, direct click-to-center on adjacent visible slots, keyboard ArrowUp/ArrowDown navigation, and genuine 3D CSS perspective rotateX / translateZ / opacity / scale falloff across 5 visible slots per drum (with seamless cyclic looping for Hour and Minute columns and clamped 2-slot travel for AM/PM).
  - Compute the live relative 'Rings in Xh Ym' countdown dynamically from the selected alarm hour/minute, active weekday repeat chips, and current local hours/minutes (never displaying calendar dates, month names, or years anywhere on screen).

## Variables
- [BRAND] — Fictional precision tool brand (default: "KronoDial"). Short invented hardware/app brand shown subtly in the alarm chassis header.
- [ALARM_LABEL] — Editable alarm title (default: "Morning Run"). Concise real-world alarm name displayed beside the arming toggle.
- [DEFAULT_TIME] — Initial alarm time (HH:MM AM/PM) (default: "06:45 AM"). Default 12-hour alarm time selected on the cylindrical drums on first load.
- [DEFAULT_CHIME] — Default alarm sound tone (default: "Copper Bell"). Initial synthesized Web Audio chime preset shown in the tone selector pill.
- [SNOOZE_INTERVAL] — Default snooze duration (default: "9m"). Short snooze duration chip label (e.g. 9m or 5m).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-wheel-alarm-time-picker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-wheel-alarm-time-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
