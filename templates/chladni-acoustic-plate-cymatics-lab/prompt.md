# Chladni Acoustic Plate Cymatics Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A hypnotic 60fps HTML5 Canvas & Web Audio Chladni vibrating-plate cymatics physics instrument ([BRAND], default '[DEFAULT_MODE]', '[ENGINE_BADGE]', '[EXPORT_HINT]'). Physically scatters thousands of golden sand particles onto exact mathematical 2D standing-wave nodal lines across selectable `(n, m)` modes while synthesizing matching pure resonant acoustic plate tones and exporting crisp PNG mandala snapshots.

- Audience: Physics enthusiasts, sound artists, generative designers, STEM educators, and visitors exploring tactile interactive browser experiments.
- Goal: Create immediate wonder on first load — within 2 seconds of opening, 4,500 glowing quartz grains dance across a matte black plate and crystallize into an intricate Chladni geometric mandala.
- Tone: 19th-century acoustics gallery meets modern laboratory dark precision — quiet matte steel, warm golden sand shimmer, razor-sharp wave math, and zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement a silky 60fps typed-array (`Float32Array`) particle physics loop (`src/lib/chladniPhysics.ts`) evaluating `val = a * cos(n*PI*x)*cos(m*PI*y) + b * cos(m*PI*x)*cos(n*PI*y)` (normalized `x, y in [-1, 1]`), pushing particles along stochastic agitation proportional to `|val| * amplitude` plus subtle negative-gradient drift toward `val = 0` so crisp razor-thin golden sand filaments form organically in 1.5–3 seconds whenever `(n, m)` changes — plus an optional faint cyan Nodal Contour Heatmap overlay toggle.
  - Synthesize an optional smooth resonant metal-plate bowing tone via native Web Audio API (`GainNode` gentle ramp + fundamental sine + subtle 2nd harmonic scaled to `(n² + m²)` mapped cleanly to `160–1,400 Hz`), off by default until user clicks Audio On, and support real 1-click Hi-Res PNG download directly from the Canvas.

## Variables
- [BRAND] — Chladni cymatics lab name (default: "NodalPlate"). Invented acoustic physics studio
- [BRAND_SLUG] — Lowercase domain handle (default: "nodalplate"). Used in exported PNG mandala filename
- [DEFAULT_MODE] — Initial resonant mode label (default: "Mode (3, 5) · Symmetric · 640 Hz"). Loaded standing-wave figure
- [ENGINE_BADGE] — Simulation capability pill (default: "2D Wave Eigenfunction · 4,500 Grains @ 60fps"). Header telemetry badge
- [EXPORT_HINT] — Snapshot download CTA hint (default: "Export 2x PNG Nodal Mandala"). Action button label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/chladni-acoustic-plate-cymatics-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/chladni-acoustic-plate-cymatics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
