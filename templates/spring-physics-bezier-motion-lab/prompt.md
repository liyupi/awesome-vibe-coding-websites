# Spring Physics & Bezier Motion Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive UI motion physics & cubic-bezier laboratory ([BRAND], default '[DEFAULT_PRESET]', '[ENGINE_BADGE]', '[EXPORT_TARGET]'). Pairs a crisp Swiss drafting-table aesthetic with draggable SVG bezier handles, real RK4 damped spring integration, a live 60fps Canvas velocity/acceleration scope, 4 interactive UI component testbeds, and real 1-click CSS `linear()`, Motion, and SwiftUI code export.

- Audience: Design engineers, frontend developers, motion designers, and product teams crafting native-feeling UI transitions.
- Goal: Let builders feel the exact tactile difference between bezier easing and physical spring momentum on real interactive UI components and copy production-ready easing code in one click.
- Tone: Swiss engineering drafting table — crisp graph paper grid, tactile draggable control nodes, tabular millisecond telemetry, and zero decorative bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine RK4 spring physics integration (`a = (-k*(x-1) - c*v) / m`) and exact cubic-bezier evaluation (`t -> (x, y)`) in a clean math module (`src/lib/motionMath.ts`) that also generates simplified multi-stop CSS `linear(...)` easing strings.
  - Drive all 4 UI preview widgets and the 60fps Canvas velocity/position scrubber directly from the live math solver using `requestAnimationFrame`, supporting 0.25x / 0.5x / 1x Slow-Mo inspection and keyboard Space replay.

## Variables
- [BRAND] — Motion physics workbench name (default: "KinetixLab"). Invented Swiss motion engineering tool
- [BRAND_SLUG] — Lowercase domain handle (default: "kinetixlab"). Used in exported CSS token comment
- [DEFAULT_PRESET] — Initial spring preset label (default: "Tactile Pop · k=320 / c=24 / m=1.0"). Loaded on startup
- [ENGINE_BADGE] — Physics engine spec pill (default: "60fps RK4 Spring + Cubic-Bezier Solver"). Top bar descriptor
- [EXPORT_TARGET] — Export capability badge (default: "CSS linear() · Motion · SwiftUI"). Header utility tag
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-physics-bezier-motion-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/spring-physics-bezier-motion-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spring-physics-bezier-motion-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
