# Mobile Circular Workout Activity Rings

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome dark mobile triple concentric workout activity rings component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features three luminous gradient SVG rings ([OUTER_METRIC], [MIDDLE_METRIC], [INNER_METRIC]) with glowing rounded endcaps and overdrive overlap depth, spring sweep entrance animation, interactive ring focus inspection, live metric breakdown rows with smooth scrub sliders and +15% quick boost pills, optional Web Audio closure chimes, and a floating bottom-right Controls & Code corner pill.

- Audience: Health-tech product designers, fitness app engineers, and data-visualization builders creating tactile dark-mode mobile progress rings.
- Goal: Present one singular, museum-grade circular activity telemetry card at crisp mobile scale with real-time SVG scrub physics, goal-closure celebration feedback, and one-click code copy.
- Tone: Athletic, luminous, engineered, precision-focused, and energizing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Keep all editable variable defaults, ring definitions (goals, units, colors, initial values), and activity profile presets centralized in src/content.ts.
  - Isolate pure Web Audio API scrub ticks and ascending ring-closure harmonic chime synthesis inside src/lib/sound.ts unlocked only on user gesture.
  - Keep the standalone rings telemetry component cleanly encapsulated in src/components/ActivityRingsCard.tsx and mirror copyable TSX/CSS snippets in src/components/StageControls.tsx.

## Variables
- [BRAND] — Fitness telemetry brand name (default: "Kineto"). Short invented fitness or biometric platform name shown in the compact card header.
- [OUTER_METRIC] — Outer ring name and unit (default: "Burn · kcal"). Format 'Label · unit' for the outermost crimson ring (goal 600).
- [MIDDLE_METRIC] — Middle ring name and unit (default: "Tempo · min"). Format 'Label · unit' for the middle volt-lime ring (goal 45).
- [INNER_METRIC] — Inner ring name and unit (default: "Stride · hrs"). Format 'Label · unit' for the innermost electric-cyan ring (goal 12).
- [GOAL_LABEL] — Center summary subtitle (default: "Daily Output"). Short 2-word caption rendered inside the center ring hub.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-circular-workout-activity-rings in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-circular-workout-activity-rings?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-circular-workout-activity-rings · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
