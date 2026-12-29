# Mobile 3D Drum Picker Wheel

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile 3D Drum Picker Wheel centered on a solid frosted-daylight studio backdrop (#F5F6F8). Three synchronized inertial scroll-wheel columns (Day / Hour / Minute, plus an optional Hr / Min / Sec timer dial mode) curve convincingly in real CSS 3D cylindrical rotateX space behind soft edge-fade masks and a precision-machined center selection lens bar with crisp tabular numerals, pointer drag + mouse wheel + keyboard navigation, and authentic Web Audio mechanical detent ticks. All playground controls, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile web developers, and tactile interface builders crafting precision scheduling and numerical picker controls.
- Goal: Deliver a museum-grade, immediately spinnable standalone 3D cylindrical drum picker wheel primitive with genuine inertial physics, crisp horological Web Audio ticks, and copyable React + Tailwind TSX source code.
- Tone: Industrial precision, frosted daylight clarity, tactile machined restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; map sans and mono families in tailwind.config.js with font-variant-numeric: tabular-nums utility styling for wheel numbers.
  - Centralize [BRAND], [PICKER_TITLE], [CONFIRM_LABEL], [ACCENT_HEX], column data sets (Slot mode: Day ['Today','Tomorrow','Mon','Tue','Wed','Thu','Fri','Sat','Sun'], Hour ['06'..'23'], Min ['00','05'..'55']; Timer mode: Hr ['00'..'12'], Min ['00'..'59'], Sec ['00','05'..'55'] — strictly zero calendar dates or years), and flywheel physics presets in src/content.ts.
  - Build a custom 60fps requestAnimationFrame cylindrical inertial wheel physics engine in src/lib/wheel-physics.ts supporting pointer-capture drag, velocity throw, exponential friction decay, soft elastic boundary rubber-banding, damped spring snap-to-detent, mouse wheel stepping, click-to-center, and instant step mode under prefers-reduced-motion.
  - Build a procedural Web Audio mechanical tick synthesizer in src/lib/audio.ts (lazy AudioContext unlocked on first user gesture) generating crisp 8ms filtered horological click impulses on each integer detent crossing (pitch subtly scaled by angular velocity) plus a refined double-click latch tone on Confirm.
  - Set document <title> to '[BRAND] — Mobile 3D Drum Picker Wheel' and include an inline concentric-dial geometric SVG favicon in index.html.

## Variables
- [BRAND] — App or instrument brand name (default: "Tacton"). Fictional brand name used in the page title, accessible aria labels, and the copyable TSX snippet inside the Code drawer.
- [PICKER_TITLE] — Header instrument label (default: "Dispatch Slot"). Concise 2-word uppercase or title-case label shown at the top-left of the drum picker chassis.
- [CONFIRM_LABEL] — Primary confirmation button label (default: "Set Slot"). Short 2-word action label for the tactile confirmation pill on the picker header.
- [ACCENT_HEX] — Industrial indicator accent hex color (default: "#EA580C"). Signature industrial accent color driving the center lens precision indicator pips, active column ring, and confirmation highlight.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-3d-drum-picker-wheel in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-3d-drum-picker-wheel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
