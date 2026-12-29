# Interactive Roadmap Gantt Milestone Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone interactive product roadmap Gantt milestone bar component for [BRAND], centered on a zero-chrome uniform calm-workspace studio backdrop (#FBFBF9). Features horizontally draggable milestone bars with snap-to-grid detents, left/right duration resize grips, live draggable progress-fill scrub handles, an evergreen Quarter vs Month zoom toggle (zero calendar years or dates), and instant status pill filters. Includes a discreet bottom-right corner chrome pill tagged with data-vf-stage-chrome housing Web Audio tick toggle, reset layout control, surface theme toggle, and a copyable React/Tailwind TSX drawer.

- Audience: Product engineers, SaaS builders, and design systems teams needing an interactive, direct-manipulation roadmap timeline widget.
- Goal: Deliver buttery pointer-driven Gantt drag, resize, and progress scrubbing inside realistic card proportions with zero horizontal overflow on mobile and clean copyable React TSX.
- Tone: Calm, structured, editorial, and tactile — serene paper-and-graphite clarity paired with crisp physical grid detents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), framer-motion (MIT), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so static builds run from any relative path.
  - Import self-hosted Fontsource packages in src/main.tsx: @fontsource/dm-sans/400.css, @fontsource/dm-sans/500.css, @fontsource/dm-sans/600.css, @fontsource/dm-sans/700.css, @fontsource/ibm-plex-mono/400.css, and @fontsource/ibm-plex-mono/500.css.
  - Configure tailwind.config.js fontFamily tokens: sans -> ['DM Sans', 'system-ui', 'sans-serif'], mono -> ['IBM Plex Mono', 'monospace'].
  - Store all initial milestones, owner teams, status metadata, evergreen Quarter/Month axis ticks, and brand variables inside src/content.ts.
  - Create src/sound.ts using pure Web Audio API oscillators (soft mechanical detent ticks when snapping timeline units or scrubbing progress in 5% increments; muted by default until user enables sound).
  - Use Pointer Events (onPointerDown + setPointerCapture) for smooth drag, edge resize, and progress-handle scrubbing on mouse and touch screens, and wrap in Framer Motion MotionConfig reducedMotion='user'.

## Variables
- [BRAND] — Workspace or product name (default: "Kestrel Cloud"). Fictional workspace label in the roadmap header and copyable TSX defaults.
- [ROADMAP_TITLE] — Timeline card heading (default: "Platform Release Roadmap"). Main heading inside the standalone Gantt widget.
- [ACTIVE_HORIZON] — Current cycle marker label (default: "Cycle 3 Active"). Evergreen label pinned to the vertical current-horizon marker line (no calendar dates).
- [SUMMARY_LABEL] — Footer completion metric label (default: "Weighted completion"). Label beside the live aggregated milestone progress readout.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-roadmap-gantt-milestone-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/interactive-roadmap-gantt-milestone-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-roadmap-gantt-milestone-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
